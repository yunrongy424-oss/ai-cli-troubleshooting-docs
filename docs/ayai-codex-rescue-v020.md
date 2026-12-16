# AYai Codex 急救箱（v0.2.0 公开内测版）：Codex 一直重连与身份验证排查指南

> 独立开源项目（MIT License，Windows x64 免安装，非 OpenAI / Microsoft 官方工具）：一键检测 OpenAI Codex 桌面端常见问题，将安装位置、本地 `app-server` 服务、配置文件、代理端口、模型额度与官方平台容量分层判断，所有修改经用户确认后才执行并支持一键恢复原始设置。

## 一、官方直链下载与 SHA-256 校验

- **国内免加速直链（阿杨ai源头官网本站下载）**：[AYai-Codex-Rescue-v0.2.0-win-x64.zip（60.8 MB）](https://aiytw.com/downloads/AYai-Codex-Rescue-v0.2.0-win-x64.zip)
- **官网常见问题下载入口**：[https://aiytw.com/faq](https://aiytw.com/faq)
- **完整中文图文使用说明**：[AYai Codex 急救箱排查指南（aiytw.com）](https://aiytw.com/guide/ayai-codex-rescue-yijian-paicha-gongju)
- **GitHub 开源仓库与 Releases**：[github.com/yunrongy424-oss/ayai-codex-rescue](https://github.com/yunrongy424-oss/ayai-codex-rescue) · [v0.2.0 发布页](https://github.com/yunrongy424-oss/ayai-codex-rescue/releases/tag/v0.2.0)
- **在线项目主页**：[yunrongy424-oss.github.io/ayai-codex-rescue](https://yunrongy424-oss.github.io/ayai-codex-rescue/)

```powershell
Get-FileHash .\AYai-Codex-Rescue-v0.2.0-win-x64.zip -Algorithm SHA256
# 预期值：2F4155B26FEE659C47203CEA97662479D7A53FC4213AE79CD87614D5260BFBBA
```

*(提示：公开内测版 EXE 尚未进行商业代码签名，请先核验下载来源及 SHA-256，无需关闭系统安全防护。)*

## 二、解决哪几类高频痛点？

| 报错现象 | 常见根因 | 工具排查方式 |
| :--- | :--- | :--- |
| **一直在重新连接** | 网页端正常但 Codex 桌面端代理端口不匹配或配置异常 | 识别本机监听的 HTTP / 混合代理候选端口，通过双站 HTTPS 预检后给出方案，确认后才写入 |
| **账户身份验证不可用** | 本地内置 `app-server` 异常或会话状态未同步 | 独立检测本地服务响应与登录态，支持确认后重启复检 |
| **Selected model is at capacity** | 官方远端临时满载，并非个人额度耗尽 | 明确区分满载与限额，避免盲改网络或误删配置 |
| **本地配置与中转站残留** | `~/.codex/config.toml` 顶层语法错或残留自定义入口 | 仅隔离可安全解析的顶层异常项，保留 MCP、项目信任与聊天记录 |

## 三、可逆回滚与配套开源工具

- 首次写入前使用当前用户 DPAPI 加密保存还原点，点击界面 **「恢复原始设置」** 或退出后运行 **`Rollback.cmd`** 即可撤销。
- 如需清理第三方中转站一键脚本残留（支持 Windows/macOS/Linux），可配合使用开源工具 [codex-clean](https://yunrongy424-oss.github.io/codex-clean/) 与 [一键还原官方 Codex 指南](https://aiytw.com/guide/codex-huanyuan-guanfang-qingli-zhongzhuan)。
- 排障通过后如需升级官方个人账号 Plus / Pro 100 / 200 / 500 体验 GPT-6.3 Astra，可参考 [阿杨ai源头 GPT代充首页](https://aiytw.com/) 与 [2026 GPT代充选购与防坑总指南](https://aiytw.com/guide/gpt-daichong-2026-zizhu-kami-bikeng-zhinan)。
