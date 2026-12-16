# 俊翔不会玩 · junxiang255

我学的是汽车维修，业余时间写代码。最常折腾的是音乐播放器：让听歌时能看到同步的 MV，让逐字歌词出现在手机状态栏，也让在线音乐能通过外接 DAC 播放。

## 音乐工具

### [bili-mv-window](https://github.com/junxiang255/bili-mv-window) · 给正在播放的歌配上 MV

在 Folia 里切歌时，模组会自动到 B 站匹配 MV。**画面来自 B 站，声音仍由播放器输出。** 你可以把 MV 放进可拖动的小窗，也可以用它做播放页背景。遇到音画不同步的版本，调一次偏移量，下次播放同一视频时会自动沿用。

### [Lyricon-MGAide-Provider](https://github.com/junxiang255/Lyricon-MGAide-Provider) · 在 Android 状态栏看逐字歌词

这个 LSPosed 模块把毛怪助手的歌曲信息、播放进度和逐字时间轴传给词慕（Lyricon）。切到其他应用后，仍能在状态栏看歌词逐字高亮，也支持显示翻译行。

### [folia-online-dac](https://github.com/junxiang255/folia-online-dac) · 用外接 DAC 听在线音乐

为 Windows 上的 Folia 增加一条音频输出路径：将在线歌曲交给 mpv 播放，通过 WASAPI 独占模式输出到外接 DAC。

## 网站与自动化

- **[小秋の垃圾桶](https://github.com/junxiang255/qiu_web)** — 用 Flask 和 MySQL 搭建的群站。成员可以查看每周榜单、搜索推荐作品，管理员可以上传封面、置顶作品。
- **[AstrBot × ComfyUI](https://github.com/junxiang255/astrbot_plugin_comfyui)** — 在聊天中发送提示词，调用本地 ComfyUI 运行 SDXL 文生图工作流。使用前需要按本机配置修改模型变量。
- **[毛怪俱乐部签到](https://github.com/junxiang255/MGClub-signin-Script)** — 用 Selenium 驱动 Edge 登录、签到并查询签到状态，仍在完善。
- **[AstrBot × 网易云音乐](https://github.com/junxiang255/astrbot_plugin_cloudmusic)** — 计划在 AstrBot 中接入网易云音乐，目前处于开发初期。

## Ren’Py 与 9-nine-

- **[9-nine- 主题模板](https://github.com/junxiang255/renpy-9nine-Template)** — 为 Ren’Py 视觉小说项目提供一套可直接开始编写剧情的主题模板。
- **[视频下载工具](https://github.com/junxiang255/renpy-bilibili-Download-videos)** — 试着用视觉小说引擎 Ren’Py 做桌面工具，为 B 站和快手视频下载提供图形界面。
- **[希亚开机动画](https://github.com/junxiang255/9nine-Magisk-Boot-Animation-Module)** — 用 Magisk 模块替换 Android 开机动画，目前提供希亚版本。

---

[查看全部仓库](https://github.com/junxiang255?tab=repositories) · 遇到问题，欢迎在对应项目的 Issues 里附上运行环境、复现步骤和报错信息。
