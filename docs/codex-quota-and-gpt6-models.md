# GPT-6.3 Astra Official Launch, Codex Persistent Mode & 5-Hour Quota Guide (Dec 2026)

This reference summarizes verified OpenAI model status as of **December 13, 2026** following the official launch of **GPT-6.3 Astra** on December 11, 2026, explains how Codex CLI/IDE usage is metered across ChatGPT Plus and Pro tiers, and links to live pricing & regional billing checklists.

- Live multi-region pricing & self-service portal: [ChatGPT代充与 GPT代充实时价格首页 (aiytw.com)](https://aiytw.com/)
- Full Chinese guide hub (43 original guides covering ChatGPT Plus/Pro, Codex, Gemini, and Grok): [aiytw.com/guide](https://aiytw.com/guide)

---

## 1. GPT-6.3 Astra Official Highlights (Launched Dec 11, 2026)

- **Work / Codex Usage Boost**: Per OpenAI's official documentation ([ChatGPT Work & Codex Help Center](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)), on the same ChatGPT Plus or Pro plan at standard speed, included Work / Codex usage with **GPT-6.3 Astra** is approximately **3× GPT-6.2 Astra** (specific to Work/Codex workloads rather than a blanket multiplier across every surface).
- **Codex Persistent Mode**: Built for long-running multi-step engineering tasks—writing tests, iterating on failing builds, and refactoring across large repositories without losing momentum.
- **Native Audio-Video Reasoning & Front-End Quality**: Direct multimodal reasoning over dynamic video + audio streams alongside stronger UI/layout generation.

Full Chinese breakdown: [GPT-6.3 Astra 正式发布亮点解析与 GPT代充选型](https://aiytw.com/guide/gpt-6-3-astra-tibo-dongtai-yuce-yu-dingyue-zhunbei).

---

## 2. ChatGPT Plus vs. Pro 100 / 200 / 500 for GPT-6.3 Astra & Codex

| Plan | Rate-Limit Structure | Codex / Work & Persistent Mode Fit |
| :--- | :--- | :--- |
| **ChatGPT Go** | Basic window | Lightweight chat & writing entry tier |
| **ChatGPT Plus** | Shared rolling **5-hour window** + weekly cap | Strong everyday default now that GPT-6.3 Astra gives ~3× Work/Codex headroom at standard speed |
| **ChatGPT Pro 100** | **No 5-hour lockout** (expanded weekly/monthly pool) | ~5× Plus capacity for daily Codex refactoring without hitting mid-session cooldowns |
| **ChatGPT Pro 200** | **No 5-hour lockout** (large weekly/monthly pool) | High-concurrency Codex / Work sessions + **Ultrafast** mode |
| **ChatGPT Pro 500** | **No 5-hour lockout** (~25× Plus capacity) | Multi-day Persistent Mode automation and peak engineering throughput |

Compare regional tiers & renewal rules:
- [GPT代充与ChatGPT代充购买决策指南：选档、续费与质保边界](https://aiytw.com/guide/gpt-daichong-2026-zizhu-kami-bikeng-zhinan)
- [ChatGPT 菲区、埃区、智利区怎么选？Plus 与 Pro 价格对比](https://aiytw.com/guide/chatgpt-feiqu-aiqu-daichong-quebie)
- [GPT低价代充为什么便宜？价格差异与退款边界说明](https://aiytw.com/guide/gpt-dijia-daichong)

---

## 3. Codex CLI Quota-Saving Playbook

Codex quota drains based on **reasoning duration + re-sent context size + MCP tool outputs**, not message count.

```bash
/status       # Check remaining 5-hour and weekly headroom
/statusline   # Keep a persistent context bar in the terminal footer
/compact      # Compress history after completing a milestone
/new          # Reset context completely when switching modules
```

- Keep `AGENTS.md` concise (< 150 lines) and disable unused MCP servers in `~/.codex/config.toml`.
- If switching back from a third-party relay and seeing `403 Forbidden` or stale provider labels, run [`codex-clean`](https://pypi.org/project/codex-clean/) (`pip install codex-clean && codex-clean --scan`) to back up and restore official endpoints while keeping `[mcp_servers.*]` intact.

Related guides:
- [GPT-6.3 Astra 套餐选型与三区代充/续费核对清单](gpt-6-3-astra-plans-and-billing.md)
- [Codex Plugins, Skills, MCP & 5-Hour Quota Guide (zh-CN)](https://aiytw.com/guide/codex-chajian-skills-edu-shengliu-zhinan)
- [GPT-6 Models & ChatGPT Pro 100/200/500 Selection Guide (zh-CN)](https://aiytw.com/guide/gpt-xin-moxing-pro-edu-duibi-xuanxing)
- [One-Click Codex Official Reset Guide (zh-CN)](https://aiytw.com/guide/codex-huanyuan-guanfang-qingli-zhongzhuan)
