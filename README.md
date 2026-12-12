# 田园蜥蜴翻译模块（Xposed 模块）

把系统里任意应用界面上的外语文字实时翻成中文（或 18 种语言）的 Xposed 模块，自带独立设置界面，勾上作用域即生效。离线版内置中英双向词典，全程零流量。

## 信息

| 版本 | 包名 | 版本 | 说明 |
|---|---|---|---|
| 联网版 | com.tyxy.tmod | 2.4（code 24） | 18 种语言，任意方向互译，需要网络 |
| 离线版 | com.tyxy.tmodo | 2.6（code 26） | 仅中文 ↔ 英文，词典内置，全程不联网 |

环境要求：Xposed / LSPosed（xposedminversion 82），原生 ROM 需自行装框架。
授权：完全免费，源码开放。

## 共同特性

1. 作用域内默认全翻：LSPosed 里勾选应用即生效。
2. 四层抓取：View 文本与输入框 hint、Canvas 直接绘制文字、WebView 页面内容、Dialog / 弹窗。
3. 源语言可指定或「自动检测」。
4. 目标语言 18 种：简中、繁中、英、日、韩、俄、法、德、西、葡、越、泰、印尼、阿拉伯、意、土、印地、马来。
5. 语言对规则：形如 en>zh-CN，多语言混杂应用可按规则分流。
6. 按应用策略：每个包名可单独指定目标语言或关闭翻译。

## 下载

最新版见 [Releases](https://github.com/PoorMaid/TyxyModule/releases/latest)。

反馈邮箱：tyxypoor@outlook.com
