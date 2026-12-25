Android 环境安装指南

本文记录在 Android 手机上通过 Termux 和 Debian Linux 环境部署 OpenClaw 的过程，并整理当前已完成的配置、待验证事项及常见问题。

1. 项目目标

通过 Android 手机、Termux 和 Debian Linux 环境部署 OpenClaw，探索移动端个人 AI 助手的运行方案。

本项目以 Android + Termux + Debian（PRoot-Distro）为基础，计划接入 DeepSeek 模型，并进一步探索 Gateway 后台运行和微信集成。

2. 环境准备

2.1 硬件与软件

需要准备：

一部 Android 手机

Termux

Debian Linux 环境（通过 PRoot-Distro 部署）

Node.js

OpenClaw CLI

DeepSeek API Key

2.2 当前测试环境

项目当前环境操作系统Android终端环境TermuxLinux 环境Debian（PRoot-Distro）系统架构Linux ARM64Node.jsv24.24.0OpenClaw2026.12.20AI ProviderDeepSeek默认模型deepseek/deepseek-v4-pro 

以上版本为当前测试环境记录，后续版本变化时应同步更新。

3. 安装流程

第一步：安装 Termux

在 Android 手机上安装 Termux。

建议使用可信的官方发布渠道获取安装包，并确保 Termux 可以正常启动和执行命令。

第二步：准备 Debian 环境

在 Termux 中更新软件包：

pkg update && pkg upgrade 

安装 PRoot-Distro：

pkg install proot-distro 

安装 Debian：

proot-distro install debian 

进入 Debian：

proot-distro login debian 

进入 Debian 后，可以通过以下命令检查系统环境：

uname -m 

第三步：准备 Node.js 环境

在 Debian 中安装和配置 Node.js。

当前项目测试环境使用：

Node.js v24.24.0 Linux ARM64 

安装完成后检查版本：

node -v npm -v 

注意：Node.js 版本应符合当前 OpenClaw 版本的运行要求。

第四步：安装 OpenClaw CLI

根据 OpenClaw 官方安装说明完成 CLI 安装。

安装完成后检查：

openclaw --version 

确认命令可以正常执行，再继续配置。

第五步：配置 DeepSeek

按照 DeepSeek 接入文档完成 Provider 插件安装、API Key 配置和默认模型设置。

详细说明：

docs/deepseek-setup.md

当前配置记录：

Provider: DeepSeek Model: deepseek/deepseek-v4-pro 

注意：API Key 仅用于本地配置，不得上传至公开仓库。

4. 当前安装进度

已完成

[x] 安装 Termux

[x] 配置 Debian 环境

[x] 安装 Node.js

[x] 安装 OpenClaw CLI

[x] 安装 DeepSeek Provider 插件

[x] 配置 DeepSeek API Key

[x] 设置 DeepSeek 默认模型

尚未完成或验证

[ ] 验证 DeepSeek API 正常调用

[ ] 完成 OpenClaw Gateway 配置

[ ] 验证 Gateway 正常启动

[ ] 验证移动端长期运行稳定性

[ ] 完成微信接入

说明：当前 DeepSeek API 测试曾返回 Insufficient Balance，因此不能认定模型调用已经成功。Gateway 也尚未成功启动。

5. 当前问题与处理记录

5.1 终端交互问题

在部分 Android Termux + Debian 环境中，交互式菜单可能无法正确识别方向键，出现以下控制字符：

^[[A ^[[B 

这可能与终端类型、输入模式或 PRoot 环境有关。

后续需要继续检查终端兼容性，并探索使用非交互式命令完成配置。

5.2 DeepSeek API 余额问题

模型调用测试曾返回：

Insufficient Balance 

需要检查 DeepSeek API 账户余额、计费状态及 API Key 对应账户。

在模型调用成功之前，不应将 DeepSeek 接入标记为已验证。

5.3 Gateway 启动问题

当前环境中 Gateway 尚未成功启动。

已发现的问题包括：

Gateway 本地连接地址无法访问。

PRoot 环境缺少完整的 systemd 服务管理能力。

SQLite maintenance 相关检查可能受到 PID namespace 不可用的影响。

相关问题与处理记录：

docs/gateway-setup.md

docs/troubleshooting.md

注意：不要随意删除、改名或重建 OpenClaw 的 SQLite 数据库文件，也不要在问题原因尚未确认时强制清理维护锁。

6. 安全注意事项

不要将真实 DeepSeek API Key 上传至 GitHub。

不要公开 Gateway Token、账户密码或其他敏感信息。

上传配置文件前，应检查并脱敏所有凭据。

不要将包含个人信息的日志直接提交到公开仓库。

不要随意执行来源不明的安装脚本。

修改数据库或配置文件前，应确认操作影响，并做好必要备份。

7. 后续计划

项目后续按照以下顺序推进：

解决 DeepSeek API 余额问题，完成模型调用验证。

研究 Android + PRoot 环境下 Gateway 的启动问题。

探索 Gateway 后台运行与进程管理方案。

测试长时间运行的稳定性和资源占用。

在基础功能稳定后研究微信接入。

8. 相关文档

README.md：项目介绍与整体进度

docs/deepseek-setup.md：DeepSeek 接入说明

docs/gateway-setup.md：Gateway 配置与问题记录

docs/troubleshooting.md：故障排查记录

CHANGELOG.md：项目更新记录

项目原则： 只记录实际完成或经过验证的工作。尚未解决的问题应明确标记，不将计划中的功能描述为已经实现。

