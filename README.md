**English** | [中文](#chinese)

<a id="top"></a>

# ChatStash · 拾语

A Chrome extension and web dashboard for saving AI conversations. It captures answers from pages such as ChatGPT and DeepSeek, stores them in Supabase, and lets you organize, search, and export them later.

This repository is kept as an archived learning project rather than an actively developed product.

## What it does

- Adds a save button next to supported AI replies and converts the conversation to Markdown.
- Supports ChatGPT and DeepSeek through a platform adapter layer.
- Provides a web dashboard with folders, tags, full-text search, and Markdown export.
- Uses Supabase Auth, RPC, and row-level security; the frontend never needs a service key.

[![Architecture overview](docs/screenshots/chatstash-architecture.png)](docs/chatstash-architecture.html)

```text
AI chat page ── content script ──> extension background ──> Supabase
                                                           │
Next.js dashboard ─────────────────────────────────────────┘
```

## Repository layout

```text
apps/
  extension/     Chrome extension (Plasmo, MV3, React, TypeScript)
  web/           Web dashboard (Next.js, Tailwind)
packages/
  adapters/      Platform DOM parsers and Markdown conversion
  shared/        Shared contracts, protocols, and types
supabase/        Migrations, seed data, RPC functions
```

## Run locally

Requires Node.js 20.19 or newer, pnpm, Supabase CLI, and Docker.

```bash
pnpm install
pnpm db:reset

cp apps/web/.env.example apps/web/.env.local
cp apps/extension/.env.example apps/extension/.env.local

pnpm dev
```

To try the extension, open `chrome://extensions/`, enable developer mode, choose **Load unpacked**, and select `apps/extension/build/chrome-mv3-dev`.

## Common commands

```bash
pnpm dev         # start web and extension together
pnpm build       # production build
pnpm test        # unit tests
pnpm lint        # lint
pnpm typecheck   # TypeScript checks
pnpm db:reset    # reset local Supabase data
pnpm db:types    # regenerate database types
```

More detail is in `docs/` and `openspec/`.

## License

[MIT](LICENSE)

---

<a id="chinese"></a>
[English](#top) | **中文**

# ChatStash · 拾语

一个保存 AI 对话的 Chrome 扩展和 Web 管理端。它可以把 ChatGPT、DeepSeek 等页面里的回答保存到 Supabase，之后统一整理、搜索和导出。

这个仓库目前作为归档的学习项目保留，不是持续开发中的产品。

## 能做什么

- 在支持的 AI 回复旁加入保存按钮，并把对话转换成 Markdown。
- 通过平台适配层支持 ChatGPT 和 DeepSeek。
- Web 管理端提供文件夹、标签、全文搜索和 Markdown 导出。
- 使用 Supabase Auth、RPC 和行级安全；前端不需要服务端密钥。

[![架构总览](docs/screenshots/chatstash-architecture.png)](docs/chatstash-architecture.html)

```text
AI 对话页 ── content script ──> 扩展后台 ──> Supabase
                                           │
Next.js 管理端 ────────────────────────────┘
```

## 目录结构

```text
apps/
  extension/     Chrome 扩展（Plasmo、MV3、React、TypeScript）
  web/           Web 管理端（Next.js、Tailwind）
packages/
  adapters/      各平台 DOM 解析与 Markdown 转换
  shared/        共享数据契约、协议和类型
supabase/        数据库 migration、seed 和 RPC 函数
```

## 本地运行

需要 Node.js 20.19 或更高版本、pnpm、Supabase CLI 和 Docker。

```bash
pnpm install
pnpm db:reset

cp apps/web/.env.example apps/web/.env.local
cp apps/extension/.env.example apps/extension/.env.local

pnpm dev
```

调试扩展时，打开 `chrome://extensions/`，启用开发者模式，选择“加载已解压的扩展程序”，目录选 `apps/extension/build/chrome-mv3-dev`。

## 常用命令

```bash
pnpm dev         # 同时启动 Web 和扩展
pnpm build       # 生产构建
pnpm test        # 单元测试
pnpm lint        # 代码检查
pnpm typecheck   # TypeScript 类型检查
pnpm db:reset    # 重置本地 Supabase 数据
pnpm db:types    # 重新生成数据库类型
```

更多说明在 `docs/` 和 `openspec/`。

## 许可证

[MIT](LICENSE)
