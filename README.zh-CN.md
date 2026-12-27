# TG Media Saver

![TG Media Saver：保存 Telegram 网页版里的图片、视频、GIF 和语音](docs/assets/hero-banner.png)

[![CI](https://github.com/TgMediaSaver/TgMediaSaver/actions/workflows/ci.yml/badge.svg)](https://github.com/TgMediaSaver/TgMediaSaver/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.2-229ed9.svg)](CHANGELOG.md)
[![Chrome](https://img.shields.io/badge/Chrome-MV3-229ed9.svg)](https://developer.chrome.com/docs/extensions/mv3)

**[English](./README.md) | 简体中文 | [Русский](./README.ru.md)**

> 🔧 **魔改自** [eiler2005/tg-media-saver](https://github.com/eiler2005/tg-media-saver)，原作者 Denis Ermilov（MIT 许可）。

**给 Telegram 网页版补上一个下载按钮。**

在 [Telegram 网页版](https://web.telegram.org) 里点一下 ⬇，就能把**图片、视频、GIF 和语音**保存到电脑。
提供 Chrome 扩展和篡改猴脚本两种安装方式，任选其一。本项目与 Telegram 官方无关。

> ⚠️ **请合理使用。** 本工具只能保存你的账号本来就能看到的内容。请只保存你有权使用的内容，
> 并遵守 Telegram 服务条款和版权规定。

---

## 功能

| 你想做什么 | 怎么操作 |
|---|---|
| 保存聊天里的图片、GIF 或视频 | 点媒体右上角的 ⬇ |
| 保存正在看的图片或视频 | 点页面左下角的 ⬇ |
| 保存语音 | 先播放，再点 ⬇ |

- **私密群组和私密频道也能用**：只要你的账号已经加入，并且能在网页版里看到，里面的图片和视频就可以保存。
- 左下角的按钮会跟着屏幕上的内容切换，图片也支持。
- 能读取到文件信息时，自动使用原文件名并显示大小。
- 浏览器支持时，大文件边下载边写入硬盘，减少内存占用。
- 不收集数据，没有统计代码，也不需要注册账号。
- 只读取和保存媒体，不会替你发消息、投票或登录。

![Telegram 网页版视频上的 ⬇ 保存按钮](docs/assets/demo-button.png)

---

## 适合谁用

| 人群 | 常见用途 |
|---|---|
| 普通用户 | 偶尔保存一张图片、一段视频或一条语音 |
| 学习者 | 保存获准下载的课程视频和学习资料，方便离线看 |
| 自媒体、运营、跨境电商 | 保存自有或已获授权的素材，留着剪辑和排版 |
| 频道主、团队 | 给自己发布的图片和视频留一份本地备份 |
| 记者、研究人员 | 保存公开频道里的图片和视频，用于查证和研究 |

目前需要**逐个点击保存**，还不支持批量下载、自动分类或导出消息文字。需要完整备份聊天记录的话，
可以先看看 Telegram 桌面版自带的导出功能。

---

## 安装

> 两种方式**只装一种**，否则会出现重复的按钮。

### 方式一：Chrome 扩展

需要 Chrome 111 或更高版本。

1. 下载 [`tg-media-saver-extension.zip`](https://github.com/TgMediaSaver/TgMediaSaver/raw/main/dist/tg-media-saver-extension.zip) 并解压。
2. 打开 `chrome://extensions`，开启右上角的**开发者模式**。
3. 点**加载已解压的扩展程序**，选择解压后的文件夹（里面有 `manifest.json`）。
4. 回到 Telegram 页面强制刷新：Mac 按 `Cmd+Shift+R`，Windows 按 `Ctrl+Shift+R`。

这种方式不会自动更新。更新时下载新版并替换原文件夹，再到 `chrome://extensions` 点刷新。

### 方式二：篡改猴脚本

1. 安装 [Tampermonkey（篡改猴）](https://www.tampermonkey.net/) 或 [Violentmonkey（暴力猴）](https://violentmonkey.github.io/)。
2. Chrome 用户使用篡改猴时，还要在 `chrome://extensions` 的篡改猴详情页里开启**允许用户脚本**。
3. 打开[脚本安装链接](https://raw.githubusercontent.com/TgMediaSaver/TgMediaSaver/main/tg-media-saver.user.js)，点**安装**。
4. 回到 Telegram 页面强制刷新。

---

## 支持的网页版

| 版本 | 网址 | 情况 |
|---|---|---|
| K 版 | `web.telegram.org/k/` | 主要适配的版本 |
| A 版（旧称 Z 版） | `web.telegram.org/a/` | 脚本会加载，但部分功能可能不正常 |

遇到问题时，建议先换到 K 版试试。

---

## 常见问题

**私密群组里的图片和视频能下载吗？**
可以，前提是你的账号已经加入这个群组。没有加入的群组，或者你看不到的内容，都无法下载。
私密群组的内容通常不希望外传，保存或转发前请先征得发布者同意。

**没有出现按钮？**
先强制刷新页面。使用篡改猴的话，确认脚本已启用，并且开启了"允许用户脚本"。

**按钮是灰色的，或者点了没反应？**
先打开图片，或者播放一下视频、语音，等页面加载出内容再点。

**视频本身就播放不了？**
这通常是 Telegram 页面或网络的问题，工具也无法下载。检查网络，关掉其他 Telegram 标签页，再强制刷新。

**保存的图片不够清晰？**
聊天里显示的可能是预览图。点开大图，等它加载完，再用左下角的 ⬇ 保存。

更多排查方法见[故障排查文档](docs/TROUBLESHOOTING.md)（英文）。

---

## 参与开发

核心代码都在 [`src/content.js`](src/content.js)。修改后运行：

```bash
./scripts/build.sh   # 生成扩展和篡改猴脚本
npm test             # 运行测试
```

请不要直接修改 `extension/content.js` 和 `tg-media-saver.user.js`，它们由构建脚本生成。
实现原理见[架构文档](docs/ARCHITECTURE.md)（英文）。

发现问题或有建议，欢迎提交 [Issue](https://github.com/TgMediaSaver/TgMediaSaver/issues)。

---

## 打赏

如果这个工具帮到了你，欢迎用 **GRAM 或 USDT** 打赏，**仅限 TON 网络**：

```
UQCieunBYJh8Lq7wzdGyFTvDb8VHEkJLNEJs-bZ1WEy98WZ8
```

请务必选择 TON 网络，用其他网络转账可能无法找回。打赏完全自愿，不会解锁额外功能。

---

## 许可证

[MIT](LICENSE) © 2026 Denis Ermilov
