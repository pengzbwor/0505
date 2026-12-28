# 未命名小游戏（暂定）— Pocket Pet

非商用原型。双宠养成小游戏：团团与糯糯（候选名，待商标 / IP 检索）。

- 双宠切换，各自独立存档；现实时间五时段生活系统
- 本地模拟聊天、剧情对话（《雨天的纸船》等）、共同回忆
- 记忆系统（基础 / 喜好 / 事件 / 情感，上限 120 条）
- 8+，无付费、无广告、无抽奖；进度保存在本机浏览器
- 立绘：豆包 AI 生成（“我的”页内保留 AI 生成标识）

## 运行

直接用浏览器打开 `index.html` 即可，无需构建、无外部请求。

## 仓库状态（2026-12-28 19:42 CST 更新）

- GitHub 已连接：账号 `pengzbwor`（https://github.com/pengzbwor）
- 仓库：`pengzbwor/0505`（公开），默认分支 `main`
- 本仓库的 `index.html` 是**自包含单文件版**（图片内嵌为 data URI，1,260,750 B），
  对应 Space 快照 v8 + 任务 #13（2026-12-28 17:02 CST 提交 `65a61b76`）
- 线上 Space 已到 **v10**（2026-12-28 17:07，8 张豆包新图全面换新糯糯），
  本仓库的游戏本体落后两个版本（v9、v10 未同步），见 `VERSIONS.md`
- 下一步同步 v10 需要先由 web-artifact 构建出新的自包含快照再推送，
  不要直接把模块化源码的 `index.html`（引用 `assets/` 的 192 KB 版）推上来覆盖，
  否则游戏会缺图

## 目录

- `index.html` — 游戏本体（单文件应用，v8 + 任务 #13 版）
- `README.md` — 本文件
- `CHANGELOG.md` — v1–v10 版本沿革
- `VERSIONS.md` — 仓库 / 本地源码 / Space 快照三方版本对照表

## 模块化源码（未进本仓库）

完整模块化源码在宗主 workspace：`~/workspace/pocket-pet-repo/`
（`index.html` 约 192 KB + `assets/` 37 张 WebP + `scripts/` 验证脚本）。
未推进本仓库的原因：GitHub 连接器推送通道只接受 UTF-8 文本文件，
二进制图片无法经此通道推送；本仓库只收自包含单文件版。
线上 Space 发布源：`~/workspace/ts-spaces/pocket-pet/`（slug `pocket-pet`）。

## 连接入口

- 仓库：https://github.com/pengzbwor/0505
- GitHub 连接管理：https://agent.meta.ai/connectors/connect/github
