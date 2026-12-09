# GPT-6 Models, GPT-6.3 Rumor Fact-Check & Codex 5-Hour Quota Guide (Dec 2026)

This reference summarizes verified OpenAI model status as of **December 10, 2026**, explains how Codex CLI/IDE usage is metered across ChatGPT Plus and Pro tiers, and links to complete billing and setup checklists.

For the full Chinese guide hub (43 original guides covering ChatGPT Plus/Pro, Codex, Gemini, and Grok), visit [aiytw.com/guide](https://aiytw.com/guide).

---

## 1. GPT-6.2 vs. "GPT-6.3 Astra" Community Rumors

- **Current Official Flagships**: **GPT-6.2 Astra** and **GPT-6.2 Sol** (released November 17, 2026), building on the September 2026 GPT-6 Astra architecture.
- **Unconfirmed Rumor Signals**: Between December 5 and December 9, 2026, developers spotted internal codename strings (`gpt-saffron` and `gpt-marigold`) in third-party CLI tool builds and reported faster/denser responses in Codex, alongside ambiguous X replies from OpenAI product lead Tibo (`@thsottiaux`).
- **Official Status**: No `gpt-6.3` model card or API model ID has been published by OpenAI as of December 10, 2026. Avoid unofficial proxies claiming paid "early GPT-6.3 access."

Related deep dive: [GPT-6.3 Astra & Tibo Tracking Guide](https://aiytw.com/guide/gpt-6-3-astra-tibo-dongtai-yuce-yu-dingyue-zhunbei).

---

## 2. ChatGPT Plus vs. Pro 100 / 200 / 500 for Codex Engineering

| Plan | Rate-Limit Structure | Codex / Work & Speed Highlights |
| :--- | :--- | :--- |
| **ChatGPT Go** | Basic window | Lightweight chat & writing entry tier |
| **ChatGPT Plus** | Shared rolling **5-hour window** + weekly cap | Pools web chat, images, tools, and Codex into one shared bucket |
| **ChatGPT Pro 100** | **No 5-hour lockout** (expanded weekly/monthly pool) | ~5× Plus capacity for consistent daily Codex work |
| **ChatGPT Pro 200** | **No 5-hour lockout** (large weekly/monthly pool) | Larger Codex/Work headroom + **Ultrafast** mode for GPT-6.2 Sol |
| **ChatGPT Pro 500** | **No 5-hour lockout** (~25× Plus capacity) | Full **Ultrafast** support across GPT-6 Astra & Sol |

Full comparison & live multi-region guide: [GPT-6 Models & ChatGPT Pro 100/200/500 Selection Guide](https://aiytw.com/guide/gpt-xin-moxing-pro-edu-duibi-xuanxing).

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
- [Codex Plugins, Skills, MCP & 5-Hour Quota Guide (zh-CN)](https://aiytw.com/guide/codex-chajian-skills-edu-shengliu-zhinan)
- [2026 GPT Self-Service CDK & Anti-Scam Handbook (zh-CN)](https://aiytw.com/guide/gpt-daichong-2026-zizhu-kami-bikeng-zhinan)
- [One-Click Codex Official Reset Guide (zh-CN)](https://aiytw.com/guide/codex-huanyuan-guanfang-qingli-zhongzhuan)
