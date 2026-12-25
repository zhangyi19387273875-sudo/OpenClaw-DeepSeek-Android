OpenClaw-DeepSeek-Android

Android-based OpenClaw deployment with DeepSeek integration

一个探索在 Android 移动设备上部署 OpenClaw，并接入 DeepSeek 模型的开源项目。

本项目以 Termux + Debian（PRoot-Distro）为基础运行环境，记录安装、配置、故障排查及移动端兼容性测试过程。

项目目标

探索在 Android 设备上运行 OpenClaw。

接入 DeepSeek 模型，构建移动端 AI 助手运行环境。

研究 Android 环境下的 Gateway 配置与后台运行。

探索微信等消息渠道的后续接入。

整理可复现的部署流程和技术文档，为其他开发者提供参考。

当前项目状态

开发阶段：基础部署与兼容性验证

项目状态Android + Termux 环境已完成基础配置Debian（PRoot-Distro）已完成安装Node.js已完成安装OpenClaw CLI已完成安装DeepSeek Provider已安装DeepSeek API Key已配置DeepSeek 模型调用待验证Gateway 启动待解决微信接入计划中 

注意：当前 Gateway 尚未成功启动，DeepSeek 模型调用也尚未完成验证。本项目仍处于开发和测试阶段。

运行环境

当前已测试的基础环境：

Android

Termux

Debian（PRoot-Distro）

Node.js v24.24.0

Linux ARM64

OpenClaw 2026.12.20

不同 Android 设备、系统版本及运行环境可能存在兼容性差异。

项目文档

文档内容Android 安装指南Termux、Debian 和 OpenClaw 安装DeepSeek 模型接入指南DeepSeek Provider 和 API 配置Gateway 配置指南Gateway 基础配置与连接故障排查指南已发现问题、排查过程及解决进展配置示例说明配置文件说明与安全注意事项项目更新日志开发进度和版本变化贡献指南项目贡献方式项目截图说明项目截图和测试记录 

当前已知问题

Gateway 启动问题

在 Android + Termux + Debian PRoot 环境中，Gateway 启动过程中出现 SQLite offline maintenance 错误。

当前环境检查发现：

/proc/self/ns OK directory /proc/self/ns/pid ERROR ENOENT 

该现象与 OpenClaw 官方记录的 PRoot PID namespace 兼容性问题高度吻合，目前仍在跟踪和验证。

相关记录：

OpenClaw Issue #194345

OpenClaw PR #195664

详细排查过程请查看 故障排查指南。

版本规划

v0.1.0：完善项目基础文档与安全检查。

v0.2.0：完成 Gateway 启动和 DeepSeek 模型调用验证。

v0.3.0：探索微信接入和 Android 移动端稳定性优化。

以上为计划目标，不代表相关功能已经实现。

安全说明

请勿将以下内容提交到公开仓库：

API Key

Gateway Token

账号密码

个人敏感信息

包含认证信息的完整配置文件

提交前请检查代码、配置和日志，确保没有泄露敏感信息。

参与贡献

欢迎提交 Issue、提出建议或参与文档完善。

具体方式请查看 CONTRIBUTING.md。

开源许可证

本项目采用 MIT License，详情请查看 LICENSE。

项目状态：持续开发中。

