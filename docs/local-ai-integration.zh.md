# 本地 AI 工具集成方案

## 一、可行性结论

**完全可以实现。** 项目已经设计了良好的策略模式（Generator Pattern）和提供商抽象层，新增本地工具只需实现对应接口即可。整体改造成本中等，预计 **2-3 天** 可完成核心修改。

---

## 二、目标架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                        waoowaoo 系统                                 │
├─────────────────────────────────────────────────────────────────────┤
│  LLM: DeepSeek V4 (远程, 通过 OpenAI 兼容 API)                       │
│     └── 现有 openai-compatible provider 即可支持, 无需修改             │
├─────────────────────────────────────────────────────────────────────┤
│  图片生成: ComfyUI (本地 http://localhost:8188)                      │
│     └── 新增 comfyui ImageGenerator                                  │
├─────────────────────────────────────────────────────────────────────┤
│  视频生成: ComfyUI (本地 http://localhost:8188)                      │
│     └── 新增 comfyui VideoGenerator                                  │
├─────────────────────────────────────────────────────────────────────┤
│  语音生成: Piper TTS (本地 http://localhost:5000)                   │
│     └── 新增 piper-tts AudioGenerator                                │
└─────────────────────────────────────────────────────────────────────┘
```

### 成本节约预估

| 项目 | 云端成本 | 本地成本 | 节约比例 |
|------|---------|---------|---------|
| 图片生成 (每张) | ~$0.01-0.05 (FAL/OpenAI) | 仅电费 | ~99% |
| 视频生成 (每个) | ~$0.05-0.50 (FAL/Bailian) | 仅电费 | ~99% |
| 语音 (每千字) | ~$0.02-0.10 | 仅电费 | ~99% |
| LLM (每百万 token) | ~$0.15-2 (DeepSeek) | 不变 (远程) | 0% |

---

## 三、详细设计

### 3.1 ComfyUI 生成器

#### 3.1.1 工作方式

ComfyUI 本身是一个基于节点的图像/视频生成工作流引擎，通过 REST API 控制。

**API 交互流程：**
```
1. 获取工作流模板 JSON（预存在本地）
2. 修改模板中的特定节点参数（prompt、seed、输入图片等）
3. POST /prompt 提交任务 → 获得 prompt_id
4. WebSocket / GET /history/{prompt_id} 轮询状态
5. 完成后从 output 目录获取结果图片/视频
```

#### 3.1.2 需要创建的文件

| 文件 | 说明 |
|------|------|
| `src/lib/generators/comfyui/index.ts` | ComfyUI 图片+视频生成器主文件 |
| `src/lib/generators/comfyui/types.ts` | ComfyUI API 类型定义 |
| `standards/workflows/` | 工作流模板目录 (用户自行准备) |

#### 3.1.3 ComfyUI API 类型 (`types.ts`)

```typescript
// ComfyUI API 交互类型

export interface ComfyUIPromptRequest {
  prompt: Record<string, ComfyUINode>
  client_id?: string
}

export interface ComfyUINode {
  class_type: string
  inputs: Record<string, unknown>
  _meta?: Record<string, unknown>
}

export interface ComfyUIQueueResponse {
  prompt_id: string
  number: number
  node_errors?: Record<string, unknown>
}

export interface ComfyUIHistoryResponse {
  [prompt_id: string]: {
    prompt: ComfyUIPromptRequest
    outputs: Record<string, ComfyUIOutput>
    status: {
      status_str: 'success' | 'error'
      completed: boolean
      messages: Array<[string, Record<string, unknown>]>
    }
  }
}

export interface ComfyUIOutput {
  images?: Array<{
    filename: string
    subfolder: string
    type: 'output' | 'temp'
  }>
  gifs?: Array<{
    filename: string
    subfolder: string
    type: 'output' | 'temp'
  }>
  videos?: Array<{
    filename: string
    subfolder: string
    type: 'output' | 'temp'
  }>
}

// 生成器配置（通过 UI 或 .env 配置）
export interface ComfyUIConfig {
  baseUrl: string           // ComfyUI 地址，默认 http://localhost:8188
  outputDir?: string        // ComfyUI output 目录路径（用于直接读取文件）
  workflowDir?: string      // 工作流模板目录
  imageWorkflowFile?: string // 图片生成工作流文件名
  videoWorkflowFile?: string // 视频生成工作流文件名
  defaultSeed?: number
  timeoutMs?: number        // 超时时间，默认 600000 (10分钟)
  pollIntervalMs?: number   // 轮询间隔，默认 1000
}
```

#### 3.1.4 核心生成器实现

```typescript
// src/lib/generators/comfyui/index.ts (伪代码)

import { BaseImageGenerator, BaseVideoGenerator } from '@/lib/generators/base'
import type { ImageGenerateParams, VideoGenerateParams, GenerateResult } from '@/lib/generators/base'
import { getProviderConfig } from '@/lib/api-config'

// configKey = 'comfyui'，用户通过 API 配置存储
const DEFAULT_COMFYUI_URL = 'http://localhost:8188'

export class ComfyUIImageGenerator extends BaseImageGenerator {
  protected async doGenerate(params: ImageGenerateParams): Promise<GenerateResult> {
    // 1. 获取配置（ComfyUI URL）
    const config = await this.getConfig(params.userId)

    // 2. 加载工作流模板 JSON
    const workflow = await this.loadWorkflow(config, 'image')

    // 3. 注入参数（将图片生成 prompt 写入对应节点）
    this.injectPrompt(workflow, params.prompt, params.options)
    if (params.referenceImages?.length) {
      // 如果是图生图，需要先上传参考图片到 ComfyUI
      const imageName = await this.uploadImage(config, params.referenceImages[0])
      this.injectInputImage(workflow, imageName)
    }

    // 4. 提交到 ComfyUI
    const promptId = await this.submitPrompt(config, workflow)

    // 5. 轮询等待完成
    const result = await this.pollResult(config, promptId)

    // 6. 获取结果图片 URL (通过 ComfyUI 的 /view 接口)
    const imageUrl = this.buildResultUrl(config, result)

    return { success: true, imageUrl }
  }
}

export class ComfyUIVideoGenerator extends BaseVideoGenerator {
  // 与图片生成类似，但使用视频工作流模板
}
```

#### 3.1.5 用户准备工作流模板

用户需要先在 ComfyUI 中创建工作流，导出为 JSON 并存放到项目指定位置。

**图片生成工作流示例** (`workflows/image-workflow.json`):
```json
{
  "3": {
    "class_type": "KSampler",
    "inputs": {
      "seed": 42,
      "steps": 20,
      "cfg": 7,
      "sampler_name": "euler",
      "scheduler": "normal",
      "denoise": 1,
      "model": ["4", 0],
      "positive": ["6", 0],
      "negative": ["7", 0],
      "latent_image": ["5", 0]
    }
  },
  "4": { "class_type": "CheckpointLoaderSimple", "inputs": { "ckpt_name": "sd_xl_base_1.0.safetensors" } },
  "5": { "class_type": "EmptyLatentImage", "inputs": { "width": 1024, "height": 1024, "batch_size": 1 } },
  "6": { "class_type": "CLIPTextEncode", "inputs": { "text": "___PROMPT___", "clip": ["4", 1] } },
  "7": { "class_type": "CLIPTextEncode", "inputs": { "text": "", "clip": ["4", 1] } },
  "8": { "class_type": "VAEDecode", "inputs": { "samples": ["3", 0], "vae": ["4", 2] } },
  "9": { "class_type": "SaveImage", "inputs": { "filename_prefix": "comfyui_waoowaoo", "images": ["8", 0] } }
}
```

> 💡 工作流模板中需要标记可替换的参数（如 `___PROMPT___`、`___SEED___`、`___INPUT_IMAGE___`），生成器运行时会替换为实际值。

**视频生成工作流示例** (`workflows/video-workflow.json`):
视频工作流取决于用户选择的模型（AnimateDiff、SVD、I2VGen-XL 等），建议使用 AnimateDiff + Stable Diffusion 的标准图生视频工作流。

---

### 3.2 Piper TTS 本地语音

#### 3.2.1 Piper TTS 简介

[Piper TTS](https://github.com/rhasspy/piper) 是一个本地离线 TTS 引擎，速度快、音质可接受、支持中文。它提供了 C++ 命令行工具和 HTTP API 两种调用方式。

**推荐搭建方式：** 使用 `piper-tts-server` Docker 镜像或 Python HTTP 包装器。

#### 3.2.2 需要创建的文件

| 文件 | 说明 |
|------|------|
| `src/lib/generators/piper-tts/index.ts` | Piper TTS 音频生成器 |
| `scripts/piper-tts-server/` | Piper TTS HTTP 服务包装脚本 (Python) |

#### 3.2.3 Piper TTS 生成器

```typescript
// src/lib/generators/piper-tts/index.ts (伪代码)

import { BaseAudioGenerator } from '@/lib/generators/base'
import type { AudioGenerateParams, GenerateResult } from '@/lib/generators/base'

// Piper TTS 建议的 HTTP 服务 API 格式:
// POST /tts
//   Body: { text: string, voice?: string, rate?: number }
//   Response: audio/wav binary
// 或
// GET /tts?text=...&voice=... → audio/wav

export class PiperTTSGenerator extends BaseAudioGenerator {
  protected async doGenerate(params: AudioGenerateParams): Promise<GenerateResult> {
    const baseUrl = await this.getPiperUrl(params.userId)
    // 默认: http://localhost:5000

    // 1. 调用 Piper HTTP 服务
    const response = await fetch(`${baseUrl}/tts`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        text: params.text,
        voice: params.voice || 'default',
        rate: params.rate || 1.0,
      }),
    })

    if (!response.ok) {
      throw new Error(`Piper TTS failed: ${response.status}`)
    }

    // 2. 获取音频二进制数据
    const audioBuffer = Buffer.from(await response.arrayBuffer())

    // 3. 转成 base64 或直接上传到对象存储
    const audioBase64 = audioBuffer.toString('base64')

    return {
      success: true,
      audioUrl: `data:audio/wav;base64,${audioBase64}`,
    }
  }
}
```

#### 3.2.4 Piper TTS HTTP 服务端

提供一个简单的 Python 脚本，通过 Flask/FastAPI 包装 Piper CLI。

```python
# scripts/piper-tts-server/server.py

from flask import Flask, request, Response
import subprocess
import tempfile
import os

app = Flask(__name__)
PIPER_BIN = os.environ.get('PIPER_BIN', 'piper')
MODEL_DIR = os.environ.get('PIPER_MODEL_DIR', './models')

@app.route('/tts', methods=['POST'])
def tts():
    data = request.json
    text = data.get('text', '')
    voice = data.get('voice', 'default')
    rate = data.get('rate', 1.0)

    model_path = f'{MODEL_DIR}/{voice}.onnx'

    with tempfile.NamedTemporaryFile(suffix='.wav', delete=False) as f:
        temp_path = f.name

    subprocess.run([
        PIPER_BIN, '--model', model_path,
        '--output-raw' if rate != 1.0 else '--output-file', temp_path,
    ], input=text.encode('utf-8'), capture_output=True)

    with open(temp_path, 'rb') as f:
        audio_data = f.read()
    os.unlink(temp_path)

    return Response(audio_data, mimetype='audio/wav')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

### 3.3 需要修改的现有文件

#### 3.3.1 生成器工厂 `src/lib/generators/factory.ts`

```typescript
// 新增导入
import { ComfyUIImageGenerator, ComfyUIVideoGenerator } from './comfyui'
import { PiperTTSGenerator } from './piper-tts'

// createImageGenerator 新增 case
case 'comfyui':
  return new ComfyUIImageGenerator()

// createVideoGenerator 新增 case
case 'comfyui':
  return new ComfyUIVideoGenerator()

// createAudioGenerator 新增 case
case 'piper-tts':
  return new PiperTTSGenerator()
```

#### 3.3.2 统一入口 `src/lib/generator-api.ts`

```typescript
// 在 OFFICIAL_ONLY_PROVIDER_KEYS 之后增加本地 provider 常量
const LOCAL_FALLBACK_PROVIDERS = new Set(['comfyui', 'piper-tts'])

// generateImage() 和 generateVideo() 的 openai-compat 路由判断前增加
if (providerKey === 'comfyui') {
  // 直接走 generator factory，不经过 openai-compat
  const generator = createImageGenerator(selection.provider, selection.modelId)
  return await generator.generate({ ... })
}
```

实际上 `comfyui` 和 `piper-tts` 不在 `OFFICIAL_ONLY_PROVIDER_KEYS` 中，且也不在 `COMPATIBLE_PROVIDER_KEYS` 中，所以网关路由会回退到 `'official'`，自动走 Generator Factory。**理论上不需要改 `generator-api.ts`**，除非默认路由逻辑会拦截。

但为了安全，建议把本地 provider Key 加入网关路由黑白名单，确保不被 `openai-compat` 拦截。

#### 3.3.3 异步轮询 `src/lib/async-poll.ts`

ComfyUI 的任务是同步等待的（轮询 prompt_id），所以需要在 `parseExternalId` 和 `pollAsyncTask` 中增加 `COMFYUI` provider 支持（如果生成器返回 async 模式）。

```typescript
// parseExternalId 新增
if (externalId.startsWith('COMFYUI:')) {
  const parts = externalId.split(':')
  const type = parts[1]
  const requestId = parts.slice(2).join(':')
  return { provider: 'COMFYUI', type: type as 'VIDEO' | 'IMAGE', requestId }
}

// formatExternalId 新增
if (provider === 'COMFYUI') {
  return `COMFYUI:${type}:${requestId}`
}
```

**不过更好的做法**是 ComfyUI 生成器直接同步完成（等待结果后才返回），避免走异步轮询系统。

#### 3.3.4 语音绑定 `src/lib/voice/provider-voice-binding.ts`

```typescript
// SupportedAudioProviderKey 增加 'piper-tts'
export type SupportedAudioProviderKey = 'fal' | 'bailian' | 'piper-tts'

// resolveVoiceBindingForProvider 新增 piper-tts 处理
if (providerKey === 'piper-tts') {
  // Piper 不需要参考音频或 voiceId，直接使用 TTS
  // 但可以配置默认音色
  return {
    provider: 'piper-tts',
    source: 'speaker' as VoiceSource,
    voiceName: params.speakerVoice?.voiceType || 'default',
  }
}
```

#### 3.3.5 语音生成 `src/lib/voice/generate-voice-line.ts`

```typescript
// generateVoiceLine 函数增加 piper-tts 分支
} else if (providerKey === 'piper-tts') {
  const generator = createAudioGenerator('piper-tts')
  const result = await generator.generate({
    userId: params.userId,
    text,
    voice: voiceBinding?.voiceName || 'default',
    rate: 1.0,
  })
  if (!result.success || !result.audioUrl) {
    throw new Error('Piper TTS generation failed')
  }
  const audioData = Buffer.from(result.audioUrl.split(',')[1], 'base64')
  generated = {
    audioData,
    audioDuration: getWavDurationFromBuffer(audioData),
  }
}
```

#### 3.3.6 能力目录 `standards/capabilities/image-video.catalog.json`

添加 ComfyUI 模型的能力描述：

```json
{
  "modelType": "image",
  "provider": "comfyui",
  "modelId": "comfyui::sd-xl",
  "capabilities": {
    "image": {
      "resolutionOptions": [
        { "label": "标准", "value": "1024x1024" },
        { "label": "横屏", "value": "1792x1024" },
        { "label": "竖屏", "value": "1024x1792" }
      ]
    }
  }
},
{
  "modelType": "video",
  "provider": "comfyui",
  "modelId": "comfyui::animate-diff",
  "capabilities": {
    "video": {
      "durationOptions": [
        { "label": "2秒", "value": 2 },
        { "label": "4秒", "value": 4 },
        { "label": "8秒", "value": 8 }
      ],
      "resolutionOptions": [
        { "label": "512x512", "value": "512x512" },
        { "label": "1024x1024", "value": "1024x1024" }
      ]
    }
  }
}
```

#### 3.3.7 定价目录 `standards/pricing/image-video.pricing.json`

本地工具定价为 0：

```json
{
  "apiType": "image",
  "provider": "comfyui",
  "modelId": "comfyui::sd-xl",
  "pricing": { "flat": { "flatAmount": 0 } }
},
{
  "apiType": "video",
  "provider": "comfyui",
  "modelId": "comfyui::animate-diff",
  "pricing": { "flat": { "flatAmount": 0 } }
}
```

---

## 四、完整实施步骤

### 第 1 步：安装和配置本地工具

#### 1.1 ComfyUI

```bash
# 安装 ComfyUI（如果还未安装）
git clone https://github.com/comfyanonymous/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt

# 启动 ComfyUI（默认端口 8188）
python main.py

# 下载所需的模型（SDXL、AnimateDiff 等）
# 可以通过 ComfyUI Manager 安装
```

> ComfyUI 支持 `--listen 0.0.0.0` 参数允许局域网访问。
> 
> 确保 ComfyUI 的 `extra_model_paths.yaml` 配置了模型的正确路径。

#### 1.2 Piper TTS

```bash
# 方案一：Docker 运行
docker run -d -p 5000:5000 -v /path/to/piper-models:/models \
  rhasspy/piper-tts-server

# 方案二：本地安装
pip install piper-tts
# 下载中文模型
wget https://huggingface.co/rhasspy/piper-voices/resolve/main/zh/cmu-arctic/medium/zh-cmu-arctic-medium.onnx
# 启动 HTTP 服务
python scripts/piper-tts-server/server.py
```

### 第 2 步：代码修改 (约 6 个文件)

| 步骤 | 文件 | 修改类型 | 预计时间 |
|------|------|---------|---------|
| 2.1 | `src/lib/generators/comfyui/types.ts` | **新建** | 15min |
| 2.2 | `src/lib/generators/comfyui/index.ts` | **新建** | 2h |
| 2.3 | `src/lib/generators/piper-tts/index.ts` | **新建** | 30min |
| 2.4 | `src/lib/generators/factory.ts` | 修改 | 10min |
| 2.5 | `src/lib/voice/provider-voice-binding.ts` | 修改 | 15min |
| 2.6 | `src/lib/voice/generate-voice-line.ts` | 修改 | 20min |
| 2.7 | `src/lib/async-poll.ts` | 修改 | 15min |
| 2.8 | `standards/capabilities/image-video.catalog.json` | 修改 | 10min |
| 2.9 | `standards/pricing/image-video.pricing.json` | 修改 | 5min |
| 2.10 | `scripts/piper-tts-server/server.py` | **新建** | 20min |

#### 2.1 新建 `src/lib/generators/comfyui/types.ts`
#### 2.2 新建 `src/lib/generators/comfyui/index.ts`

**ComfyUI 生成器详细伪代码：**

```typescript
import { BaseImageGenerator, BaseVideoGenerator } from '@/lib/generators/base'
import type { ImageGenerateParams, VideoGenerateParams, GenerateResult } from '@/lib/generators/base'
import { getProviderConfig } from '@/lib/api-config'
import { logInfo, logError } from '@/lib/logging/core'
import { v4 as uuidv4 } from 'uuid'
import type { ComfyUIPromptRequest, ComfyUIQueueResponse, ComfyUIHistoryResponse, ComfyUIConfig } from './types'
import { Readable } from 'stream'

const DEFAULT_CONFIG: ComfyUIConfig = {
  baseUrl: 'http://localhost:8188',
  workflowDir: 'standards/workflows',
  imageWorkflowFile: 'image-workflow.json',
  videoWorkflowFile: 'video-workflow.json',
  defaultSeed: -1,
  timeoutMs: 600000,
  pollIntervalMs: 1000,
}

async function getComfyUIConfig(userId: string): Promise<ComfyUIConfig> {
  try {
    const config = await getProviderConfig(userId, 'comfyui')
    return {
      ...DEFAULT_CONFIG,
      // 用户可通过 ProviderConfig 的额外字段覆盖
      baseUrl: config.baseUrl || DEFAULT_CONFIG.baseUrl,
    }
  } catch {
    return DEFAULT_CONFIG
  }
}

async function uploadImageToComfyUI(config: ComfyUIConfig, imageUrl: string): Promise<string> {
  // 下载图片
  const response = await fetch(imageUrl)
  const buffer = Buffer.from(await response.arrayBuffer())

  // 上传到 ComfyUI /upload/image
  const formData = new FormData()
  const blob = new Blob([buffer], { type: 'image/png' })
  formData.append('image', blob, 'input.png')

  const uploadRes = await fetch(`${config.baseUrl}/upload/image`, {
    method: 'POST',
    body: formData,
  })
  const uploadResult = await uploadRes.json()
  // ComfyUI 返回: { name: 'input.png', subfolder: '', type: 'input' }
  return uploadResult.name
}

async function submitComfyUIPrompt(config: ComfyUIConfig, workflow: object): Promise<string> {
  const clientId = uuidv4()
  const body: ComfyUIPromptRequest = {
    prompt: workflow,
    client_id: clientId,
  }

  const response = await fetch(`${config.baseUrl}/prompt`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  })

  if (!response.ok) {
    const text = await response.text()
    throw new Error(`ComfyUI prompt submission failed: ${response.status} ${text}`)
  }

  const result: ComfyUIQueueResponse = await response.json()
  return result.prompt_id
}

async function pollComfyUIResult(config: ComfyUIConfig, promptId: string): Promise<ComfyUIHistoryResponse[string]> {
  const startTime = Date.now()

  while (Date.now() - startTime < (config.timeoutMs || 600000)) {
    const response = await fetch(`${config.baseUrl}/history/${promptId}`)
    if (response.ok) {
      const history: ComfyUIHistoryResponse = await response.json()
      if (history[promptId]) {
        const result = history[promptId]
        if (result.status.completed) {
          if (result.status.status_str === 'error') {
            throw new Error(`ComfyUI generation failed for prompt ${promptId}`)
          }
          return result
        }
      }
    }
    await new Promise(resolve => setTimeout(resolve, config.pollIntervalMs || 1000))
  }

  throw new Error(`ComfyUI generation timeout for prompt ${promptId}`)
}

function injectPromptIntoWorkflow(workflow: any, prompt: string, seed?: number): void {
  // 遍历所有节点，找到接受 ___PROMPT___ 占位符的节点
  for (const [nodeId, node] of Object.entries(workflow)) {
    const n = node as any
    for (const [key, value] of Object.entries(n.inputs)) {
      if (value === '___PROMPT___') {
        n.inputs[key] = prompt
      }
      if (value === '___SEED___' && seed !== undefined) {
        n.inputs[key] = seed
      }
    }
  }
}

function injectInputImageIntoWorkflow(workflow: any, imageName: string): void {
  // 找到 LoadImage 节点，注入文件名
  for (const [nodeId, node] of Object.entries(workflow)) {
    const n = node as any
    if (n.class_type === 'LoadImage' || n.class_type === 'VHS_LoadImage') {
      if (n.inputs.image === '___INPUT_IMAGE___') {
        n.inputs.image = imageName
      }
    }
  }
}

function getResultImageUrl(config: ComfyUIConfig, history: ComfyUIHistoryResponse[string]): string {
  for (const [, output] of Object.entries(history.outputs)) {
    if (output.images?.length) {
      const img = output.images[0]
      return `${config.baseUrl}/view?filename=${img.filename}&subfolder=${img.subfolder}&type=${img.type}`
    }
    if (output.gifs?.length) {
      const gif = output.gifs[0]
      return `${config.baseUrl}/view?filename=${gif.filename}&subfolder=${gif.subfolder}&type=${gif.type}`
    }
  }
  throw new Error('No image found in ComfyUI output')
}

function getResultVideoUrl(config: ComfyUIConfig, history: ComfyUIHistoryResponse[string]): string {
  for (const [, output] of Object.entries(history.outputs)) {
    if (output.videos?.length) {
      const vid = output.videos[0]
      return `${config.baseUrl}/view?filename=${vid.filename}&subfolder=${vid.subfolder}&type=${vid.type}`
    }
    if (output.gifs?.length) {
      const gif = output.gifs[0]
      return `${config.baseUrl}/view?filename=${gif.filename}&subfolder=${gif.subfolder}&type=${gif.type}`
    }
    if (output.images?.length) {
      const img = output.images[0]
      return `${config.baseUrl}/view?filename=${img.filename}&subfolder=${img.subfolder}&type=${img.type}`
    }
  }
  throw new Error('No video found in ComfyUI output')
}

export class ComfyUIImageGenerator extends BaseImageGenerator {
  protected async doGenerate(params: ImageGenerateParams): Promise<GenerateResult> {
    const config = await getComfyUIConfig(params.userId)
    logInfo(`[ComfyUI] Generating image for user ${params.userId}`)

    // 加载工作流模板
    const workflowPath = `${config.workflowDir}/${config.imageWorkflowFile}`
    const workflow = JSON.parse(await readFile(workflowPath, 'utf-8'))

    // 注入 prompt
    const seed = params.options?.seed as number || config.defaultSeed || -1
    injectPromptIntoWorkflow(workflow, params.prompt, seed)

    // 如果有参考图片，上传并注入
    if (params.referenceImages?.length) {
      const imageName = await uploadImageToComfyUI(config, params.referenceImages[0])
      injectInputImageIntoWorkflow(workflow, imageName)
    }

    // 提交到 ComfyUI
    const promptId = await submitComfyUIPrompt(config, workflow)
    logInfo(`[ComfyUI] Image prompt submitted: ${promptId}`)

    // 等待结果
    const history = await pollComfyUIResult(config, promptId)
    const imageUrl = getResultImageUrl(config, history)

    return { success: true, imageUrl }
  }
}

export class ComfyUIVideoGenerator extends BaseVideoGenerator {
  protected async doGenerate(params: VideoGenerateParams): Promise<GenerateResult> {
    const config = await getComfyUIConfig(params.userId)
    logInfo(`[ComfyUI] Generating video for user ${params.userId}`)

    const workflowPath = `${config.workflowDir}/${config.videoWorkflowFile}`
    const workflow = JSON.parse(await readFile(workflowPath, 'utf-8'))

    // 上传输入图片
    const imageName = await uploadImageToComfyUI(config, params.imageUrl)
    injectInputImageIntoWorkflow(workflow, imageName)

    // 注入 prompt
    if (params.prompt) {
      injectPromptIntoWorkflow(workflow, params.prompt, params.options?.seed as number)
    }

    const promptId = await submitComfyUIPrompt(config, workflow)
    logInfo(`[ComfyUI] Video prompt submitted: ${promptId}`)

    const history = await pollComfyUIResult(config, promptId)
    const videoUrl = getResultVideoUrl(config, history)

    return { success: true, videoUrl }
  }
}
```

> **需要额外依赖：** 无。ComfyUI 生成器只用 `fetch` 和标准库，不引入额外依赖。

#### 2.3 新建 `src/lib/generators/piper-tts/index.ts`

```typescript
import { BaseAudioGenerator } from '@/lib/generators/base'
import type { AudioGenerateParams, GenerateResult } from '@/lib/generators/base'
import { getProviderConfig } from '@/lib/api-config'
import { logInfo, logError } from '@/lib/logging/core'

const DEFAULT_PIPER_URL = 'http://localhost:5000'

export class PiperTTSGenerator extends BaseAudioGenerator {
  protected async doGenerate(params: AudioGenerateParams): Promise<GenerateResult> {
    let baseUrl = DEFAULT_PIPER_URL
    try {
      const config = await getProviderConfig(params.userId, 'piper-tts')
      baseUrl = config.baseUrl || DEFAULT_PIPER_URL
    } catch {
      // 使用默认地址
    }

    logInfo(`[PiperTTS] Generating audio for user ${params.userId}`)

    const response = await fetch(`${baseUrl}/tts`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        text: params.text,
        voice: params.voice || 'default',
        rate: params.rate || 1.0,
      }),
    })

    if (!response.ok) {
      const errText = await response.text().catch(() => '')
      throw new Error(`Piper TTS failed: ${response.status} ${errText}`)
    }

    const audioBuffer = Buffer.from(await response.arrayBuffer())
    const audioBase64 = audioBuffer.toString('base64')

    return {
      success: true,
      audioUrl: `data:audio/wav;base64,${audioBase64}`,
    }
  }
}
```

#### 2.4 修改 `src/lib/generators/factory.ts`

```typescript
// 在文件顶部新增导入
import { ComfyUIImageGenerator, ComfyUIVideoGenerator } from './comfyui'
import { PiperTTSGenerator } from './piper-tts'

// createImageGenerator switch 中新增
case 'comfyui':
  return new ComfyUIImageGenerator()

// createVideoGenerator switch 中新增
case 'comfyui':
  return new ComfyUIVideoGenerator()

// createAudioGenerator switch 中新增
case 'piper-tts':
  return new PiperTTSGenerator()
```

#### 2.5 修改 `src/lib/voice/provider-voice-binding.ts`

```typescript
// 将 SupportedAudioProviderKey 改为：
export type SupportedAudioProviderKey = 'fal' | 'bailian' | 'piper-tts'

// normalizeProviderKey 函数：
function normalizeProviderKey(providerKey: string): SupportedAudioProviderKey | null {
  if (providerKey === 'fal' || providerKey === 'bailian' || providerKey === 'piper-tts') {
    return providerKey
  }
  return null
}

// 新增 PiperTTSVoiceBinding 类型
export type PiperTTSVoiceGenerationBinding = {
  provider: 'piper-tts'
  source: VoiceSource
  voiceName: string
}

// VoiceGenerationBinding 联合类型中新增
export type VoiceGenerationBinding =
  | FalVoiceGenerationBinding
  | BailianVoiceGenerationBinding
  | PiperTTSVoiceGenerationBinding

// resolveVoiceBindingForProvider 新增分支
if (providerKey === 'piper-tts') {
  const voiceName = params.speakerVoice?.voiceType || 'default'
  return {
    provider: 'piper-tts',
    source: 'speaker',
    voiceName,
  }
}
```

#### 2.6 修改 `src/lib/voice/generate-voice-line.ts`

```typescript
// generateVoiceLine 函数中，在 else if (providerKey === 'bailian') 分支后新增：
} else if (providerKey === 'piper-tts') {
  const { createAudioGenerator } = await import('@/lib/generators/factory')
  const generator = createAudioGenerator('piper-tts')
  const result = await generator.generate({
    userId: params.userId,
    text,
    voice: voiceBinding?.voiceName || 'default',
    rate: 1.0,
  })
  if (!result.success || !result.audioUrl) {
    throw new Error(result.error || 'Piper TTS generation failed')
  }
  const base64Data = result.audioUrl.split(',')[1]
  if (!base64Data) {
    throw new Error('Piper TTS: invalid audio data')
  }
  const audioData = Buffer.from(base64Data, 'base64')
  generated = {
    audioData,
    audioDuration: getWavDurationFromBuffer(audioData),
  }
```

#### 2.7 修改 `src/lib/async-poll.ts`

如果 ComfyUI 生成器走异步模式，需要在 `parseExternalId`、`formatExternalId`、`pollAsyncTask` 中增加 ComfyUI 支持。

> **建议：** ComfyUI 生成器采用**同步等待模式**（生成器内部完成轮询），这样不需要走异步系统，改动最小。

如果选择异步模式：

```typescript
// parseExternalId 函数
if (externalId.startsWith('COMFYUI:')) {
  const parts = externalId.split(':')
  const type = parts[1]
  const requestId = parts.slice(2).join(':')
  if ((type !== 'VIDEO' && type !== 'IMAGE') || !requestId) {
    throw new Error(`无效 COMFYUI externalId: "${externalId}"`)
  }
  return {
    provider: 'COMFYUI',
    type: type as 'VIDEO' | 'IMAGE',
    requestId,
  }
}

// formatExternalId 函数
if (provider === 'COMFYUI') {
  return `COMFYUI:${type}:${requestId}`
}

// pollAsyncTask switch
case 'COMFYUI':
  return await pollComfyUITask(parsed.requestId, userId)
```

#### 2.8 新增 `scripts/piper-tts-server/server.py`

见上文 3.2.4 节。

### 第 3 步：配置 ComfyUI 工作流模板

用户需要在 ComfyUI 中手动创建以下工作流并导出为 JSON：

1. **图片生成工作流** (`standards/workflows/image-workflow.json`)
   - 使用 KSampler + CheckpointLoader + CLIPTextEncode + EmptyLatentImage + VAE Decode + SaveImage
   - Prompt 输入节点使用 `___PROMPT___` 占位符
   - Seed 输入使用 `___SEED___` 占位符

2. **图生视频工作流** (`standards/workflows/video-workflow.json`)
   - 使用 AnimateDiff / SVD / I2V 等模型
   - 输入图片使用 `LoadImage` 节点，image 字段填 `___INPUT_IMAGE___`
   - Prompt 使用 `___PROMPT___` 占位符

### 第 4 步：系统配置

在 waoowaoo 的提供商配置页面添加：

```json
// ComfyUI 配置（customProviders）
{
  "id": "comfyui",
  "name": "ComfyUI (本地)",
  "baseUrl": "http://localhost:8188",
  "apiMode": "official"
}

// Piper TTS 配置
{
  "id": "piper-tts",
  "name": "Piper TTS (本地)",
  "baseUrl": "http://localhost:5000",
  "apiMode": "official"
}
```

在用户偏好中添加自定义模型：

```json
// customModels 示例
[
  {
    "modelId": "sd-xl",
    "modelKey": "comfyui::sd-xl",
    "provider": "comfyui",
    "type": "image",
    "name": "ComfyUI SDXL (本地)"
  },
  {
    "modelId": "animate-diff",
    "modelKey": "comfyui::animate-diff",
    "provider": "comfyui",
    "type": "video",
    "name": "ComfyUI AnimateDiff (本地)"
  },
  {
    "modelId": "piper-default",
    "modelKey": "piper-tts::piper-default",
    "provider": "piper-tts",
    "type": "audio",
    "name": "Piper TTS (本地)"
  }
]
```

---

## 五、注意事项与风险

### 5.1 ComfyUI 依赖 GPU

- 图片和视频生成都需要 GPU（NVIDIA CUDA 推荐）
- 视频生成需要较大显存（至少 8GB，推荐 16GB+）
- 可以使用 CPU 模式但速度极慢

### 5.2 ComfyUI 工作流模板维护

- 用户升级模型时需要同步更新工作流模板
- 不同模型需要不同的工作流结构
- 建议为每种常见任务准备一个模板

### 5.3 Piper TTS 中文模型

- Piper 的中文模型在 [HuggingFace](https://huggingface.co/rhasspy/piper-voices/tree/main/zh) 上可以下载
- 推荐使用 `zh-cmu-arctic-medium` 模型（速度与质量平衡）
- 如果对中文质量要求高，可以考虑 [GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)（但配置更复杂）

### 5.4 并发与性能

- ComfyUI 默认单线程处理队列
- 如果 waoowaoo 同时提交多个任务，ComfyUI 会排队顺序处理
- 建议在 ComfyUI 端配置多个队列 Worker 或使用 ComfyUI Manager 的队列管理

### 5.5 对象存储适配

- 目前 waoowaoo 所有生成的媒体文件会上传到对象存储（MinIO/S3/COS）
- ComfyUI 生成的结果需要：先通过 `/view` 接口下载 → 再上传到对象存储
- 这个流程在 Worker 中已经存在类似逻辑（`downloadResultUrl` → `uploadObject`）

### 5.6 错误处理

- ComfyUI 可能因 GPU OOM、缺少模型、参数错误等原因失败
- 生成器需要做好异常捕获和错误报告
- Piper TTS 需要确保服务已启动，否则返回连接失败

---

## 六、测试方案

### 6.1 ComfyUI 连通性测试

```bash
# 测试 ComfyUI API 是否正常
curl http://localhost:8188/prompt
# 应返回: { "exec_info": { "queue_remaining": 0 } }
```

### 6.2 Piper TTS 连通性测试

```bash
# 测试 Piper HTTP 服务
curl -X POST http://localhost:5000/tts \
  -H "Content-Type: application/json" \
  -d '{"text": "你好世界", "voice": "default"}' \
  --output test.wav
```

### 6.3 单元测试

- `tests/unit/generator/comfyui.test.ts` — 测试 ComfyUI 生成器的 mock 调用
- `tests/unit/generator/piper-tts.test.ts` — 测试 Piper TTS 生成器

### 6.4 集成测试

- `tests/integration/provider/comfyui.test.ts` — 连接真实 ComfyUI 实例测试
- `tests/integration/provider/piper-tts.test.ts` — 连接真实 Piper HTTP 服务测试

---

## 七、后续扩展

### 7.1 更多本地模型

| 模型 | 用途 | 接入方式 |
|------|------|---------|
| Stable Diffusion 3.5 | 图片生成 | 通过 ComfyUI 工作流 |
| Flux | 图片生成 | 通过 ComfyUI 工作流 |
| CogVideo | 视频生成 | 通过 ComfyUI 工作流 |
| GPT-SoVITS | 高质量中文 TTS | 新增独立 Generator |
| Fish Speech | 中文 TTS | 新增独立 Generator |
| Whisper | 语音识别（ASR） | 新增独立 Generator |

### 7.2 ComfyUI 工作流管理页面

未来可以在 waoowaoo 的 UI 中增加工作流管理：
- 上传/下载工作流模板
- 可视化管理各工作流的参数映射
- 测试工作流连通性

### 7.3 自动模型检测

启动时自动检测 ComfyUI 已安装的模型，自动生成可选的工作流配置。
