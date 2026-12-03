# Google Antigravity（反重力 IDE）排错与地区合规手册

Google Antigravity 作为 Agent-first AI 编程环境，上手时最常遇到地区资质校验、客户端卡加载、设备二次安全验证及多文件任务触发 `429 Quota Exceeded` 问题。

---

## 1. 报错 `Your current account is not eligible`（地区不可用）

Google Antigravity 会同时校验 **两个维度**：
- 当前网络出口所在国家/地区；
- 该 Google 账号后台绑定的「历史关联国家/地区」。

仅切换网络出口而账号历史归属地仍在非支持区，依然会报错。

### 官方合规核查与改区流程

1. 使用同一 Google 账号打开 `https://policies.google.com/terms`，查看页面顶部显示的「国家/地区版本」。
2. 若不在官方支持区（如美、日、台等），前往官方表单：`https://policies.google.com/country-association-form`。
3. 理由选择 `Other reason`，简明说明因开发工作需要使用支持地区的开发者工具并提交。
4. 等待官方确认邮件（通常 30 分钟至数小时生效），收到邮件后彻底退出 Antigravity 客户端重新授权登录。

详细表单填写图文可参考：[Google Antigravity 官方改区教程](https://aiytw.com/guide/google-antigravity-diqu-shouxian-gaiqu-jiaocheng)。

---

## 2. 网页授权成功但客户端卡加载 / 卡 `Setting Up Your Account`

按以下顺序逐项排除：

1. **检查账号性质**：公司 Google Workspace 域账号、高校 `.edu` 教育域账号、或未满 18 周岁的受监管账号容易触发权限限制，建议优先使用成年个人 `@gmail.com` 账号。
2. **排查二次安全放行**：在浏览器访问 `https://g.co/verifyaccount`，确认是否存在待放行的设备安全提醒。
3. **开启系统自动对时**：本地系统时钟偏差数分钟即会导致 OAuth Token 验签失败。
4. **确认桌面进程网络接管**：部分浏览器扩展只接管浏览器流量，桌面客户端进程未走同一出口，导致登录回调与后端握手不一致。

---

## 3. 高频开发触发 `429 Quota Exceeded` 与 `Agent terminated due to error`

- **429 额度耗尽**：多文件检索、自动测试与批量重构消耗 Token 较快；临时处理可先切轻量模型并等待刷新窗口。重度工程开发建议参考 [Gemini Pro 与 Google AI Ultra（5x / 20x）对比](https://aiytw.com/guide/gemini-xuesheng-renzheng-yu-pro-ultra-duibi) 评估配额层级。
- **Agent terminated due to error**：多由客户端版本过旧或会话凭证失效引发，建议更新至最新客户端版本后退出清缓存重登。

完整中文排障清单与常见问题请见：[Google Antigravity（反重力）报错用不了怎么办？卡加载与 429 排查](https://aiytw.com/guide/google-antigravity-baocuo-kalu-429-jiejue)。
