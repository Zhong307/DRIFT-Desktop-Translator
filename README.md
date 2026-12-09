# DRIFT Desktop Translator

DRIFT 是一款桌面悬浮翻译与角色对话工具。

## 下载

请到 [Releases](https://github.com/Zhong307/DRIFT-Desktop-Translator/releases) 下载与你电脑系统对应的安装包：

- **macOS 17.4**：`DRIFT-17.4-macOS-Universal.zip`
- **Windows 1.0.2**：`DRIFT-Windows-x64-Portable-v1.0.2.zip`
- **跨平台总包**：`DRIFT-17.4-Windows-and-macOS.zip`

macOS 包支持 Apple Silicon 与 Intel。Windows 包适用于 64 位 Windows 10/11，已内置 Electron，解压后双击 `DRIFT.exe`。Windows 版是单独的旧版实现，功能没有 macOS 版完整。

## 编辑人物与世界设定

macOS 17.4 首次运行后，会在 `~/Library/Application Support/DRIFT/世界书/` 创建 Markdown 世界书，包含共同世界、Gust、Haven、Rainbow、AJ 和对话规则。也可以在聊天界面点击角色名称，再选“打开世界书文件夹…”。直接用文本编辑器修改保存，下一次发送消息即生效；升级不会覆盖已有文件。

世界书内容会随聊天请求发送给 DeepSeek。不要在文件里写 API Key、密码或不希望传出的隐私。

## 重要说明

- macOS 版未经 Apple 公证；Windows 版未经代码签名，系统可能显示安全提示。
- 安装包不包含开发者的 API Key、聊天记录、翻译历史、世界书或个人资料。
- 用户需自行提供 DeepSeek API Key，并自行承担相应 API 费用。