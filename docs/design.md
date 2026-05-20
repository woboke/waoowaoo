# waoowaoo AI 视频工作室 — 设计文档

## 1. 项目概述

waoowaoo 是一个由 AI 驱动的短剧 / 漫画视频制作工具。它以小说文本作为输入，自动生成包含分镜、角色、场景、旁白和视频合成的完整视频。

**版本**: 0.4.1 (Beta)
**技术栈**: Next.js 15 + React 19, MySQL + Prisma ORM, Redis + BullMQ, Tailwind CSS v4

---

## 2. 系统架构

```
┌──────────────────────────────────────────────────────────────────┐
│                        Browser (Next.js App)                      │
│  [Locale] home | workspace/[projectId] | asset-hub | auth | dev  │
└──────────────────────────┬───────────────────────────────────────┘
                           │ HTTP / SSE
┌──────────────────────────▼───────────────────────────────────────┐
│                     Next.js API Routes (/api/*)                    │
│  novel-promotion/ | projects/ | tasks/ | runs/ | sse/ | auth/... │
└──────┬────────────────────────────┬──────────────────────────────┘
       │                            │
┌──────▼──────────┐    ┌───────────▼──────────────────────────────┐
│   Prisma ORM    │    │          BullMQ Queues                    │
│   (MySQL)       │    │  image | video | voice | text             │
└─────────────────┘    └───────────┬──────────────────────────────┘
                                   │
                          ┌────────▼──────────┐
                          │   Worker Pool      │
                          │  (tsx --watch)     │
                          │                    │
                          │  Image Worker      │
                          │  Video Worker      │
                          │  Voice Worker      │
                          │  Text Worker       │
                          └────────────────────┘
```

### 2.1 核心服务

| 服务 | 技术 | 用途 |
|---------|-----------|---------|
| Web 应用 | Next.js 15 (App Router) | UI 渲染，API 路由 |
| 数据库 | MySQL 8.0 | 持久化存储 |
| 缓存/队列 | Redis 7 + BullMQ | 任务排队，任务状态管理 |
| 对象存储 | MinIO / S3 / COS | 媒体文件（图片、视频、音频） |
| 工作池 | BullMQ Workers | 后台 AI 任务处理 |
| 看门狗 | 自定义脚本 | 任务租约强制执行、恢复 |

### 2.2 部署拓扑 (Docker)

```
docker-compose.yml
├── mysql:8.0        → port 13306
├── redis:7-alpine   → port 16379
├── minio            → port 19000 (S3 API), 19001 (Console)
└── app              → port 13000 (Next.js), 13010 (Bull Board)
    ├── Next.js server
    ├── BullMQ Worker
    ├── Watchdog
    └── Bull Board (queue monitoring)
```

---

## 3. 数据模型

数据模型定义在 `prisma/schema.prisma` 中，包含 **30+ 个模型**。主要实体分组：

### 3.1 用户与认证

```
User ── Account (OAuth)
  ├── Session
  ├── UserPreference (模型配置，API 密钥)
  ├── UserBalance + BalanceTransaction + BalanceFreeze (计费)
  └── Project[]
```

### 3.2 项目与小说推广

```
Project ── NovelPromotionProject
  ├── NovelPromotionCharacter[] ── CharacterAppearance[]
  ├── NovelPromotionLocation[]  ── LocationImage[]
  ├── NovelPromotionEpisode[]
  │     ├── NovelPromotionClip[] ── NovelPromotionShot[]
  │     ├── NovelPromotionStoryboard[] ── NovelPromotionPanel[] + SupplementaryPanel[]
  │     ├── NovelPromotionVoiceLine[]
  │     └── VideoEditorProject
  └── UsageCost[]
```

### 3.3 任务与工作流引擎

```
Task (任务跟踪)
  └── TaskEvent[] (生命周期事件)

GraphRun (工作流执行)
  ├── GraphStep[] ── GraphStepAttempt[]
  ├── GraphEvent[] (SSE 流推送)
  ├── GraphCheckpoint[] (状态持久化)
  └── GraphArtifact[]
```

### 3.4 素材中心

```
GlobalAssetFolder
  ├── GlobalCharacter[] ── GlobalCharacterAppearance[]
  ├── GlobalLocation[]   ── GlobalLocationImage[]
  └── GlobalVoice[]
```

### 3.5 媒体管理

```
MediaObject (统一媒体跟踪)
  ← 被所有模型中的图片/视频/音频字段引用
  ├── publicId (唯一，用于 URL 生成)
  ├── storageKey (唯一，S3/对象存储键)
  ├── sha256, mimeType, sizeBytes, width, height, durationMs
  └── LegacyMediaRefBackup (迁移安全性)
```

---

## 4. 工作流：小说 → 视频管线

### 4.1 主要处理阶段

```
小说文本
    │
    ▼
[1] 故事分析 (analyze_novel)
    ├── 提取角色 (analyze_characters)
    ├── 提取场景 (analyze_locations)
    ├── 提取道具 (analyze_props)
    └── 全局分析 (analyze_global)
    │
    ▼
[2] 故事 → 剧本 (story_to_script_run workflow)
    ├── split_clips: 将文本分割成片段
    ├── screenplay_convert: 将片段转换为剧本格式
    └── persist_script_artifacts: 保存结果
    │
    ▼
[3] 剧本 → 分镜 (script_to_storyboard_run workflow)
    ├── plan_panels: 阶段 1 - 基础面板规划
    ├── detail_panels:
    │   ├── 阶段 2-摄影: 镜头规则
    │   ├── 阶段 2-表演: 表演指导
    │   └── 阶段 3: 细节优化，video_prompt
    ├── voice_analyze: 对话/旁白分析
    └── persist_storyboard_artifacts
    │
    ▼
[4] 图片生成 (并行)
    ├── image_character: 生成角色形象图片
    ├── image_location: 生成场景图片
    ├── image_panel: 生成分镜面板图片
    └── panel_variant: 生成面板变体
    │
    ▼
[5] 语音生成
    ├── voice_design: 设计声音角色
    ├── voice_analyze: 将对话映射到面板
    └── voice_line: 为每句台词生成音频
    │
    ▼
[6] 视频生成
    ├── video_panel: 将面板转换为视频片段
    │   ├── 普通模式
    │   └── 首尾帧模式
    ├── lip_sync: 唇形同步视频生成
    └── 视频编辑器组装 (基于 Remotion)
```

### 4.2 工作流引擎

定义在 `src/lib/workflow-engine/registry.ts` 中：

```
story_to_script_run workflow:
  步骤                  依赖                  产出物
  ──────────────────────────────────────────────────────────────
  analyze_characters   []                       analysis.characters
  analyze_locations    []                       analysis.locations
  analyze_props        []                       analysis.props
  split_clips          [analyze_*, locations]   clips.split
  screenplay_convert   [split_clips]            screenplay.clip
  persist_*            [screenplay_convert]     (none)

script_to_storyboard_run workflow:
  plan_panels          []                       storyboard.clip.phase1
  detail_panels        [plan_panels]            storyboard.clip.phase2_*
  voice_analyze        [detail_panels]          voice.lines
  persist_*            [detail, voice]          (none)
```

### 4.3 重试与失效

- 每个步骤都有一个 `retryable` 标志
- 重试时，引擎会计算需要失效的下游步骤
- 失效级联：重做 `analyze_characters` 也会使 `split_clips` 和所有 `screenplay_*` 步骤失效
- 按步骤的 `failureMode`：目前仅支持 `fail_run`

---

## 5. 任务与队列系统

### 5.1 队列架构

```
任务提交 ──► 任务服务 ──► BullMQ
                │                    ├── 图片队列 (并发: 50)
                │                    ├── 视频队列 (并发: 50)
                │                    ├── 语音队列 (并发: 20)
                │                    └── 文本队列 (并发: 50)
                │
                └──► SSE 发布器 ──► 客户端 (实时进度)
```

### 5.2 任务生命周期

```
QUEUED → PROCESSING → COMPLETED
                  ↘ FAILED → (重试直到 maxAttempts)
                  ↘ CANCELED
                  ↘ DISMISSED
```

### 5.3 任务类型 (30+)

| 类别 | 任务类型 |
|----------|-----------|
| 分析 | analyze_novel, analyze_global, ai_story_expand |
| 故事→剧本 | story_to_script_run, clips_build, screenplay_convert |
| 剧本→分镜 | script_to_storyboard_run, voice_analyze, regenerate_storyboard_text |
| 图片 | image_panel, image_character, image_location, panel_variant, asset_hub_image |
| 视频 | video_panel, lip_sync |
| 语音 | voice_line, voice_design, asset_hub_voice_design |
| 修改 | modify_asset_image, ai_modify_appearance, ai_modify_location, ai_modify_prop |
| 素材中心 | asset_hub_ai_design_*, asset_hub_ai_modify_*, asset_hub_reference_to_character |
| 其他 | reference_to_character, character_profile_confirm, episode_split_llm, regenerate_group |

---

## 6. 模型网关与提供商系统

### 6.1 架构

```
配置服务 ──► 模型网关 ──► 提供商
                      │
                 ┌────┴────┐
                 │         │
            LLM 路由器   生成器路由器
                 │         │
            ┌────┴──┐  ┌──┴──────┐
            │       │  │         │
         OpenAI   Google  FAL   Bailian
         Compat.  Gemini  AI    (Alibaba)
                           │
                      SiliconFlow
```

### 6.2 提供商支持

| 提供商 | 能力 |
|----------|-------------|
| FAL AI | 图片生成，视频生成 |
| 百炼 (阿里云) | TTS，视频，LLM，声音设计 |
| SiliconFlow | 图片生成 |
| OpenAI 兼容 | LLM（任何支持 OpenAI 格式的提供商） |
| Google Gemini | 图片生成（视觉） |
| Ark (火山引擎) | Seedream（图片），Seedance（视频） |
| OpenRouter | LLM 路由 |

### 6.3 模型配置

- **模型 Key 格式**: `provider::modelId`（例如 `openai::gpt-4o`）
- **优先级**: 项目配置 > 用户偏好 > null
- **能力目录**: `standards/capabilities/` 定义了内置模型能力
- **定价目录**: `standards/pricing/` 定义了每个能力每种模型的成本
- **自定义模型**: 用户可以定义自定义模型 Key 和定价
- **自定义提供商**: 支持 OpenAI 兼容的提供商，自定义 base URL 和 API Key

---

## 7. 存储层

### 7.1 抽象

```
存储接口 (types.ts)
  ├── MinIO / S3 (默认，S3 兼容)
  ├── 本地文件系统 (开发环境)
  └── 腾讯 COS
```

### 7.2 媒体对象系统

- 每个媒体文件（图片、视频、音频）都通过 `MediaObject` 跟踪
- 字段: `publicId`（URL 安全），`storageKey`（对象存储路径），`sha256`，`mimeType`，尺寸，时长
- 媒体引用规范化，使用 `mediaId` 外键而非直接 URL
- 迁移脚本处理旧 URL 到 mediaId 的转换

### 7.3 图片 URL 约定

- 所有对外输出的图片 URL 必须通过统一的图片 URL 服务转换
- 旧的原始 URL 通过 `LegacyMediaRefBackup` 迁移和跟踪
- 守卫脚本 (`check:outbound-image-unification`) 强制执行约定合规性

---

## 8. 计费系统

### 8.1 模式

| 模式 | 行为 |
|------|----------|
| OFF | 免费，不计费 |
| SHADOW | 记录成本但不强制执行 |
| ENFORCE | 强制执行余额 > 0；处理前冻结 |

### 8.2 流程

```
任务提交
  ├── 成本估算 (基于模型 + 定价目录)
  ├── 余额冻结 (从可用余额中扣除)
  ├── 任务处理
  ├── 实际成本结算 (根据实际使用调整)
  └── 交易记录 (BalanceTransaction)
```

### 8.3 核心组件

- `cost.ts`: 成本估算逻辑
- `ledger.ts`: 余额管理（冻结、解冻、结算）
- `service.ts`: 计费操作的 API 入口
- `task-policy.ts`: 按任务类型的计费策略
- `runtime-usage.ts`: 运行时用量记录
- `currency.ts` / `money.ts`: 货币处理

---

## 9. 国际化 (i18n)

- **库**: next-intl v4
- **语言**: 中文 (zh)，英文 (en)
- **消息**: 存储在 `messages/` 目录
- **提示词国际化**: AI 提示词通过 `src/lib/prompt-i18n/` 实现国际化
- **中间件**: `middleware.ts` 处理语言检测和路由
- **守卫**: `check:prompt-i18n` 确保提示词国际化完整性

---

## 10. 前端架构

### 10.1 页面结构

```
app/[locale]/
  ├── page.tsx              (首页/着陆页)
  ├── layout.tsx            (根布局，Provider，导航)
  ├── providers.tsx         (React Query, Toast 等)
  ├── auth/                 (登录/注册)
  ├── home/                 (项目仪表盘)
  ├── workspace/[projectId]/
  │   ├── page.tsx          (主工作区)
  │   ├── components/       (工作区组件)
  │   ├── hooks/            (工作区 Hook)
  │   ├── modes/            (剧本视图，分镜视图等)
  │   └── episode-selection (剧集选择器)
  ├── asset-hub/            (全局素材库)
  ├── profile/              (用户资料，设置)
  └── dev/                  (开发工具)
```

### 10.2 组件库

组织在 `src/components/` 中：

- **ui/**: 基础 UI 组件（按钮、输入框、弹窗等）
- **shared/**: 跨功能共享组件
- **home/**: 项目仪表盘组件
- **story-input/**: 小说文本输入与导入
- **auth/**: 认证表单
- **selectors/**: 模型/项目选择器
- **providers/**: React 上下文 Provider
- **task/**: 任务进度/状态组件
- **media/**: 媒体展示组件
- **image-generation/**: 图片生成 UI
- **voice/**: 语音生成 UI
- **ai-elements/**: AI 生成内容展示
- **assistant/**: AI 助手聊天 UI
- **llm-console/**: LLM 调试控制台

### 10.3 工作区模式

| 模式 | 用途 |
|------|---------|
| 剧本视图 | 编辑和审阅剧本/故事 |
| 分镜视图 | 审阅和编辑分镜面板 |
| 语音工作室 | 管理语音线和音频 |
| 视频舞台 | 视频生成与预览 |
| 视频编辑器 | 完整视频编辑器 (基于 Remotion) |

### 10.4 状态管理

- **服务端状态**: TanStack React Query 用于 API 数据获取和缓存
- **乐观更新**: 自定义乐观更新系统用于即时 UI 反馈（任务目标覆盖，SSE 失效）
- **SSE**: 服务器推送事件 (Server-Sent Events) 用于实时任务进度和工作流状态更新
- **上下文**: React Context 用于全局状态（Toast，Auth）

---

## 11. 日志与可观测性

- **日志库**: `src/lib/logging/` 中的自定义日志系统
- **日志级别**: DEBUG, INFO, WARN, ERROR
- **日志格式**: JSON 结构化日志
- **脱敏**: 自动脱敏敏感 Key（密码、token、apiKey 等）
- **语义日志**: AI 分析日志，用于提示词/响应跟踪
- **文件写入器**: 可选的基于文件的日志输出
- **守卫脚本**: 日志最佳实践的自动验证

---

## 12. 安全性

### 12.1 认证

- **库**: NextAuth.js v4
- **适配器**: Prisma 适配器，基于数据库的会话
- **提供者**: 凭据（邮箱/密码 + bcrypt），支持 OAuth
- **加密**: API 密钥加密存储在数据库中

### 12.2 守卫与约定

项目包含广泛的守卫脚本，在 CI 上运行以强制执行架构约定：

| 守卫 | 用途 |
|-------|---------|
| `no-api-direct-llm-call` | API 路由不能直接调用 LLM |
| `no-internal-task-sync-fallback` | 任务必须是异步的，无同步回退 |
| `no-media-provider-bypass` | 媒体必须通过统一服务 |
| `no-model-key-downgrade` | 模型 Key 必须正确传递 |
| `no-provider-guessing` | 提供商必须显式配置 |
| `no-hardcoded-model-capabilities` | 能力来自目录，非硬编码 |
| `task-loading-guard` | 任务加载模式必须正确 |
| `no-server-mirror-state` | 不在客户端镜像服务端状态 |
| `no-multiple-sources-of-truth` | 每个数据域单一数据源 |
| `image-reference-normalization` | 图片引用必须使用 mediaId |
| `task-submit-compensation` | 正确的任务提交错误处理 |
| `prompt-i18n-guard` | 所有提示词必须支持 i18n |
| `prompt-json-canary` | JSON 输出验证（金丝雀测试） |

---

## 13. 测试策略

测试组织在 `tests/` 中：

```
tests/
  ├── unit/           (工作单元、辅助函数、任务系统的单元测试)
  ├── integration/    (API、提供商、任务链的集成测试)
  ├── concurrency/    (并发计费测试)
  ├── contracts/      (需求矩阵验证)
  ├── system/         (端到端系统测试)
  ├── regression/     (回归测试用例)
  ├── fixtures/       (测试数据夹具)
  ├── helpers/        (测试工具)
  └── setup/          (测试引导设置)
```

测试框架: **Vitest v2**，带覆盖率 (v8)。

---

## 14. 核心依赖

| 类别 | 库 |
|----------|-----------|
| 框架 | Next.js 15, React 19, React DOM 19 |
| 数据库 | Prisma ORM 6, MySQL2, ioredis |
| 队列 | BullMQ 5 |
| AI SDK | ai 6.x, @ai-sdk/openai, @ai-sdk/google, openai, @google/genai |
| 认证 | NextAuth.js 4, bcryptjs |
| 国际化 | next-intl 4 |
| UI | Tailwind CSS v4, lucide-react, @dnd-kit, react-hot-toast |
| 视频 | Remotion 4, @remotion/player, @remotion/cli |
| 存储 | @aws-sdk/client-s3, cos-nodejs-sdk-v5, sharp |
| 开发 | TypeScript 5, ESLint 9, Vitest 2, tsx, concurrently |
