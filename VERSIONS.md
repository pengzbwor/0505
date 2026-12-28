# VERSIONS — Pocket Pet 三方版本对照

更新时间：2026-12-28 19:42 CST（任务榜 #16）。时间均为 Asia/Shanghai。

## 结论先行

- GitHub **已连接**（账号 `pengzbwor`），不是未连接。
  任务单上“GitHub 账号还没连上”是旧状态，2026-12-28 当天已连好并已推送过一次。
- 仓库 `pengzbwor/0505`（公开）`main` 分支在 `65a61b76`，只有 2 个提交、
  2 个文件：`README.md` + 自包含 `index.html`（v8 + 任务 #13 版）。
- 线上 Space 已到 **v10**（17:07，8 张豆包新图换新），仓库的游戏本体落后两个版本。
- 本次只推文档更新，不动游戏本体；v10 同步是下一步，见“还差什么”。

## 1. GitHub 仓库（已核实）

| 项目 | 值 |
| --- | --- |
| 仓库 | `pengzbwor/0505`（公开）— https://github.com/pengzbwor/0505 |
| 账号 | `pengzbwor`（id 311632522），`github status` 显示 `authenticated: true` |
| 默认分支 | `main`，HEAD `65a61b76affa6a9db2d4152084a9cbacca4b92e8` |
| 提交 | `4ea99606` Initial commit（17:02）→ `65a61b76`“Pocket Pet 初始提交：双宠养成小游戏（团团+糯糯），自包含单文件版”（17:02） |
| 文件 | `README.md`（747 B，blob `ce508852…`）、`index.html`（1,260,750 B，blob `eb43b32d…`，自包含单文件，图片内嵌 data URI） |
| 同步基线核实 | 两个 blob SHA 与宗主 workspace `~/workspace/github-push/pocket-pet/` 的同名文件逐字节一致，确认该目录就是本次推送的源快照 |

## 2. 本地模块化源码（`~/workspace/pocket-pet-repo/`）

| 项目 | 值 |
| --- | --- |
| 结构 | `index.html`（196,694 B，引用 `assets/` 的模块化版）+ `assets/` 37 张 WebP + `icon.webp` + `scripts/`（任务 #13 验证脚本）+ `README.md` / `CHANGELOG.md` / `PUSH-CHECKLIST.md` / `AGENTS.md` / `space.json` / `.gitignore` |
| 版本 | 与 GitHub 的自包含版同级：v8 + 任务 #13（有“我的搭配”等任务 #13 标记，无 `nuo2-` 新素材） |
| 注意 | 该目录下 `README.md` / `PUSH-CHECKLIST.md` 仍写着“GitHub 未连接、尚未推送”，已过时（本次已在 GitHub 上更新文档；本地这两份文件待下次同步时一并刷新）。不要直接把该目录的 `index.html` 推上 GitHub 覆盖自包含版，会缺图 |

## 3. Space 快照（`~/workspace/space-versions/pocket-pet/`）

| 版本 | 时间（CST） | 源文件 / 大小 | 说明 |
| --- | --- | --- | --- |
| v1–v8 | 14:53–16:22 | 2→39 个 / 51 KB→979 KB | 见 `CHANGELOG.md` |
| v9 | 17:01 | 39 个 / 994,996 B | 中间快照（origin: unsubmitted），部署清单哈希与 v8 相同，具体改动未记录 |
| v10 | 17:07 | 66 个 / 2,202,791 B | 当前线上版：8 张豆包新图全面换新糯糯（`nuo2-*` 64 张），两套主舞台背景按时段切换 |

线上 Space：`~/workspace/ts-spaces/pocket-pet/`，`index.html` 203,430 B，
含 `nuo2-` 新素材标记 12 处，与 v10 一致，为当前最新源码。

## 4. 还差什么（下一步）

1. **同步 v10 游戏本体**：需由 web-artifact 构建出 v10 的自包含单文件快照
   （图片内嵌 data URI，约 2–3 MB），再经 GitHub 连接器推到 `pengzbwor/0505` 的 `main`。
   连接器推送通道只接受 UTF-8 文本文件，二进制图片无法直推，所以只能走自包含快照路线。
2. **刷新本地 `pocket-pet-repo/` 的过时文档**：`README.md`、`PUSH-CHECKLIST.md`
   中“未连接 / 未推送”的说法，及 `CHANGELOG.md` 补 v9、v10 两行（内容已在本仓库的
   `CHANGELOG.md` 中补好，同步时照抄）。
3. **等宗主拍板**（不代定）：仓库现在是**公开**的 `0505`，而非 `PUSH-CHECKLIST.md`
   里建议的私有 `pocket-pet`；游戏正式名、“糯糯”商标 / IP 检索未完成；
   8 张零引用旧分层件（`assets/nuo-bow、nuo-cat-hat、nuo-cloud-hood、nuo-onesie、nuo-scarf、nuo-bell、nuo-cushion、nuo-star-pendant.webp`）删不删。

## 连接入口

- 仓库：https://github.com/pengzbwor/0505
- GitHub 连接管理：https://agent.meta.ai/connectors/connect/github
