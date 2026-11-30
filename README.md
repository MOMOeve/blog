# 星野文记

个人博客：Vue 3 前端 + Django DRF 后端（monorepo）。

```text
blog/
  frontend/   # Vue 3 + TypeScript + Less + Vite（含 PWA）
  backend/    # Django 5 + DRF + JWT
  docker/     # Dockerfile、Nginx、备份脚本
  docs/       # API 约定与部署说明
  .github/    # CI（前后端测试与构建）
```

## 功能

- 首页叙事布局 / 文章列表（搜索、标签云、年月归档、分页）/ 文章详情（Markdown、TOC、相关文章、上一篇/下一篇）
- 文章独立 URL：优先使用 `slug`，兼容数字 ID
- 摄影画廊（mediahub，Staff 可上传与编辑）
- 登录 / 注册（JWT）、角色（读者 / 作者 / Staff）、深浅主题
- Staff / 作者：写文章、编辑、草稿箱、封面/插图上传；关于页内容可在资料页维护
- 互动：阅读量、点赞、评论（登录提交 + 作者/Staff 审核）、本地收藏（`/favorites`）
- 分发：RSS（`/api/v1/feed/rss/`）、sitemap、PWA（manifest + service worker）
- 体验细节：开场幕帘动画、旅人光标跟随、移动端阅读布局优化
- 图片本地存储；无图或加载失败时用渐变色块占位（`MediaCover`）

## 图片与媒体

| 类型 | 路径 |
|------|------|
| 文章封面（种子） | `/media/covers/*.svg` |
| 摄影（种子） | `/media/photos/*.svg` |
| 站点 Hero / 头像 | `/media/site/hero.svg`、`avatar.svg` |
| 用户上传 | `/media/uploads/年/月/` |
| 前端静态资源 | `frontend/public/`（图标、manifest、旅人光标图在仓库 `img/`） |

- 文件落在 `backend/media/`；开发时 Vite 代理 `/media` → Django
- `seed_content` / `seed_photos` 会生成本地 SVG，并同步到 `frontend/public/media/`
- 上传：`POST /api/v1/uploads/`（作者/Staff，multipart 字段 `file`，≤5MB）
- 头像：`POST /api/v1/uploads/avatar/`（登录，≤2MB）

## 快速启动

### Docker 一键启动（推荐）

需已安装 [Docker Desktop](https://docs.docker.com/get-docker/)。在项目根目录执行：

```bash
docker compose up --build
```

浏览器打开 http://localhost:8080/

- 演示账号（staff）：`demo@example.com` / `demo1234`
- Admin：http://localhost:8080/admin/
- Swagger：http://localhost:8080/api/docs/

可选：复制根目录 `.env.example` 为 `.env` 后修改端口、密钥或数据库密码。停止用 `docker compose down`；连数据一起清掉用 `docker compose down -v`。

### 本地开发

需同时跑后端（8000）和前端（5173）。先完成下方「首次准备」，再分别启动：

```bash
# 终端 1
cd backend
.\.venv\Scripts\python manage.py runserver 8000

# 终端 2
cd frontend
npm run dev
```

打开 http://localhost:5173/ 。Vite 会把 `/api`、`/media` 代理到 Django。

### 首次准备

#### 1. 后端

```bash
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python manage.py migrate
python manage.py seed_content
python manage.py seed_photos
```

- Swagger：http://127.0.0.1:8000/api/docs/
- Admin：http://127.0.0.1:8000/admin/

演示账号（staff）：`demo@example.com` / `demo1234`

#### 2. 前端

```bash
cd frontend
npm install
copy .env.example .env
```

## 页面路径

| 路径 | 说明 |
|------|------|
| `/` | 首页 |
| `/articles` | 文章列表（支持 `?search=`） |
| `/articles/:idOrSlug` | 文章详情 |
| `/write` | 写文章（作者/Staff） |
| `/write/:id` | 编辑文章（作者/Staff） |
| `/drafts` | 草稿箱（作者/Staff） |
| `/photography` | 摄影 |
| `/about` | 关于 |
| `/contact` | 联系 |
| `/profile` | 个人资料（登录；Staff 可编辑关于页） |
| `/favorites` | 我的收藏（浏览器 localStorage） |
| `/reset-password?token=…` | 重置密码 |

写作：正文为 Markdown；「保存草稿」进草稿箱，「发布」进详情。草稿可继续编辑、一键发布或删除；编辑器支持本地自动草稿恢复。

## 环境变量

前端 `frontend/.env`：

- `VITE_API_BASE_URL=/api/v1`
- `VITE_USE_AUTH_MOCK=false`（仅 `true` 时用本地 mock 登录）

后端 `backend/.env`：

- 开发默认 `USE_MYSQL=False`（SQLite）
- 生产设 `USE_MYSQL=True` 并填写 `MYSQL_*`
- `FRONTEND_BASE_URL`：密码重置邮件中的站点地址（开发默认 `http://localhost:5173`）

Docker 根目录 `.env` 见 [.env.example](.env.example)，常用项含 `WEB_PORT`、`SECRET_KEY`、`ALLOWED_HOSTS`、`FRONTEND_BASE_URL`。

## 二次修改

- 接口只经 `frontend/src/api/*` 与 Django `apps/*/serializers|views|urls`
- 新业务按 app 拆分（`accounts` / `content` / `mediahub` / `inbox`）
- 改契约后同步 [docs/api.md](docs/api.md) 与 OpenAPI

生产部署见 [docs/deploy.md](docs/deploy.md)。一期可靠性优化记录见 [docs/一期优化验收记录.md](docs/一期优化验收记录.md)。

## 计划状态

已完成：图片上传、独立 URL（含 slug）、草稿箱与本地自动草稿、Markdown（高亮 / TOC / 安全渲染）、本地媒体与色块占位、顶栏搜索、联系 / 订阅入库、列表分页、摄影后台编辑、相关文章与上下篇、阅读量 / 点赞、注册与角色、资料页、评论审核、RSS / sitemap、标签云与归档、测试 + CI、Docker 生产栈、PWA、收藏页、开场动画与旅人光标、移动端阅读布局细化。

### 可选后续

- [ ] 收藏改为服务端同步（当前仅本机 localStorage）
- [ ] 草稿列表分页、独立评论管理后台
- [ ] 生产环境真实 SMTP（开发默认控制台输出）
- [ ] 对象存储媒体（当前为本地卷 / Nginx）
