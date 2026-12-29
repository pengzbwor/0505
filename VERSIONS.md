# VERSIONS — Pocket Pet 三方版本对照

更新时间：2026-12-28 20:11 CST（任务榜 #26）。时间均为 Asia/Shanghai。

## 结论先行

- GitHub **已连接**（账号 `pengzbwor`），`github status` 显示 `authenticated: true`。
- 仓库 `pengzbwor/0505`（公开）`main` 分支最新提交是 **`359d07b7`**（任务 #16 文档提交，2026-12-28 19:43 CST），
  不是旧文档写的 `65a61b76`；但游戏本体 `index.html` 自 `65a61b76` 后未动过，仍为 **v8 + 任务 #13** 版。
- 线上 Space 已到 **v11**（19:51，导出破图修复版），仓库的游戏本体落后三个版本（v9、v10、v11 未同步）。
- **本次已推送**：正式名已定为**啾噗**（2026-12-29 宗主拍板），v11 待提交包在宗主 workspace `~/workspace/pocket-pet-v11-ready/`，随改名一起推上 `main`。

## 1. GitHub 仓库（已核实，2026-12-28 20:09 CST）

| 项目 | 值 |
| --- | --- |
| 仓库 | `pengzbwor/0505`（公开）— https://github.com/pengzbwor/0505 |
| 账号 | `pengzbwor`（id 311632522），`github status` 显示 `authenticated: true` |
| 默认分支 | `main`，HEAD `359d07b7dfd38dc634a836bc8e96a6a6634d1c35` |
| 提交 | `4ea99606` Initial commit → `65a61b76`“Pocket Pet 初始提交：双宠养成小游戏（团团+糯糯），自包含单文件版” → `359d07b7`“任务#16 版本整理：更新 README/CHANGELOG，新增 VERSIONS.md 三方版本对照”（游戏本体未动） |
| 文件 | `README.md`、`CHANGELOG.md`、`VERSIONS.md` + 自包含 `index.html`（1,260,750 B，v8 + 任务 #13 版） |

## 2. 本次待提交的 v11（`~/workspace/pocket-pet-v11-ready/`）

| 项目 | 值 |
| --- | --- |
| 来源 | Space `pocket-pet` v14（原快照 v11，2026-12-28 19:51 CST；2026-12-29 改名啾噗后重新导出） |
| `index.html` | 3,597,488 B，SHA-256 `df64563383a19489a71a53e51446fab177f6fab225a788a892949344fc0d7539`（改名后新导出） |
| 自包含验证 | `assets/` 引用 0 处；外部 `http(s)://` 链接 0 个；`data:image/*;base64` 内嵌图 68 个 |
| 测试 | `~/workspace/pocket-pet-tests/test.mjs` 25/25 通过（报告原文见本包 `test-report-v11.json`）：23 张图 0 破图、控制台 0 报错、0 失败请求 |
| 待提交文件 | `index.html` + `README.md` + `CHANGELOG.md` + `VERSIONS.md`（本文件）；`COMMIT-MESSAGE.txt` / `PUSH-WHEN-READY.md` / `MANIFEST.md` 只放本地备查，不推 |

## 3. Space 快照（`~/workspace/space-versions/pocket-pet/`）

| 版本 | 时间（CST） | 源文件 / 大小 | 说明 |
| --- | --- | --- | --- |
| v1–v8 | 14:53–16:22 | 2→39 个 / 51 KB→979 KB | 见 `CHANGELOG.md` |
| v9 | 17:01 | 39 个 / 994,996 B | 中间快照（origin: unsubmitted），部署清单哈希与 v8 相同，具体改动未记录 |
| v10 | 17:07 | 66 个 / 2,202,791 B | 8 张豆包新图全面换新糯糯（`nuo2-*` 64 张），两套主舞台背景按时段切换 |
| v11 | 19:51 | 2 个 / 2,871,757 B | **当前线上版**：导出修复，64 张图全内嵌 data URI，0 破图；其余不动 |

线上 Space：`~/workspace/ts-spaces/pocket-pet/`，`live` 指向 v11。

## 4. 还差什么（推之前）

1. **游戏正式名**：已定为**啾噗**（2026-12-29 宗主拍板），README / 游戏内占位名已同步改成啾噗，本次随 v11 一起推。
2. **「糯糯」商标 / IP 检索**：未完成。
3. 仓库现在是**公开**的 `0505`，推 v11 会公开 v11 本体；定名时一并确认是否接受。
4. 8 张零引用旧分层件（`assets/nuo-bow、nuo-cat-hat、nuo-cloud-hood、nuo-onesie、nuo-scarf、nuo-bell、nuo-cushion、nuo-star-pendant.webp`）删不删，与本次提交无关，仍待定。

## 连接入口

- 仓库：https://github.com/pengzbwor/0505
- GitHub 连接管理：https://agent.meta.ai/connectors/connect/github
