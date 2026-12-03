# OpenAI Codex CLI & VS Code 扩展排错手册

本页汇总 OpenAI Codex 在 **Windows PowerShell、WSL2、macOS、Linux 与远程 SSH 容器** 中最常见的 5 类登录及运行报错与恢复命令。

---

## 1. `Token exchange failed: 403 Forbidden`

当终端打印 `403 Forbidden: Country, region, or territory not supported` 时，通常由两种原因叠加导致：
1. 本地缓存目录残留旧账号或过期会话凭证；
2. 当前终端进程实际走出的网络地区不在 OpenAI 官方支持列表内。

### 清理与恢复命令

```bash
# 第一步：先在终端退出当前会话
codex logout

# macOS / Linux / WSL2：备份并清理旧认证缓存
mv ~/.codex/auth.json ~/.codex/auth.json.bak 2>/dev/null || true
```

Windows PowerShell 用户执行：

```powershell
$authPath = "$env:USERPROFILE\.codex\auth.json"
if (Test-Path $authPath) { Rename-Item $authPath "$authPath.bak" }
```

确认终端出口已位于支持地区后，重启终端再执行登录。

---

## 2. 端口 `1455` 冲突、`os error 10013` 与 WSL2 回调失败

Codex 默认启动本地 `http://localhost:1455` 监听 OAuth 回调。在 Windows Hyper-V / Docker 保留端口段、远程 SSH 服务器或 WSL2 环境下极易失败。

### 推荐方案：改用设备码授权（绕过 `1455` 端口）

```bash
codex login --device-auth
```

终端会输出一次性设备码和验证 URL，在任意浏览器打开验证页输入设备码即可完成授权，完全不依赖本地回环端口。

### WSL2 凭证同步备选方案

如果已在 Windows 宿主机完成登录，可直接把认证文件同步到 WSL2：

```bash
mkdir -p ~/.codex
cp /mnt/c/Users/<你的Windows用户名>/.codex/auth.json ~/.codex/auth.json
chmod 600 ~/.codex/auth.json
```

---

## 3. `Connection failed: error sending request`

出现该提示时按以下 2 点排查：
1. 确认本地网络配置已将 `localhost` 与 `127.0.0.1` 设为直连绕过；
2. 使用无后台守护进程模式启动，排除残留 daemon 卡死：

```bash
codex --no-daemon
```

---

## 4. `429 Too Many Requests` / `/add-phone` 手机验证

- **429 Usage Limit**：属于账号周期内 Codex 配额触顶，等待官方滑动窗口重置，或按需评估更高配额套餐（详见 [ChatGPT Plus 与 Pro 区别对比](https://aiytw.com/guide/chatgpt-plus-vs-pro)）。
- **跳转 `/add-phone` 提示电话号码必填**：Codex 具备本地代码读写能力，风控校验无法用邮箱或 2FA 替代，+86 号段通常不受支持。

更多图文步骤与号段冷却说明请参阅：
- [OpenAI Codex 报错用不了完整排查手册（403 / 1455 / WSL / 429）](https://aiytw.com/guide/codex-baocuo-403-denglu-shibai-jiejue)
- [ChatGPT 桌面端与 Codex 手机验证排查指南](https://aiytw.com/guide/chatgpt-zhuomian-shouji-yanzheng-zenme-guo)
