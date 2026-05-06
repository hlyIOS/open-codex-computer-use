# open-computer-use 主要作用（通俗版）

`open-computer-use` 的核心作用，可以理解为：

**给 AI Agent 提供一套“会用电脑”的标准能力。**

---

## 一句话说明

它把“看界面、找元素、点击、输入、滚动、拖拽”这些电脑操作，封装成统一的 `MCP` 接口，让不同 AI Agent 都能直接调用。

## 它具体做了什么

- 把本地系统自动化能力包装成一个可被 Agent 调用的服务。
- 提供统一的 9 个 Computer Use 工具（如 `get_app_state`、`click`、`type_text` 等）。
- 支持跨平台：`macOS`、`Linux`、`Windows`。
- 能接入多种 MCP 客户端，而不绑定某一个特定 Agent。

## 解决了什么问题

以前很多 Agent 只能“会聊天、会写代码”，但不会真正操作你的桌面应用。  
这个项目解决的就是这层能力缺口：让 Agent 可以通过标准协议，去执行真实的 GUI 操作流程。

## 适合谁用

- 想做“AI 自动操作电脑”能力的开发者
- 想把 Computer Use 接入自己 Agent 工作流的团队
- 想基于开源方案研究/扩展跨平台 CUA（Computer Use Agent）能力的人

## 可以把它类比成什么

如果把 AI Agent 比作“大脑”，那 `open-computer-use` 就是它的“手和眼睛”的统一驱动层。
