# AI CLI & IDE Troubleshooting Handbook (2026)

欢迎查阅 **AI 编程终端与 IDE 常见报错独立排障手册（2026 版）**。本文档聚焦开发者在日常使用 **OpenAI Codex CLI / VS Code 扩展**、**Google Antigravity（反重力 IDE）**、**ChatGPT 网页/桌面端** 以及 **Grok / Gemini** 时最高频的认证、回调端口、地区合规、额度 `429` 与账单拒付故障，提供可直接执行的诊断命令与速查表。

> 本文档为独立开源技术排错笔记，与 OpenAI、Google、Anthropic、xAI 无隶属关系。更详细的中文图文与全站知识库可参考 [aiytw.com 中文 AI 排错与订阅指南中心](https://aiytw.com/guide)。

---

## 高频错误码一键索引

| 工具 / 平台 | 典型错误输出 | 根因定位 | 排障文档 |
| :--- | :--- | :--- | :--- |
| **OpenAI Codex** | `Token exchange failed: 403 Forbidden` | 本地 `~/.codex/auth.json` 失效令牌或出口不在支持地区 | [Codex CLI 排错](codex-cli-debugging.md) |
| **OpenAI Codex** | `os error 10013` / 浏览器授权后终端卡死 | `localhost:1455` 端口保留冲突或 WSL2 回环隔离 | [Codex CLI 排错](codex-cli-debugging.md) |
| **OpenAI Codex** | `Phone number is required` (`/add-phone`) | 触发 Codex 短信风控，+86 号段通常无法接收 | [Codex 手机验证说明](https://aiytw.com/guide/chatgpt-zhuomian-shouji-yanzheng-zenme-guo) |
| **Google Antigravity** | `Your current account is not eligible` | 账号关联国家与当前网络出口未同时位于支持区 | [Antigravity IDE 排错](antigravity-ide-debugging.md) |
| **Google Antigravity** | 卡 `Setting Up Your Account` / `429 Quota Exceeded` | 需 `g.co/verifyaccount` 放行、企业/教育域限制或免费配额耗尽 | [Antigravity IDE 排错](antigravity-ide-debugging.md) |
| **Gemini 订阅/支付** | 居住地区不匹配 / 订阅没生效 | Google 账号残留旧支付资料冲突，或跨区升级渠道不兼容 | [Google 支付资料清理教程](https://aiytw.com/guide/google-zhifu-ziliao-zenme-shanchu-gemini) · [订阅未生效排查](https://aiytw.com/guide/gemini-bei-feng-dingyue-meishengxiao-zenme-ban) |
| **Grok / Cursor** | 充值失败 / `sso` Cookie 失效 / Cursor 权益未同步 | 误传 `cf_clearance`、Cookie 过期或账号绑定不一致 | [Grok 充值与 sso Cookie 排查](https://aiytw.com/guide/grok-chongzhi-shibai-sso-cookie-cursor-paicha) |
| **ChatGPT Web/Billing** | `/api/auth/session` 返回 `{}` / 银行卡被拒 | 浏览器 Cookie 冲突、发卡行风控或账单地区不匹配 | [ChatGPT 会话与账单排错](chatgpt-session-and-billing-errors.md) |
| **OpenAI Skydive** | 免费号无额度 / Mac 无控制权限 / 桌端手机验证 | 需 Plus（限时每周 1 小时）或 Pro；Mac 开屏幕录制与辅助功能；先充 Plus 可大概率跳过手机验证 | [Skydive 与 GPT-Ada 说明](openai-skydive-and-gpt-ada-2026.md) · [主站四区图文指南](https://aiytw.com/guide/openai-skydive-mac-windows-shangshou-yu-zhifubao-dingyue-zhinan) |
| **多平台选型** | ChatGPT Pro 100/200/500（四区含美区）vs Gemini 三渠道 | 不同并发、同区补差升级与编程 Agent 额度差异 | [2026 AI 编程套餐选型矩阵](ai-plan-selection-matrix.md) · [四区实时价对比](https://aiytw.com/guide/chatgpt-meiqu-daichong-yu-feiqu-aiqu-zhili-duibi) |

---

## 快速导航与延伸资源（2026-12-23 更新）

- 完整中文图文排错库（47 篇）：[aiytw.com 指南中心](https://aiytw.com/guide)
- OpenAI Skydive & GPT-6.3 Astra 四区实时报价（菲/埃/智/美）：[阿杨ai源头首页（aiytw.com）](https://aiytw.com/) · [Skydive 双端上手指南](https://aiytw.com/guide/openai-skydive-mac-windows-shangshou-yu-zhifubao-dingyue-zhinan) · [原生美区美元专区](https://aiytw.com/products/chatgpt-plus-us) · [四区对比专稿](https://aiytw.com/guide/chatgpt-meiqu-daichong-yu-feiqu-aiqu-zhili-duibi)
- Codex 403 / 1455 / WSL 图文详解：[OpenAI Codex 报错用不了怎么修](https://aiytw.com/guide/codex-baocuo-403-denglu-shibai-jiejue)
- Antigravity 地区与 429 详解：[Google Antigravity（反重力）报错与卡加载排查](https://aiytw.com/guide/google-antigravity-baocuo-kalu-429-jiejue)
- 主站首页与常见服务说明：[aiytw.com](https://aiytw.com/)
- 配套开源排错工具与对照站：[AI 编程报错码速查（Cloudflare Pages）](https://ai-error-code-lookup.pages.dev/) · [支付拒付与 Session JSON 校验器（Netlify）](https://chatgpt-payment-session-debugger.netlify.app/) · [2026 Global AI Plans Matrix（Codeberg Pages）](https://ayai.codeberg.page/) · [GitHub Pages 中文总索引](https://yunrongy424-oss.github.io/chatgpt-plus-china-guide/)
