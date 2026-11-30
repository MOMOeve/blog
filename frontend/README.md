# 星野文记 · 前端

Vue 3 + TypeScript + Less + Vite。无 Vue Router 依赖：路由在 `src/router/index.ts` 用 History API 手写。

## 开发

```bash
npm install
copy .env.example .env
npm run dev
```

默认 http://localhost:5173/ 。`vite.config.ts` 将 `/api`、`/media` 代理到 `http://127.0.0.1:8000`。

| 命令 | 说明 |
|------|------|
| `npm run dev` | 开发服务器 |
| `npm run build` | `vue-tsc` 类型检查 + 生产构建 |
| `npm run preview` | 预览 `dist/` |
| `npm test` | Markdown 等 Node 回归（`tests/*.test.cjs`） |

环境变量见 `.env.example`：`VITE_API_BASE_URL`、`VITE_USE_AUTH_MOCK`。

## 目录要点

| 路径 | 说明 |
|------|------|
| `src/views/` | 页面（首页、文章、摄影、关于、联系、资料、收藏等） |
| `src/components/` | 导航、页脚、封面占位、旅人光标、登录弹窗等 |
| `src/api/` | 对后端 `/api/v1` 的封装 |
| `src/utils/markdown.ts` | markdown-it + highlight.js 渲染与 TOC |
| `public/` | favicon、PWA manifest / `sw.js`、种子媒体副本 |

生产构建会在 `main.ts` 注册 `/sw.js`。文章链接优先 `slug`，回退数字 ID。

## 与后端协作

- 契约以仓库根目录 [docs/api.md](../docs/api.md) 与 Swagger `/api/docs/` 为准
- 改接口时同步更新 `src/api/*`、`src/types` 与文档
- 完整启动与 Docker 部署见根目录 [README.md](../README.md)、[docs/deploy.md](../docs/deploy.md)
