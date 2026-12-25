OpenClaw Android 故障排查指南

本文记录项目部署过程中遇到的问题及后续排查方向。

1. 终端方向键无法使用

现象

在 Termux + Debian 环境中，OpenClaw 交互式菜单无法正常使用方向键，终端可能显示：

^[[B

排查方向

检查 Termux 输入和终端类型。

检查 Debian 环境中的终端兼容性。

检查交互式菜单对方向键的支持情况。

尝试使用其他菜单导航方式。

2. DeepSeek API 返回 Insufficient Balance

现象

模型调用测试返回：

Insufficient Balance

排查方向

检查 DeepSeek API 账户余额。

检查 API 计费状态。

确认 API Key 是否属于正确账户。

检查模型调用权限。

3. Gateway 无法启动

现象

曾出现以下错误：

existing config is missing gateway.mode

同时 Gateway 状态显示 stopped，连接时出现 ECONNREFUSED。

排查方向

检查 Gateway 配置。

确认 gateway.mode 设置。

检查 Gateway 进程状态。

检查本地端口和连接状态。

4. 安全注意事项

排查问题时，不要公开：

API Key

Gateway Token

账号密码

完整敏感配置文件

5. 后续更新

随着项目测试推进，持续记录问题现象、复现条件、原因分析和经过验证的解决方案。

