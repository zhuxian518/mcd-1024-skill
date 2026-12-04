<div align="center">

# 🍔 McMates · 麦麦老友记

**The McDonald's ordering Skill that gives you exactly one answer** — it remembers every order you've placed, and tells you what a Big Mac costs across China today.

![MCP](https://img.shields.io/badge/MCP-mcd--mcp-D9541E?logo=materialdesignicons&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-WorkBuddy_/_any_MCP_client-3B6D11)
![Index Coverage](https://img.shields.io/badge/Big_Mac_Index-21_cities_realtime-854F0B)
![License](https://img.shields.io/badge/License-MIT-378ADD)
![MCD Developer Innovation Challenge](https://img.shields.io/badge/MCD_Innovation_Challenge-Entry-D9541E)

English · [中文](README.md)

[Three Capabilities](#three-capabilities) · [Architecture](#architecture) · [Quick Start](#quick-start) · [Target Users](#target-users) · [Privacy & Security](#privacy--security) · [Contest](#contest)

</div>

## Table of Contents

- [About](#about)
- [Three Capabilities](#three-capabilities)
- [Architecture](#architecture)
- [Three Design Principles](#three-design-principles)
- [Quick Start](#quick-start)
- [Target Users](#target-users)
- [Privacy & Security](#privacy--security)
- [Tech Stack](#tech-stack)
- [Product Case](#product-case)
- [Contest](#contest)
- [Runtime, Data & Maintenance Notes](#runtime-data--maintenance-notes)
- [License](#license)

## About

"What's for lunch?" is probably the most exhausting decision a modern person makes every day. McDonald's menu has over a hundred items, plus member coupons, combos and limited-time offers — the more choices, the slower the order. By the time you've finally decided, half your lunch break is gone.

McMates flips the approach: **you don't pick — an old friend picks for you.** Just say "What should I eat for lunch, under 30, extra protein" and it returns one answer — why this one, whether it hits your nutrition targets, and the after-coupon price, in three lines. Below that come two alternatives: an "old friend" you've ordered many times and rated five stars last time, and a "try something new" that follows your taste but you haven't had yet. How does it know you so well? Because it remembers every order you've placed here. The official API only exposes your last 10 orders; McMates stores them in a local memory bank on your computer, so it gets smarter the more you use it.

At the end of every recommendation is a "McMates Fun Fact". *The Economist* has used the Big Mac Index since 1986 to measure purchasing power — the same burger everywhere, at very different prices, arguably economics' most famous invention. McMates Fun Fact brings the idea to Chinese cities: in the first survey of 11 core business districts nationwide, the most expensive Big Mac wasn't in Shanghai but in Chongqing's Jiefangbei — ¥29, ¥3.5 more than Shanghai — while Beijing, Shanghai, Guangzhou and Shenzhen all sat in the cheap tier. This ever-growing price archive keeps you informed about every yuan you spend.

It solves three things: **turning "can't decide" into "one answer"; turning "use and forget" into "knows you better over time"; turning "spending blindly" into "spending knowingly".** For users, that's saved decision effort and real money; for McDonald's, an AI assistant that remembers customers keeps them coming back — every conversational recommendation is a naturally occurring order conversion.

## Three Capabilities

**① That's the one — single recommendation**
> "What's for lunch, under 30, extra protein"
> → Double cheeseburger + 2 McSpicy wings + freshly brewed coffee: 38 g protein, ¥26.8 after coupon, with three lines of reasoning. Not satisfied? Keep reading.

**② Old friend & try something new — two alternatives from your memory**
> · Old friend: Grilled chicken thigh burger medium combo — your 4th time this month, you rated it five stars last time
> · Try something new: Angus thick-cut bacon burger — in your favorite beef cluster, you haven't tried it yet

**③ McMates Fun Fact — one a day, plus a national price check**
> 📊 *The Economist* invented the Big Mac Index in 1986 to measure purchasing power across countries. We brought it to Chinese cities: first survey of 11 cities, the most expensive is Chongqing Jiefangbei (¥29), not Shanghai. Say "show the index" for the full list.

## Architecture

```mermaid
flowchart TD
    U["👤 User: what's for lunch, under 30, extra protein"]
    subgraph S["🤖 McMates"]
        direction LR
        D["📌 Decision layer<br/>menu→nutrition→coupon→pricing<br/>single recommendation"]
        M2[("💾 Memory layer<br/>local memory bank<br/>old friend & try new")]
        X["📈 Index layer<br/>21-city Big Mac sampling<br/>fun fact"]
    end
    M["McDonald's MCP<br/>mcp.mcd.cn"]

    U -->|"intent + constraints"| S
    D <--> M
    X <--> M
    M2 --> D
    S -->|"🍔 one answer + alternatives + fun fact"| U
```

**One conversation, three time horizons**: the decision layer handles "now", the memory layer accumulates "the past", the index layer provides "the macro view". See [MCP_INTEGRATION.md](MCP_INTEGRATION.md) for the MCP tool orchestration the Skill relies on.

<details>
<summary><strong>📊 First Big Mac Index (11 cities, surveyed late night 2026-10-09)</strong></summary>

| City | Big Mac | Medium fries | Total |
|---|---|---|---|
| Chongqing (Jiefangbei) | **29.0** | 14.5 | 43.5 |
| Chengdu (Chunxi Road) | 26.5 | 14.5 | 41.0 |
| Xi'an (Bell Tower) | 26.5 | 14.5 | 41.0 |
| Harbin (Central Street) | 26.5 | 14.5 | 41.0 |
| Zhengzhou (Erqi district) | 26.5 | 14.5 | 41.0 |
| Wuhan (Jianghan Road) | 26.5 | 14.0 | 40.5 |
| Beijing (Sanlitun) | 26.0 | 14.5 | 40.5 |
| Shanghai (People's Square) | 25.5 | 13.5 | 39.0 |
| Guangzhou (Tianhe) | 25.5 | 13.5 | 39.0 |
| Shenzhen (Luohu) | 25.5 | 13.5 | 39.0 |
| Changsha (Wuyi Square) | 25.5 | 13.5 | 39.0 |

Three counter-intuitive findings: ① the most expensive is Chongqing, not a tier-1 city; ② tier-1 cities are all in the cheap tier; ③ cities in the same tier price identically (Shanghai, Guangzhou, Shenzhen and Changsha match to the cent) — a clear signature of McDonald's China tiered city pricing.

</details>

## Three Design Principles

1. **One answer only**. Choice itself is a cost; leave decision fatigue to others, keep the peace of mind for yourself.
2. **Memory is an asset**. The official API only exposes the last 10 orders; McMates stores every order in a local memory bank — orders, preferences, taste clusters — so it knows you better over time.
3. **Price is knowledge**. Daily sampling of real store prices nationwide (the Big Mac Index) tells you how expensive your city ranks nationally and when to buy.

## Quick Start

**Prerequisites**: McDonald's China mainland membership (apply for an MCP Token with your phone number at [open.mcd.cn/mcp](https://open.mcd.cn/mcp)) + any MCP-capable AI client (WorkBuddy / Cherry Studio / Cursor, etc.)

1. Configure MCP (replace the token, then add to your client):

```json
{
  "mcpServers": {
    "mcd-mcp": {
      "type": "streamablehttp",
      "url": "https://mcp.mcd.cn",
      "headers": { "Authorization": "Bearer YOUR_MCP_TOKEN" }
    }
  }
}
```

2. Place this repository in your AI client's working directory and load [SKILL.md](SKILL.md)
3. Say your first sentence: "今天中午吃啥" (What's for lunch today)

## Target Users

- Office workers and students who agonize over "what to eat" every day
- People who want to save money but can't be bothered to study coupon rules
- Regular McDonald's customers who find "being remembered" considerate rather than intrusive

## Privacy & Security

- The memory bank is stored locally (`data/memory.json`); for the data-processing boundary between client and API see [Runtime, Data & Maintenance Notes](#runtime-data--maintenance-notes)
- Write operations such as claiming coupons or placing orders require your item-by-item confirmation — never executed silently
- Index sampling uses read-only endpoints only and never touches account assets

## Tech Stack

- McDonald's official MCP Server (`https://mcp.mcd.cn`); for the orchestration of the tools referenced by the instructions see [MCP_INTEGRATION.md](MCP_INTEGRATION.md)
- WorkBuddy (development and runtime environment)

## Product Case

The [product case package](docs/product/README.md) contains the PRD, an offline interactive concept prototype, an editable architecture diagram and a synthetic evaluation. Produced in collaboration with AI; it does not connect to accounts or place orders, and does not represent a launched GUI or real-world business test results.

## Contest

- Event: [McDonald's Developer Innovation Challenge](https://github.com/M-China/mcd-developer-innovation-challenge)
- Period: 2026-10-09 ~ 2026-10-25

## Runtime, Data & Maintenance Notes

This repository consists of Skill instructions executed by an AI client and JSON data. There is no standalone program, no automated sampling process, and no Python/npm installation steps. For triggers and I/O see [SKILL.md](SKILL.md); for API prerequisites, call order and failure handling see [MCP_INTEGRATION.md](MCP_INTEGRATION.md). The client must be able to call MCP and read/write the local working directory; how each client imports Skills and injects environment variables may differ.

[mcp-config.example.json](mcp-config.example.json) uses the `${MCD_MCP_TOKEN}` placeholder, which only takes effect if the client supports environment-variable expansion; otherwise inject it securely in the client's private config. Never commit a real token to the repository. Historical snapshots live in `data/snapshots/` — they are dated store samples and do not represent current prices or all stores nationwide.

`data/memory.json` stores orders, ratings, preferences and frequently used stores; before personal use, review the existing content and keep a backup, and do not push personal running copies back to the public repository. "Local memory" refers to where the JSON file is stored; the AI client may send the content it reads to the model provider, and the official API also processes the data a request needs — this must not be read as the whole workflow being offline. Do not pass the full memory bank to search or unrelated endpoints; when deletion is needed, the user decides what to back up and which records to clear — the "append-only" rule must not stand in the way of managing personal data.

Maintenance verification: check that the tool names in the Skill match the capabilities actually exposed by the connected service, verify that JSON parses and relative links resolve; first use a non-consuming read-only flow to check stores, menus, price units and failure prompts, then let the user decide whether to authorize write operations. The repository has no automated test scripts. This documentation review did not connect to an account or verify the live API; historical development records do not represent current service availability.

## License

[MIT](LICENSE) © zhuxian518
