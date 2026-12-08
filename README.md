<p align="center">
  <a href="https://github.com/HSSkyBoy/BiliFlashDrop"><img src="public/icons/LogoSponsorBlocker.svg" width="256" height="256" alt="Logo"></img></a>
  <br/>
  <sub>Logo based on <a href="https://github.com/munadikieh">@munadikieh</a></sub>
</p>

<h1 align="center">我将如闪电般空降 (BiliFlashDrop)</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/HSSkyBoy/BiliFlashDrop" alt="LICENSE" /></a>
  <a href="https://github.com/HSSkyBoy/BiliFlashDrop/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/HSSkyBoy/BiliFlashDrop/ci.yml" alt="CI Status" /></a>
  <a href="https://chromewebstore.google.com/detail/bpheenkkpfbnibpaigfbpgpdgegicnlk"><img src="https://img.shields.io/chrome-web-store/v/bpheenkkpfbnibpaigfbpgpdgegicnlk?label=Chrome%20Web%20Store" alt="Chrome Web Store" /></a>
</p>

恰饭？桌子都给你掀了(/= _ =)/~┴┴ 带你精准空降到赞助广告结束或者高能时刻，自动跳过视频中的赞助广告、片头片尾、一键三连提醒等片段，让你的视频体验毫无中断！

除了广告之外，插件还支持跳过开场结尾动画、一键三连提示，或者直接空降到高能时刻。插件中所有的标注片段都来自网友众包标注，您也可以提交自己的片段来为空降指挥部添砖加瓦。

本插件移植自 [SponsorBlock](https://github.com/ajayyy/SponsorBlock)，保留了大部分的 UI 和使用方法，并针对中文视频网站做了深度适配。

### 维护频道

[![Channel](https://img.shields.io/badge/Telegram-@ReBiliSponsorBlock-2CA5E0?style=flat-square&logo=telegram&logoColor=white)](https://t.me/ReBiliSponsorBlock)

## 安装

| 浏览器 | 安装方式 |
| --- | --- |
| Chrome / Edge 及其他 Chromium 浏览器（102+） | [Chrome Web Store](https://chromewebstore.google.com/detail/bpheenkkpfbnibpaigfbpgpdgegicnlk)（推荐，Edge 也可直接安装） |
| Firefox（140+，Android 版 142+） | AMO 商店审核中，过渡期间从 [GitHub Release](https://github.com/HSSkyBoy/BiliFlashDrop/releases/latest) 下载 `FirefoxExtension.zip`，在 `about:debugging` 中临时加载 |
| Safari（macOS，实验性） | 从 [GitHub Release](https://github.com/HSSkyBoy/BiliFlashDrop/releases/latest) 下载 `Safari-macOS-universal.dmg` |

手动安装 Chrome 版：从 Release 下载 `ChromeExtension.crx`，打开扩展管理页面（`chrome://extensions/` 或 `edge://extensions/`），开启“开发者模式”，将 `.crx` 文件直接拖入页面即可。

Safari 版为 ad-hoc 签名、未公证：双击打开 dmg 并将 `BiliFlashDrop.app` 拖入 **Applications（应用程序）** 文件夹，在 Safari 中依次开启 **设置 → 高级 → 显示网页开发者功能**，并在 **开发者** 中勾选 **允许未签名的扩展**，随后运行 `BiliFlashDrop.app` 并在 Safari 扩展设置中启用即可。

> 注意：Edge 商店中的同类扩展不是本仓库维护的版本，问题请勿在此反馈；自行构建的版本也不接受反馈。

## 功能

如果你使用过原版 SponsorBlock，核心功能和交互基本保持一致。可以在这个[示例视频](https://www.bilibili.com/video/BV1bY4y1v7Mb/)上体验精准空降。

相比 [原插件](https://github.com/ajayyy/SponsorBlock) 的变化：

- 专注简体和繁体中文体验。
- 加入绑定搬运视频功能，绑定的视频可自动从 SponsorBlock 数据库获取片段信息。
- 内置灵活的跳过规则引擎、自定义快捷键与个人贡献统计面板。

## API 与隐私政策

- 推荐节点配置（国内加速镜像）：[https://nkbe.top/bilisponsorblock/servers.v4.json](https://nkbe.top/bilisponsorblock/servers.v4.json)（同步自 [BilibiliSponsorBlock/server_list](https://github.com/BilibiliSponsorBlock/server_list)）
- 服务端文档：[BilibiliSponsorBlock/server](https://github.com/BilibiliSponsorBlock/server/tree/master/doc)
- 原项目文档：[SponsorBlock API Docs](https://wiki.sponsor.ajay.app/w/API_Docs)
- 隐私政策：[https://nkbe.top/bilisponsorblock/privacy.html](https://nkbe.top/bilisponsorblock/privacy.html)

## 反馈

提交 issue 前请先确认插件已更新到最新版，并注明浏览器、安装来源、插件版本和使用的服务端节点。

## 致谢

感谢 [ajayyy](https://github.com/ajayyy) 创造的 [SponsorBlock](https://github.com/ajayyy/SponsorBlock)！

感谢原项目作者前期的开源开发。本仓库为社区独立维护的分支，与原作者及其已停更项目、域名、频道及任何捐赠渠道均无关联。

## 开源协议

本项目遵循 GNU GPL v3 开源协议。
