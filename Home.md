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
