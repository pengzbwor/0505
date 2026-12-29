# v11 待提交包（备好，未推）

整理时间：2026-12-28 20:11 CST（任务榜 #26）
状态：**已推送**。游戏正式名已定为**啾噗**（2026-12-29 宗主拍板），v11 随改名一起推上仓库 `pengzbwor/0505`。

## 仓库 / 分支（已核实，2026-12-28 20:09 CST）

| 项目 | 值 |
| --- | --- |
| GitHub 连接 | 已连接，`github status` 显示 `authenticated: true` |
| 账号 | `pengzbwor`（id 311632522） |
| 仓库 | `pengzbwor/0505`（公开）— https://github.com/pengzbwor/0505 |
| 分支 | `main`（默认分支） |
| 远程 HEAD | `359d07b7dfd38dc634a836bc8e96a6a6634d1c35`「任务#16 版本整理：更新 README/CHANGELOG，新增 VERSIONS.md」（2026-12-28 19:43 CST） |
| 再之前 | `65a61b76` 初始提交（v8 + 任务 #13 自包含版，2026-12-28 17:02 CST）→ `4ea99606` Initial commit |
| 本次推送 | **已执行**：v11 + 改名啾噗已推上 `main`，远程 HEAD 不再是 `359d07b`（见 GitHub 提交记录） |

注意：旧文档称远程停在 `65a61b76` 已过时——2026-12-28 19:43 任务 #16 已推过一次文档提交，远程 HEAD 现为 `359d07b`；游戏本体 `index.html` 自 `65a61b76` 后未动过，仍是 v8 + 任务 #13 版。

## 本包内容（`~/workspace/pocket-pet-v11-ready/`）

| 文件 | 说明 |
| --- | --- |
| `index.html` | v11 游戏本体，自包含单文件版，**本次待提交的唯一本体文件** |
| `README.md` | 本文件同目录的待提交版 README（v11） |
| `CHANGELOG.md` | 待提交版 CHANGELOG（补 v11 一行） |
| `VERSIONS.md` | 待提交版三方版本对照（仓库 / 本地 / Space 快照） |
| `COMMIT-MESSAGE.txt` | 推送时直接用的提交信息（标题 + 正文） |
| `PUSH-WHEN-READY.md` | 名字定后推送的操作清单（一步一步，含核对方法） |
| `MANIFEST.md` | 本包文件清单、哈希与验证结果 |
| `v11-preview.png` | v11 预览截图（Space 快照 v11 的 preview，供验看） |
| `test-report-v11.json` | 自动化测试报告原文（25 项，见下） |
| `AGENTS.md` | Space 构建说明（随快照原样带入，不改） |

## v11 改了什么（相对 v10，相对仓库 v8 则是 v9+v10+v11）

v11 是一次**导出修复**，玩法、美术、文案一律不动：

- 根因：v10 导出的单文件版仍引用 `assets/` 下的图片，导出时未内嵌；打开导出版 23 张图里 15 张破图、20 个请求 404、控制台 10 条 `Failed to load resource`。
- 修复：全部立绘、表情、动作、装扮图片以内嵌 data URI 放进单文件 HTML，导出后不再引用任何外部 `assets/` 路径。
- 其余保留：团团 + 糯糯双宠、各自独立存档、记忆、聊天、剧情、正式名啾噗、非商用原型、AI 生成标识、8+、无付费 / 无广告 / 无抽奖。

v10 本身（已包含在本包的 `index.html` 里，相对仓库 v8）：按 8 张豆包版糯糯新图全面换新——本体、云朵帽、三视图、表情表 5 个、动作表 6 个、两张主视觉、分层板；新素材 `nuo2-*` 共 64 张；喂食 / 洗澡 / 睡觉 / 摸摸 / 升级换对应动作图；主舞台换成暖米色房间与云朵小窝两套背景按时段切换；三配色（奶油白 / 雾蓝白 / 蜜桃白）保留；5 表情 / 6 动作 / 6 皮肤数量不变。

## 验证结果（本次实测，非复述旧结论）

- `index.html`：3,597,488 字节，SHA-256 `df64563383a19489a71a53e51446fab177f6fab225a788a892949344fc0d7539`（Space `pocket-pet` v14 改名后重新导出，68 张图全内嵌）。
- 引用检查：`assets/` 引用 0 处；外部 `http(s)://` 链接 0 个；`data:image/*;base64` 内嵌图 68 个；含 `nuo2-` 新素材标记 57 处；游戏正式名「啾噗」，占位名 0 处。
- 自动化测试：`~/workspace/pocket-pet-tests/test.mjs`（Playwright + 系统 Chromium）跑导出的单文件版，**25/25 通过**，报告见 `test-report-v11.json`：27 张图 0 破图、控制台 0 报错、0 失败请求、喂食饱腹 78→100、刷新后存档仍在。
- 来源快照：Space `pocket-pet` v11，build `c9de553a-2e8b-4e01-9545-d7d567afb8ef`，2026-12-28 19:51 CST；`~/workspace/space-versions/pocket-pet/live` 当前即 v11。

## 还差什么（推之前必须由宗主拍板）

1. **游戏正式名**：已定为**啾噗**（2026-12-29 宗主拍板），README / 游戏内占位名已同步改成啾噗，本次随 v11 一起推。
2. **「糯糯」商标 / IP 检索**：未完成。
3. 仓库现在是**公开**的 `0505`（非当初建议的私有 `pocket-pet`），推 v11 会公开 v11 本体——宗主定名时一并确认是否接受。
4. 8 张零引用旧分层件删不删（`assets/nuo-bow、nuo-cat-hat、nuo-cloud-hood、nuo-onesie、nuo-scarf、nuo-bell、nuo-cushion、nuo-star-pendant.webp`），与本次提交无关，仍待定。

第 1 点（正式名）与第 3 点（公开仓库）已决，本次随改名一起推；第 2、4 点仍待定，与本次提交无关。
