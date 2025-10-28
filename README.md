# AI 图像处理平台

简要说明：为个人网站提供的六个 AI 图像处理功能的前后端解决方案，包括后端（Express + TypeScript + tRPC + Drizzle/SQLite）和前端静态页面。

## 功能简介
- AI 万物摳图（Matting） — 智能分离主体与背景
- AI 产品精修（Retouch） — 自动优化光影与细节
- AI 背景合成（Background） — 智能生成或替换背景
- AI 设计师（Designer） — 一句描述生成图片
- AI 通用变清晰（Upscale） — 锐化与无损放大
- AI 图片翻译（Translate） — 识别并翻译图片内文字

## 已完成 / 当前进度
- 已完成：项目规划、仓库分析、后端初始化、数据库设计与迁移（阶段 1-4）
- 待办：Manus OAuth、AI 服务对接、前端功能开发、部署与测试
- 当前版本：0.4.0（最后更新时间：2025-10-25）

## 技术栈
- 后端：Express 5 + TypeScript、tRPC、Drizzle ORM + SQLite、Zod
- 前端：静态页面（index.html）
- 构建与包管理：pnpm

## 项目结构（示例）
backend/
├── src/
│   ├── routes/
│   ├── db/
│   ├── types/
│   └── index.sqlite.ts
├── data/
├── .env
└── package.json

## 快速开始（后端）
1. 安装依赖
```bash
cd backend
pnpm install
```
2. 初始化数据库
```bash
pnpm db:push --config=drizzle.config.sqlite.ts
pnpm db:seed
```
3. 启动开发服务器
```bash
pnpm dev
# 服务地址: http://localhost:3000
```

## API 概览（tRPC）
- auth.getProfile()
- auth.logout()
- ai.matting({ imageUrl })
- ai.retouch({ imageUrl, options })
- ai.background({ imageUrl, prompt })
- ai.designer({ prompt, style })
- ai.upscale({ imageUrl, scale })
- ai.translate({ imageUrl, targetLang })
- task.getById({ id })
- quota.getRemaining({ quotaType })

## 环境变量 (示例 .env)
PORT=3000
NODE_ENV=development
MANUS_CLIENT_ID=
MANUS_CLIENT_SECRET=
MANUS_REDIRECT_URI=http://localhost:3000/auth/callback
OPENAI_API_KEY=
SESSION_SECRET=dev_secret_key_change_in_production
ALLOWED_ORIGINS=http://localhost:3000,https://mrwang520a.github.io

## npm 脚本（常用）
- pnpm dev
- pnpm build
- pnpm start
- pnpm db:push
- pnpm db:seed

## 贡献
欢迎提交 issue 和 PR。请在 PR 中包含变更说明和相关测试（如适用）。

---

**生成说明**: 该 README 由 `PROJECT_SUMMARY.md` 自动生成并进行了简化。
