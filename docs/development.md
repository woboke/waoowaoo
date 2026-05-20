# waoowaoo AI 视频工作室 — 开发指南

## 1. 前置要求

| 工具 | 版本 | 说明 |
|------|---------|-------|
| Node.js | >= 18.18.0 | 推荐 LTS 版本 |
| npm | >= 9.0.0 | 随 Node.js 安装 |
| Docker Desktop | 最新版 | 用于 MySQL、Redis、MinIO |
| Git | 最新版 | 用于版本控制 |

## 2. 本地开发环境搭建

### 2.1 快速开始

```bash
# 克隆仓库
git clone https://github.com/saturndec/waoowaoo.git
cd waoowaoo

# 复制环境文件（必须在 npm install 之前完成）
cp .env.example .env

# 编辑 .env — 添加你的 AI API 密钥（参见第 4 节）
# NEXTAUTH_URL 默认为 http://localhost:3000，保持不动

# 安装依赖
npm install

# 启动基础设施服务（MySQL、Redis、MinIO）
docker compose up mysql redis minio -d

# 初始化数据库 schema
npx prisma db push

# 启动开发服务器（Next.js + Workers + Watchdog + Bull Board）
npm run dev
```

### 2.2 基础设施端口

| 服务 | 内部端口 | 外部端口 |
|---------|---------------|---------------|
| MySQL | 3306 | 13306 |
| Redis | 6379 | 16379 |
| MinIO S3 API | 9000 | 19000 |
| MinIO Console | 9001 | 19001 |
| Next.js (开发) | 3000 | 3000 |
| Next.js (Docker) | 3000 | 13000 |
| Bull Board | 3010 | 13010 |

### 2.3 环境变量 (.env)

```
# 数据库
DATABASE_URL="mysql://root:waoowaoo123@localhost:13306/waoowaoo"

# Redis
REDIS_HOST=localhost
REDIS_PORT=16379

# 存储 (MinIO)
STORAGE_TYPE=minio
MINIO_ENDPOINT=http://localhost:19000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=minioadmin

# 认证
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-here

# AI API 密钥（至少需要 LLM_API_KEY + FAL_API_KEY）
LLM_API_KEY=sk-...          # OpenAI / OpenRouter 兼容
FAL_API_KEY=...             # FAL AI（图片 + 视频 + 语音）
GOOGLE_AI_KEY=...           # Google Gemini
ARK_API_KEY=...             # 火山引擎 (Seedream + Seedance)
QWEN_API_KEY=...            # 阿里云百炼 (声音设计)
```

## 3. 项目结构

```
waoowaoo/
├── src/
│   ├── app/
│   │   ├── [locale]/          # 页面（home、workspace、auth 等）
│   │   ├── api/               # API 路由
│   │   ├── m/                 # 移动端页面
│   │   └── globals.css        # 全局样式
│   ├── components/            # React UI 组件
│   │   ├── ui/                # 基础 UI 原语
│   │   ├── shared/            # 跨功能组件
│   │   ├── task/              # 任务进度组件
│   │   ├── voice/             # 语音生成 UI
│   │   └── ...
│   ├── features/
│   │   └── video-editor/      # 基于 Remotion 的视频编辑器
│   ├── hooks/                 # 自定义 React Hook
│   ├── contexts/              # React 上下文 (Toast 等)
│   ├── lib/                   # 核心业务逻辑
│   │   ├── workers/           # BullMQ 工作者 (image, video, voice, text)
│   │   │   └── handlers/      # ~48 个任务处理器文件
│   │   ├── workflow-engine/   # 工作流定义和注册中心
│   │   ├── novel-promotion/   # 小说转视频管线各阶段
│   │   ├── task/              # 任务系统（客户端、发布器、队列等）
│   │   ├── run-runtime/       # 工作流执行运行时
│   │   ├── model-gateway/     # 统一 AI 模型访问
│   │   ├── providers/         # AI 提供商集成
│   │   ├── generators/        # 图片/视频生成工厂
│   │   ├── billing/           # 用量跟踪与成本管理
│   │   ├── storage/           # 文件存储抽象
│   │   ├── media/             # 媒体对象管理
│   │   ├── llm/               # LLM 聊天补全与流式传输
│   │   ├── voice/             # 语音合成
│   │   ├── lipsync/           # 唇形同步视频生成
│   │   ├── image-generation/  # 图片生成计数管理
│   │   ├── projects/          # 项目验证与命名
│   │   ├── assets/            # 素材中心服务
│   │   ├── ai-runtime/        # AI 步骤执行运行时
│   │   ├── prompt-i18n/       # 国际化提示词
│   │   ├── config-service.ts  # 统一配置服务
│   │   └── sse/               # 服务器推送事件
│   ├── types/                 # TypeScript 类型定义
│   └── i18n/                  # 国际化配置
├── prisma/
│   ├── schema.prisma          # 数据库 schema（30+ 模型）
│   └── migrations/            # 数据库迁移
├── tests/
│   ├── unit/                  # 单元测试
│   ├── integration/           # 集成测试
│   ├── system/                # 系统/E2E 测试
│   ├── concurrency/           # 并发测试
│   ├── contracts/             # 契约测试
│   ├── regression/            # 回归测试
│   ├── fixtures/              # 测试夹具
│   └── helpers/               # 测试辅助工具
├── scripts/                   # 实用脚本
│   ├── guards/                # 架构约定守卫脚本
│   └── migrations/            # 数据迁移脚本
├── standards/                 # 配置标准
│   ├── capabilities/          # 模型能力目录
│   ├── pricing/               # 定价目录
│   └── prompt-canary/         # JSON 输出金丝雀测试
├── messages/                  # i18n 消息文件
├── docker-compose.yml         # Docker 部署配置
├── Dockerfile                 # 多阶段 Docker 构建
└── package.json               # 100+ 脚本
```

## 4. AI 提供商设置

在 `.env` 中配置 API 密钥，或登录后通过设置 UI 配置：

### 最低必需
- **LLM_API_KEY**（OpenAI / OpenRouter 兼容）：用于文本分析、剧本、分镜
- **FAL_API_KEY**：用于图片生成和视频生成

### 完整功能所需
- **GOOGLE_AI_KEY**：基于 Gemini 的图片生成（备选）
- **ARK_API_KEY**（火山引擎）：Seedream 图片 + Seedance 视频
- **QWEN_API_KEY**（百炼）：声音设计 / TTS

> 查看设置页面 → 提供商配置，获取分步指南。

## 5. 可用的 npm 脚本

### 开发

| 脚本 | 说明 |
|--------|-------------|
| `npm run dev` | 启动所有开发服务（Next.js + Workers + Watchdog + Board） |
| `npm run dev:next` | 仅启动 Next.js 开发服务器 |
| `npm run dev:worker` | 仅启动工作者进程 |
| `npm run dev:watchdog` | 仅启动看门狗 |
| `npm run dev:board` | 仅启动 Bull Board UI |

### 构建与启动

| 脚本 | 说明 |
|--------|-------------|
| `npm run build` | 生成 Prisma 客户端 + Next.js 构建 |
| `npm run start` | 生产环境启动（所有服务） |
| `npm run typecheck` | TypeScript 类型检查 (`tsc --noEmit`) |
| `npm run lint` | ESLint 代码检查 |
| `npm run lint:all` | 检查整个项目 |

### 测试

| 脚本 | 说明 |
|--------|-------------|
| `npm run test:unit:all` | 运行所有单元测试 |
| `npm run test:integration:api` | API 集成测试 |
| `npm run test:integration:provider` | 提供商集成测试 |
| `npm run test:integration:chain` | 链式集成测试 |
| `npm run test:integration:task` | 任务集成测试 |
| `npm run test:system` | 系统/E2E 测试 |
| `npm run test:billing:coverage` | 完整计费测试带覆盖率 |
| `npm run test:behavior:full` | 行为测试（守卫 + 单元 + API + 提供商 + 链式） |
| `npm run test:all` | 运行所有测试（守卫 + 单元 + 计费 + 集成 + 系统 + 回归） |
| `npm run test:regression` | 完整回归测试套件 |

### 守卫脚本

| 脚本 | 说明 |
|--------|-------------|
| `npm run check:api-handler` | 验证 API 路由处理器模式 |
| `npm run check:config-center-guards` | 模型配置约定合规性 |
| `npm run check:test-coverage-guards` | 测试覆盖率质量检查 |
| `npm run check:no-api-direct-llm-call` | 确保 API 中无直接 LLM 调用 |
| `npm run check:image-urls-contract` | 图片 URL 约定验证 |
| `npm run check:prompt-i18n` | 提示词国际化检查 |
| `npm run check:prompt-json-canary` | JSON 输出约定金丝雀测试 |
| `npm run check:requirements-matrix` | 需求覆盖率矩阵 |

### 验证

| 脚本 | 说明 |
|--------|-------------|
| `npm run verify:commit` | 代码检查 + 类型检查 + 所有测试 |
| `npm run verify:push` | 代码检查 + 类型检查 + 所有测试 + 构建 |

### 数据库迁移

| 脚本 | 说明 |
|--------|-------------|
| `npm run migrate:model-config-contract` | 迁移模型配置格式 |
| `npm run migrate:capability-selections` | 迁移能力选择 |
| `npm run migrate:custom-pricing-v2` | 迁移自定义定价格式 |
| `npm run migrate:image-urls-contract` | 迁移图片 URL 引用 |
| `npm run migrate:gateway-route-openai-compat` | 迁移网关路由 |

### 媒体与备份

| 脚本 | 说明 |
|--------|-------------|
| `npm run backup:media-safety` | 备份媒体引用 |
| `npm run media:backfill-refs` | 回填缺失的媒体引用 |

## 6. 数据库

### Schema 管理

```bash
# 推送 schema 变更到数据库（开发环境）
npx prisma db push

# schema 变更后生成 Prisma 客户端
npx prisma generate

# 打开 Prisma Studio（GUI 数据库浏览器）
npx prisma studio

# 创建迁移
npx prisma migrate dev --name <migration-name>

# 在生产环境应用迁移
npx prisma migrate deploy
```

### 核心模型

参见 `prisma/schema.prisma` 获取完整 schema（1001 行，30+ 模型）。核心模型：

- `Project` / `NovelPromotionProject`
- `NovelPromotionCharacter` / `CharacterAppearance`
- `NovelPromotionLocation` / `LocationImage`
- `NovelPromotionEpisode` / `NovelPromotionClip` / `NovelPromotionShot`
- `NovelPromotionStoryboard` / `NovelPromotionPanel` / `SupplementaryPanel`
- `NovelPromotionVoiceLine`
- `VideoEditorProject`
- `Task` / `TaskEvent`
- `GraphRun` / `GraphStep` / `GraphStepAttempt` / `GraphEvent` / `GraphCheckpoint` / `GraphArtifact`
- `MediaObject`
- `UserBalance` / `BalanceFreeze` / `BalanceTransaction`
- `GlobalCharacter` / `GlobalLocation` / `GlobalVoice` / `GlobalAssetFolder`

## 7. 添加新的任务处理器

1. **定义任务类型**：在 `src/lib/task/types.ts` 的 `TASK_TYPE` 中添加
2. **创建处理器**：在 `src/lib/workers/handlers/` 中添加文件
3. **注册**：在对应的工作者中导入并注册（`image.worker.ts`、`video.worker.ts`、`voice.worker.ts`、`text.worker.ts`）
4. **测试**：在 `tests/unit/worker/` 中添加单元测试
5. **计费**：如果需要计费，在计费系统中添加条目（`src/lib/billing/`）
6. **路由覆盖**：如有需要，更新测试覆盖率守卫

## 8. 添加新的提供商

1. **提供商目录**：在 `src/lib/providers/` 或 `src/lib/generators/` 下创建
2. **网关集成**：在 `src/lib/model-gateway/` 中注册
3. **能力**：如果是内置的，添加到 `standards/capabilities/`
4. **定价**：如果是内置的，添加到 `standards/pricing/`
5. **配置服务**：如有需要，更新 `src/lib/config-service.ts`
6. **测试**：在 `tests/integration/provider/` 中添加集成测试

## 9. 测试指南

### 编写测试

- **单元测试**: 使用 mock 依赖测试单个函数
- **集成测试**: 测试 API 路由、提供商调用、任务链
- **系统测试**: 测试完整工作流
- **测试引导**: 使用 `BILLING_TEST_BOOTSTRAP=1` 或 `SYSTEM_TEST_BOOTSTRAP=1` 环境变量

### 测试模式

```typescript
import { describe, it, expect, vi } from 'vitest'

describe('功能名称', () => {
  it('应该做某件具体的事', () => {
    // 准备
    // 执行
    // 断言
  })
})
```

### 运行测试

```bash
# 单个测试文件
npx vitest run tests/unit/worker/voice-worker.test.ts

# 监视模式（开发环境）
npx vitest tests/unit/worker/voice-worker.test.ts

# 带覆盖率
npx vitest run --coverage tests/unit/billing
```

## 10. Docker 部署

### 生产构建

```bash
# 构建并启动所有服务
docker compose up -d --build

# 查看日志
docker compose logs -f

# 停止所有服务
docker compose down

# 完全重置（警告：会删除所有数据）
docker compose down -v
```

### 预构建镜像

```bash
# 拉取最新镜像
docker pull ghcr.io/saturndec/waoowaoo:latest

# 使用下载的 docker-compose.yml 启动
curl -O https://raw.githubusercontent.com/saturndec/waoowaoo/main/docker-compose.yml
docker compose up -d
```

### 多阶段 Docker 构建

`Dockerfile` 包含 3 个阶段：
1. **deps**: 安装依赖 (`npm ci`)
2. **builder**: 构建 Next.js 应用
3. **runner**: 生产镜像，使用 tini 初始化系统

## 11. CI/CD 与质量关卡

CI 管线运行以下检查：

1. `npm run lint:all` — 整个项目的 ESLint 检查
2. `npm run typecheck` — TypeScript 编译检查
3. `npm run test:guards` — 所有架构约定守卫脚本
4. `npm run test:behavior:full` — 完整行为测试套件
5. `npm run build` — 生产构建验证

Pre-commit 钩子（Husky）强制执行代码检查和基础检查。

## 12. 代码风格与约定

- **语言**: TypeScript（tsconfig 中启用严格模式）
- **框架**: Next.js 15 App Router + React 19
- **路径别名**: `@/*` 映射到 `src/*`
- **格式化**: ESLint 9 + Next.js 配置
- **CSS**: Tailwind CSS v4（工具优先）
- **约定**:
  - 生产代码中不写注释
  - 添加新代码时遵循现有模式
  - 所有 AI 提示词必须支持 i18n（由守卫检查）
  - 媒体引用使用 `mediaId` 而非原始 URL
  - API 路由不能直接调用 LLM（由守卫检查）
  - 任务必须纯异步（无同步回退）

## 13. 故障排除

### 常见问题

**数据库表未找到：**
```bash
npx prisma db push
```

**端口冲突：**
- 编辑 `docker-compose.yml` 更改端口映射
- 相应更新 `.env`

**Docker MySQL 认证错误：**
```bash
docker compose down -v
docker compose up mysql redis minio -d
npx prisma db push
```

**升级后浏览器缓存过期：**
- 清除浏览器缓存或使用无痕模式

**工作者不处理任务：**
- 检查 Redis 连接
- 检查 `QUEUE_CONCURRENCY_*` 环境变量
- 检查 Bull Board `http://localhost:13010/admin/queues`

### 调试模式

```bash
# 启用调试日志
LOG_LEVEL=DEBUG

# 查看 Bull 队列仪表盘
# 访问 http://localhost:13010/admin/queues

# 查看工作者日志
docker compose logs -f app
```

## 14. 参考

- [README.md](../README.md) — 面向用户的文档
- [CHANGELOG.md](../CHANGELOG.md) — 发布历史
- [设计文档](./design.md) — 系统架构
- [Prisma Schema](../prisma/schema.prisma) — 完整数据模型（1001 行）
- [Docker Compose](../docker-compose.yml) — 基础设施配置
- [Next.js 文档](https://nextjs.org/docs)
- [Prisma 文档](https://www.prisma.io/docs)
- [BullMQ 文档](https://docs.bullmq.io/)
