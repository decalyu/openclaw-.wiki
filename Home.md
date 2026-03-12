# 🦞 OpenClaw 部署指南

> **一句话介绍：OpenClaw 就是一个住在你电脑里的 AI 管家。**

你知道 ChatGPT 吧？OpenClaw 就像是一个加强版的 ChatGPT，但它不只是跟你聊天——它**真的能帮你干活**：

- 📧 帮你发邮件、管日历
- 🌐 帮你操作浏览器，自动填表、抓数据
- 📁 帮你管理文件、执行命令
- 💬 甚至能通过**微信、飞书、Telegram** 跟你对话

---

## 三、手把手安装教程（一步一步来）

### 方式一：最简单の一键安装（推荐新手）

#### 第 1 步：打开终端

- **Mac 用户**：按 `Command + 空格`，输入 `Terminal`（终端），回车打开
- **Windows 用户**：按 `Win` 键，搜索 `PowerShell`，右键「以管理员身份运行」

> 💡 **什么是终端？** 简单说就是一个可以输入命令的黑色窗口。你就把它想象成跟电脑「打字聊天」的地方。
<img width="570" height="370" alt="Screenshot 2026-03-12 at 15 33 37" src="https://github.com/user-attachments/assets/dbb38fcc-d95f-42a1-963d-3af3efb3d741" />

---

#### 第 2 步：复制粘贴安装命令

**Mac / Linux 用户**，复制这行命令，粘贴到终端，按回车：

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

**Windows 用户**，复制这行命令，粘贴到 PowerShell，按回车：

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

就这么一行，等它跑完就装好了 🎉

安装脚本会自动帮你：

1. ✅ 检查你电脑上有没有 **Node.js**（没有的话会自动帮你装）
2. ⬇️ 下载 **OpenClaw 本体**
3. 🧙 启动**配置向导**，引导你完成初始设置

<img width="570" height="370" alt="Screenshot 2026-03-12 at 15 41 23" src="https://github.com/user-attachments/assets/c52974bb-5a1b-4c10-a0c2-6bcafb89cfbf" />

---

#### 第 3 步：确认安全提示
安装成功后会OpenClaw的logo将出现在终端中
OpenClaw 会显示一段 **Security Warning（安全提示）**，屏幕底部会出现如下选项：

```
I understand this is personal-by-default and shared/multi-user use requires lock-down. Continue?

Yes / No
```

此时需要：

1. 使用**键盘方向键（↑ ↓）** 进行选择
2. 选择 **Yes**
3. 按 **Enter 键** 确认继续

这样即可继续完成 OpenClaw 的初始化配置。

<img width="704" height="47" alt="Screenshot 2026-03-12 at 16 04 24" src="https://github.com/user-attachments/assets/36d411a3-c036-4636-a342-1328aebd5e21" />

---

#### 第 5 步：选择 Onboarding 模式

安装时会看到两个选项：

- `QuickStart`
- `Manual`

**建议选择 `QuickStart`**，因为它更适合新手，可以先用默认配置快速完成安装；后续如果要改详细设置，再运行以下命令即可：

```bash
openclaw configure
```

**操作方法：** 看到 `QuickStart` 前面出现绿色圆点后，直接按 **Enter** 继续。

<img width="499" height="50" alt="Screenshot 2026-03-12 at 16 06 39" src="https://github.com/user-attachments/assets/27a43177-92d7-4eea-9442-8eb90b1f45ff" />

---

#### 第 6 步：选择 AI 模型提供商

OpenClaw 本身只是一个 AI Agent 框架，**并不自带大模型**，所以这一步需要选择一个 AI 模型提供商。

大家可以根据自己的需求、使用习惯和账号情况自行选择。如果你已经在用 OpenAI，直接选择 `OpenAI` 即可。

选好后按 **Enter** 进入下一步。

---

#### 第 7 步：选择认证方式

OpenClaw 只是一个 AI Agent 框架，真正提供智能能力的是后面的模型服务，所以这一步需要完成认证并连接对应的模型提供商。

如果选择 OpenAI，一般有两种常见方案：

**方案 1：使用 OpenAI API Key**

适合已经在 OpenAI Platform 上开通 API 的用户。先去 [OpenAI API Keys 页面](https://platform.openai.com/api-keys) 创建自己的密钥，再粘贴到 OpenClaw 里使用。

> 💡 API key 可在组织设置里的 API keys 页面创建和管理。

**方案 2：使用 ChatGPT 账号登录**

如果界面支持直接跳转登录，也可以在浏览器中打开认证页面，登录自己的 ChatGPT 账号完成授权。Codex CLI、App 和 IDE 扩展都支持用 ChatGPT 账号或 API key 登录，默认情况下会自动打开浏览器完成登录流程。

完成认证后，继续选择后面的 **AI 模型** 即可。

<img width="774" height="553" alt="Screenshot 2026-03-12 at 16 24 10" src="https://github.com/user-attachments/assets/fb41ef8d-514f-4691-8d44-db20c51c9e21" />
