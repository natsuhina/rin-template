# OpenRin 博客零代码启动模板

[English](./README.md) | 简体中文

仅需 5 个核心配置文件的 [OpenRin](https://github.com/openRin/Rin) 博客启动模板：基于单个 [`@openrin/preset-blog`](https://www.npmjs.com/package/@openrin/preset-blog) 依赖，自动部署至 Cloudflare Workers + D1 + Queues，并支持按发布频道自动升级。

## 仓库结构

- `package.json` — 仅声明 `@openrin/preset-blog` 单一依赖及 `dev` / `build` / `sync` / `deploy` / `typecheck` 脚本。
- `rin.config.ts` — 通过 `defineBlogAppConfig()` 启用官方博客预设。
- `wrangler.jsonc` — Cloudflare Workers、D1（`DB`）与 Queue（`TASK_QUEUE`）基础配置。
- `.github/workflows/deploy.yml` — 轻量 GitHub Actions 调用工作流，直接引用 `openRin/rin-template/.github/workflows/deploy-reusable.yml@v1`（自动同步官方部署流程升级，无需手动同步模板）。
- `.gitignore` — 忽略本地依赖、构建产物、锁文件与本地环境变量。

## 快速开始

1. 点击右上角 **Use this template → Create a new repository** 创建属于你的博客仓库。
2. 在 Cloudflare Dashboard 创建 API Token，并勾选以下权限：
   - **Account → Workers Scripts → Edit**
   - **Account → D1 → Edit**
   - **Account → Queues → Edit**
   - **Account → Account Settings → Read**
3. 在新建的 GitHub 仓库中进入 **Settings → Secrets and variables → Actions → Secrets**，添加：
   - `CLOUDFLARE_API_TOKEN`
   - `CLOUDFLARE_ACCOUNT_ID`
4. 打开仓库的 **Actions** 页面，运行 **Deploy OpenRin Blog**（或向 `main` 分支推送提交）。
5. 部署完成后，访问 `https://<your-worker>.workers.dev/admin/setup` 完成站点初始化。

> **提示：** 如需绑定自定义域名并启用静态页面加速，请为 API Token 追加 Account 级 `Workers R2 Storage: Edit` 及 Zone 级 `Zone: Read`、`Workers Routes: Edit`、`Transform Rules: Edit`、`Cache Rules: Edit` 权限，在 **Actions → Variables** 中添加 `SITE_DOMAIN=blog.example.com` 后重新运行部署工作流即可。

## 发布频道与自动升级（`RIN_VERSION`）

`.github/workflows/deploy.yml` 是一个轻量调用器，直接引用可复用工作流 [`openRin/rin-template/.github/workflows/deploy-reusable.yml@v1`](https://github.com/openRin/rin-template/blob/v1/.github/workflows/deploy-reusable.yml)，因此基于模板创建的博客仓库会自动获得后续官方部署工作流升级，无需手动同步模板仓库。

部署时工作流会读取仓库变量 `RIN_VERSION`（**Actions → Variables**）或手动触发时的 `version` 参数，自动安装对应频道或版本的 `@openrin/preset-blog`（`dev` 频道会从 `openRin/Rin` `main` 源码直接构建），无需同步上游仓库。配置 GitHub 部署连接后，也可以直接在 **管理后台 → 插件与更新** 中一键切换频道并触发升级。

| `RIN_VERSION` 取值 | 来源 / npm Tag | 适用场景 |
| :--- | :--- | :--- |
| `release`（默认） | npm `latest` | 生产博客站点（跟随正式稳定版） |
| `rc` | npm `rc` | 正式版发布前的候选版本（Release Candidate） |
| `alpha` | npm `alpha` | 早期功能预览版 |
| `nightly` | npm `nightly` | 每日自动构建快照（UTC 01:30） |
| `dev` | 源码构建（`openRin/Rin` `main` 分支） | 仅用于前沿测试（不发布到 npm；存在不稳定风险，切换前请务必备份 D1 数据，不建议用于生产环境） |
| `1.0.0` / `1.0.1` | 精确 npm 版本号 | 需要完全冻结依赖版本时使用 |

> **警告：** `dev` 频道不发布到 npm。当 `RIN_VERSION=dev` 时，CI 会直接拉取 `openRin/Rin` `main` 分支源码，在流水线中构建 `@openrin/preset-blog` 及全部内置博客包并完成安装。`main` 分支可能包含破坏性改动或不稳定变更，切换前请务必备份 D1 数据库，且不建议在生产站点使用。

如需每周自动跟随频道升级，可取消 `.github/workflows/deploy.yml` 中 `schedule` 定时触发器的注释。

## 从 Rin v0.3.x 升级

如果你正在迁移现有的 Rin v0.3.x 站点，请参阅 [Rin v0.3.x → v1 迁移指南](https://docs.openrin.org/guide/migration-v0)。

## 扩展插件（`RIN_PLUGINS`）

在 **Actions → Variables** 中配置 `RIN_PLUGINS`（多个插件用逗号或换行分隔），即可在构建时自动打包外部或官方独立插件，例如：

```text
openRin/plugin-db-migrator#main
```

保存后重新运行部署工作流即可生效（也可在 **管理后台 → 插件与更新** 中可视化管理）。

## 可选仓库变量（`Actions → Variables`）

| 变量名 | 说明 |
| :--- | :--- |
| `RIN_VERSION` | 发布频道（`release`、`rc`、`alpha`、`nightly`、`dev`）或精确版本号（如 `1.0.0`） |
| `RIN_PLUGINS` | 构建时额外打包的 GitHub / npm 插件列表 |
| `SITE_DOMAIN` | 自定义域名，设置后自动配置静态页面加速（如 `blog.example.com`） |
| `WORKER_NAME` | 覆盖 Worker 名称（默认取 `wrangler.jsonc` 中的 `rin-blog`） |
| `DB_NAME` | 覆盖 D1 数据库名称（默认取 `wrangler.jsonc` 中的 `rin-blog`） |
| `D1_LOCATION` | 新建 D1 数据库的地区提示（`apac`、`wnam`、`enam`、`weur`、`eeur`、`oc`，默认 `apac`） |
| `QUEUE_NAME` | 覆盖 Cloudflare Queue 队列名（默认 `rin-blog-tasks`） |

## 本地开发

```bash
bun install
bun run dev      # 启动本地 Worker 与管理后台开发服务器
bun run build    # 执行生产构建，输出至 .rin/dist/
bun run deploy   # 自动初始化 D1/Queue、执行迁移并部署到 Cloudflare
```

完整使用文档请参阅 [openRin/Rin](https://github.com/openRin/Rin)。
