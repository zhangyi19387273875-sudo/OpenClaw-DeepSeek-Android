Android 环境安装指南

本文记录在 Android 手机上部署 OpenClaw 的安装过程。

1. 项目目标

通过 Android 手机、Termux 和 Debian 环境部署 OpenClaw，探索移动端个人 AI 助手的运行方案。

2. 环境准备

需要准备：

Android 手机

Termux

Debian Linux 环境

OpenClaw CLI

DeepSeek API

3. 安装进度

目前已完成：

[x] 安装 Termux

[x] 配置 Debian 环境

[x] 安装 OpenClaw CLI

[x] 安装 DeepSeek Provider 插件

[x] 配置 DeepSeek API Key

仍需完成：

[ ] 验证 DeepSeek API 正常调用

[ ] 完成 OpenClaw Gateway 配置

[ ] 验证移动端长期运行稳定性

[ ] 接入微信

4. 当前问题

终端交互问题

在部分 Android Termux + Debian 环境中，交互式菜单可能无法正确识别方向键，出现 ^[[B 等控制字符。

API 余额问题

DeepSeek API 测试曾返回 Insufficient Balance，需要确认 API 账户余额和计费状态。

5. 安全注意事项

不要将真实 API Key、Gateway Token、密码或未经脱敏的配置文件上传至公开仓库。

6. 后续计划

持续完善安装指南、模型接入、Gateway 配置和微信集成文档。

