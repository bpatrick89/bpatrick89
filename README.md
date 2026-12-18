# Patrick B.

**B2B key account manager by profession. Builder of production AI systems in my own time.**

I design and run multi-agent systems where several LLMs work as one team, under rules, tests and human approval. I work with customers every day, so I build for people who have no time for tools that don't work.

Everything here is private work, built on my own hardware and accounts. Based in Vienna, Austria.

---

## What I bring

| Area | What you get |
|---|---|
| **Domain** | B2B sales and key account management in technical wholesale: I know how offers, orders, complaints and field sales actually run |
| **Engineering** | Agent orchestration, serverless backends, data pipelines, test automation |
| **Delivery** | From a real problem to a running system, in small tested steps, at zero running cost wherever possible |

## Selected work

### Multi-agent orchestration platform
Several LLMs (Claude, GPT, Gemini, local models) coordinated as one team.

**Open source part: [agent-guardrails](https://github.com/bpatrick89/agent-guardrails)** contains the watchdog, the cost caps and the signed release gate, with tests.

- **Shared state:** a Git repository as long-term memory and a D1 database as working memory
- **Custom MCP server:** agents read the current situation and project status and post contributions, instead of issuing orders to each other
- **Guard-railed code agent:** works on its own branch only; GitHub webhooks feed push and check status back; nothing reaches production without human approval
- **Watchdog:** monitors leases, heartbeats and daily cost, and raises alerts
- **Quality:** worker test suite with several hundred automated checks against a SQLite stand-in, run on every push

### Lieblings-Heuriger: location finder with a research pipeline
A public finder for Austrian wine taverns in and around Vienna.

- Cloudflare Workers and D1, server-rendered, no framework
- Research bots: fetch sources, build candidates, detect duplicates, pass an approval gate before publishing
- Design lock by fingerprint: a deploy aborts if design files change without sign-off

## Stack

| Area | Tools |
|---|---|
| Runtime and hosting | Cloudflare Workers, Wrangler, Vercel, Node.js |
| Data | D1, SQLite, Supabase (Postgres) |
| Languages | JavaScript (ESM), TypeScript, Python, SQL |
| Frameworks | Next.js |
| AI | Claude, GPT / Codex, Gemini, Gemma (local), Model Context Protocol |
| Automation and CI | GitHub Actions, GitHub webhooks, node:test |

## How I work

- Small steps, one commit per step
- Tests before production, human approval before go-live
- AI-assisted development as a method, not a shortcut: I own the architecture, the rules and the result

---

**Deutsch:** Im Beruf Key Account Manager im technischen B2B-Großhandel, privat Entwickler von KI-Systemen. Ich baue Multi-Agent-Systeme, in denen mehrere KIs unter festen Regeln, Tests und menschlicher Freigabe zusammenarbeiten, dazu serverlose Web-Apps auf Cloudflare. Alle Projekte sind privat, auf eigener Hardware und eigenen Konten.

*Most repositories are private. Selected parts will be opened step by step.*
