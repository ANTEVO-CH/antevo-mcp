<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-mcp-dark.png">
  <img alt="Antevo MCP: nine servers, nothing to install. You ask: has anyone filed anything close to Tirano Pay? Antevo answers: no near marks found, and no Swiss company under the name." src="assets/cover-mcp-light.png" width="100%">
</picture>

# Antevo MCP: nine remote MCP servers for markets, market stress, company strategy, research desks, trademarks, the Swiss company register, wealth and mandates

**Antevo's connections, for any assistant that speaks MCP.** The 07:00 Brief, the Executive Brief and its dated archive, the weekly Tremor index, a daily business board for company strategy, the trademark registers (Swiss, EU, UK, US and 50+ more), the public record on a Swiss company from the commercial register (Zefix) and the gazette (SHAB/FOSC), written answers from Antevo's research desks, your own household and your firm's client book — nine remote servers over Streamable HTTP. Five need no account. There is nothing to download and nothing to run.

[![validate](https://github.com/ANTEVO-CH/antevo-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/ANTEVO-CH/antevo-mcp/actions/workflows/validate.yml)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-ch.antevo-252c28?labelColor=9b7936)](https://registry.modelcontextprotocol.io/v0/servers?search=ch.antevo)
[![Transport](https://img.shields.io/badge/transport-Streamable%20HTTP-252c28?labelColor=9b7936)](#the-servers)
[![npm](https://img.shields.io/npm/v/@antevo/cli?label=%40antevo%2Fcli&color=252c28&labelColor=9b7936)](https://www.npmjs.com/package/@antevo/cli)
[![License: MIT](https://img.shields.io/badge/license-MIT-252c28?labelColor=9b7936)](LICENSE)

### Why Antevo

- **A named desk, not a web search.** Answers come from Antevo's published Executive Brief, the trademark registers themselves, and — when you sign in — your own record, with the date on every read.
- **Public where it can be, permissioned where it matters.** The 07:00 Brief, Executive, Tremor Watch, Strategy Radar and trademark screening reach no personal data. Wealth, Mandates, Companies, Research and Trademark's signed-in tools use OAuth 2.1 with PKCE.
- **Intelligence, not advice.** Nothing here places a trade or moves money.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/engines-dark.png">
  <img alt="Nine Antevo engines, five without an account: The 07:00 Brief, Executive Brief, Tremor Watch, Strategy Radar and Trademark screening are free; Companies and Research need any Antevo account; Wealth needs your account; Mandates is by arrangement. Each is a remote MCP server with its address." src="assets/engines-light.png" width="100%">
</picture>

## Table of Contents

- [The servers](#the-servers)
- [The 07:00 Brief: make it automatic](#the-0700-brief-make-it-automatic)
- [Install in your client](#install-in-your-client)
- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [What this repository is](#what-this-repository-is)
- [Registry](#registry)
- [FAQ](#faq)
- [Privacy and support](#privacy-and-support)
- [Security](#security)
- [Credits](#credits)
- [License](#license)

## The servers

| | Server | Address | Access | Tools |
|:--|:--|:--|:--|--:|
| **0.** | **The 07:00 Brief** — your agent knows the markets by 07:00, every day: the daily brief, Market Map, Big Picture, Three Minute Brief, Risk Radar and sector notes | `https://api.antevo.ch/mcp/0700/mcp` | Public | 4 |
| **I.** | **Executive** — the daily editorial read, risk radar, forward calendar, dated archive, desk reads, world-events map, macro-economic history, IMF and OECD forecasts | `https://api.antevo.ch/mcp/executive/mcp` | Public | 18 |
| **II.** | **Trademark** — screen a name or a whole shortlist across 50+ registers, Swiss, EU, UK and US included, with the companies and domains already registered under each name; read a holder's filing pattern; check an opposition window | `https://trademark.antevo.ch/mcp` | Public screening (5 tools); sign-in for the rest | 16 |
| **III.** | **Wealth** — your household: holdings, allocation, risk, real assets, liabilities, goals, documents, a one-page map of where your wealth sits and, on Wealth+, succession readiness | `https://api.antevo.ch/mcp/wealth/mcp` | Your account | 41 |
| **IV.** | **Mandates** — your firm's client book: clients, reviews, meeting briefs, goals, documents, succession | `https://api.antevo.ch/mcp/mandates/mcp` | By arrangement | 24 |
| **V.** | **Tremor Watch** — how many of 753 market relationships stopped behaving this week: the Antevo Tremor Index against a normal Friday, its seven families, the new breaks, any week's pairs and every reading since 1997 | `https://api.antevo.ch/mcp/tremor/mcp` | Public | 4 |
| **VI.** | **Companies** — the public record on a Swiss company: the commercial register (Zefix), the gazette's dated changes (SHAB/FOSC), the group structure and sanctions-list checks, every line with its source and date, and a watch for changes. Supports a KYC file; not a KYC check | `https://api.antevo.ch/mcp/companies/mcp` | Any Antevo account | 4 |
| **VII.** | **Strategy Radar** — what changed today for your company's strategy: a daily business board of risks and opportunities across trade, regulation, supply, shipping, energy, demand, currencies, funding, labour, technology, cyber, geopolitics and climate, each with two or three possible responses; five setup questions stay in your assistant, which does the matching | `https://api.antevo.ch/mcp/strategy/mcp` | Public | 2 |
| **VIII.** | **Research** — put a question to one of eighteen Antevo research desks (economy, geopolitics, shipping, real estate, strategy, commodities, markets, technology, digital assets, health, rates, mortgages, equities, technical, ETFs, results, the Swiss market, private markets) and get the desk's written answer, every fact dated. Research, not advice | `https://api.antevo.ch/mcp/research/mcp` | Any Antevo account | 1 |

Tool counts are read live from each server's `tools/list` (Companies lists its tools after sign-in). Wealth reads your whole book, and can record holdings you already own — only after you confirm. It never trades, moves money or deletes anything. Mandates can also change records in your own firm's book and asks for confirmation before anything irreversible.

## The 07:00 Brief: make it automatic

**Your agent knows the markets by 07:00, every day. We read them so you don't have to.**

In Claude, add a Scheduled task; in ChatGPT, a Task. Set it for 07:05 every morning and paste a prompt. Your agent has read the markets before you have.

| When | Prompt |
|:--|:--|
| Every day, 07:05 | "Read today's 07:00 Brief and tell me the three things that matter today, and what to watch." |
| Every day, 07:05, with Antevo Wealth | "Read today's 07:00 Brief and tell me the three things that matter today, and what they mean for my holdings." |
| Every Monday, 07:05 | "From The 07:00 Brief's Risk Radar, tell me which risks are rising this week and what to watch." |

The brief is out around 07:00 Zurich time; in Asia, pick a time after 14:00 Singapore time. **Prefer email?** Get the brief in your inbox each morning: [antevo.ch/executive](https://antevo.ch/executive)

## Install in your client

| Client | How |
|:--|:--|
| **Claude** — Code, Desktop, claude.ai | `/plugin marketplace add ANTEVO-CH/plugins`, then `/plugin install antevo-executive@antevo` — each connection with its skills. See [ANTEVO-CH/plugins](https://github.com/ANTEVO-CH/plugins). |
| **Claude** — directory | One click: [The 07:00 Brief](https://claude.ai/directory/the-0700-brief), [Executive](https://claude.ai/directory/antevo-executive-brief), [Tremor Watch](https://claude.ai/directory/antevo-tremor-watch), [Wealth](https://claude.ai/directory/antevo-wealth). |
| **ChatGPT** — app directory | One click: [Executive](https://chatgpt.com/plugins/plugin_asdk_app_6a989bd098e88191a192cc83b62f186f), [Tremor Watch](https://chatgpt.com/plugins/plugin_asdk_app_6ae1fec5a3f48191a318e2379b27c912), [Trademark](https://chatgpt.com/plugins/plugin_asdk_app_6a98fcb63084819195151bf071f8aa5c), [Wealth](https://chatgpt.com/plugins/plugin_asdk_app_6a9906f1027081918108471ed671995b). Step by step: [antevo.ch/mcp/chatgpt](https://antevo.ch/mcp/chatgpt/). |
| **Cursor** | One click on [antevo.ch/mcp](https://antevo.ch/mcp/#connections), the `mcp.json` in [INSTALL.md](INSTALL.md#cursor), or a plugin from [`plugins/`](plugins) — nine plugins, take only what you need. |
| **VS Code** | One click from [INSTALL.md](INSTALL.md). |
| **Gemini CLI** | `gemini extensions install https://github.com/ANTEVO-CH/antevo-mcp` |
| **Kiro** | Powers → Add Custom Power → import from GitHub: [`powers/`](powers) has all nine; Wealth, Mandates, Companies and Research ask you to sign in on first use. |
| **Windsurf, Zed, Goose, any MCP client** | Paste an address from [the servers](#the-servers) as a remote Streamable HTTP server. |
| **A terminal** | `npx @antevo/cli brief` — see [ANTEVO-CH/cli](https://github.com/ANTEVO-CH/cli). |

## Quick Start

```text
What do I need to know about markets today?                              → The 07:00 Brief
What happened in markets today, and what does the desk make of it?     → Executive
What could go wrong from here — and what would settle it?               → Executive
Are markets under strain this week — which relationships are breaking?  → Tremor Watch
What changed today for my company's strategy?                          → Strategy Radar
Has anyone filed anything close to "Novara"?                             → Trademark
Where am I concentrated?                                                 → Wealth, after sign-in
Which clients are due a review this month?                               → Mandates, after sign-in
What has changed at this Swiss company since January?                    → Companies, after sign-in
What does the rates desk make of the next SNB decision?                  → Research, after sign-in
```

## Authentication

- **The 07:00 Brief, Executive, Tremor Watch, Strategy Radar and Trademark screening** need no token. They are rate-limited per client and hold no personal data.
- **Trademark's other eleven tools** — the watchlist and its conflicts, deadlines, filing activity in a class, a holder's whole book, filer follows, investigations and the credit balance — sign in over OAuth 2.1 with PKCE and Dynamic Client Registration on the same address; calling one starts it.
- **Wealth and Mandates** use OAuth 2.1 with PKCE and Dynamic Client Registration. Discovery is open — `initialize`, `tools/list` and `ping` answer without a token, so a client can inspect the surface before anyone signs in. Any `tools/call` without a token answers `401` with an RFC 9728 `WWW-Authenticate` challenge, and a compliant client completes sign-in on its own.
- **Companies** uses OAuth 2.1 with PKCE and Dynamic Client Registration on the same authorization server as Wealth. Discovery is open in the same way — `initialize`, `tools/list` and `ping` answer without a token — and any `tools/call` without one answers `401`. Finding a company is free; opening a file uses the account's credits, and a deep file starts only after the user agrees to its price.
- **Research** signs in the same way, on the same authorization server, with any Antevo account, and its discovery is open in the same way. Each `ask_desk` call writes a fresh answer, which can take a minute or two; the same question within a day comes back at once.
- Your assistant receives a scoped, short-lived token — never your password — and your account's own permissions apply.

## What this repository is

Connection metadata, and nothing else. There is no application code, no data and no business logic here — the servers are hosted by Antevo and are not open source.

| Path | What it is |
|:--|:--|
| [`registry/*/server.json`](registry) | Mirrors of the published [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ch.antevo) entries |
| [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json) | The nine plugins, for the Cursor marketplace |
| [`plugins/*/`](plugins) | Each plugin's `.cursor-plugin/plugin.json`, `mcp.json`, README and logo |
| [`powers/*/`](powers) | Kiro powers in the [Agent Plugins](https://agent-plugins.org) format: `plugin.json`, `mcp.json` and a README each, for all nine servers |
| [`gemini-extension.json`](gemini-extension.json) | Makes this repository a Gemini CLI extension |
| [`INSTALL.md`](INSTALL.md) | One-click install links for Cursor and VS Code |

CI runs on every push: every JSON file parses, Cursor's own [plugin-template validator](https://github.com/cursor/plugin-template) passes, each `powers/*/` manifest validates against the published Agent Plugins schemas, and each `registry/*/server.json` still matches what is published.

## Registry

All nine servers are listed and active in the official MCP Registry under the `ch.antevo` namespace, verified on the `antevo.ch` domain:

`ch.antevo/0700-brief` · `ch.antevo/executive` · `ch.antevo/trademark` · `ch.antevo/wealth` · `ch.antevo/mandates` · `ch.antevo/tremor-watch` · `ch.antevo/companies` · `ch.antevo/strategy-radar` · `ch.antevo/research`

## FAQ

### Do I need an account?

Not for The 07:00 Brief, Executive, Tremor Watch, Strategy Radar or trademark screening. Wealth needs an [Antevo Wealth](https://antevo.ch/wealth) account; Mandates needs a firm account, [by arrangement](https://antevo.ch/mandate). Companies and Research work with any Antevo account: [antevo.ch/mcp/companies](https://antevo.ch/mcp/companies/), [antevo.ch/research](https://antevo.ch/research/).

### Why is Trademark on a different host?

It runs as a separate service at `trademark.antevo.ch`. It speaks Streamable HTTP only.

### What does my assistant receive?

The information a server returns to your question. Your chosen AI service handles it under its own terms.

### Does Antevo give investment advice?

No. It is editorial market intelligence, public-register data and a reading of your own record. Technical signals say how indicators lean, never buy or sell.

### Who runs Antevo?

Antevo ([antevo.ch](https://antevo.ch)) is operated by VestAI LTD, registered in Limassol, Cyprus, with an operating office in Zürich. It serves clients in Switzerland, and Antevo Wealth is Swiss-hosted: records and documents are held in Switzerland.

### Is there a website as well as the servers?

Yes. The free trademark name check also runs on the web, with no account, at [antevo.ch/trademark](https://antevo.ch/trademark/). The 07:00 Brief is described at [0700.io](https://0700.io), the Executive Brief at [antevo.ch/executive](https://antevo.ch/executive/) and the Tremor index at [antevo.ch/tremor-watch](https://antevo.ch/tremor-watch/), with its data open as JSON.

## Privacy and support

- Privacy policy: <https://antevo.ch/policies/privacy-policy>
- Support: [contact@antevo.ch](mailto:contact@antevo.ch)

## Security

Report a vulnerability privately to **contact@antevo.ch** — see [SECURITY.md](SECURITY.md).

## Credits

- **[God's Eye View](https://godseyeview.ai/)** by Bilawal Sidhu and Halfpixel ([github.com/bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view), MIT). Three things in Antevo come from it:
  - the map you can move around inside the chat, which the Executive Brief connector draws beside `get_world_events`, built after seeing how God's Eye View draws its globe there;
  - our flight feed from [adsb.lol](https://adsb.lol), found through its `DATA_SOURCES.md`;
  - the GPS-interference reading in our briefs, which follows its GNSS-integrity method, with the grid and score after [GPSJAM](https://gpsjam.org).

  No code of theirs is copied. God's Eye View is not made by Antevo and does not endorse it.
- **Satellite pictures**: contain modified Copernicus Sentinel data, credited on every picture.
- **Base map**: [Natural Earth](https://www.naturalearthdata.com).

## License

The contents of this repository are MIT licensed — see [LICENSE](LICENSE) and [NOTICE](NOTICE). The Antevo services these files point at, and the Claude plugins and skills in [ANTEVO-CH/plugins](https://github.com/ANTEVO-CH/plugins), are not covered.

---

<p align="center">
  <b>Antevo</b> · serves Switzerland, Swiss-hosted · operated by VestAI LTD, Cyprus · <a href="https://antevo.ch">antevo.ch</a> · <a href="https://antevo.ch/mcp">Connect</a> · <a href="mailto:contact@antevo.ch">contact@antevo.ch</a><br>
  <sub>Intelligence, not advice.</sub>
</p>
