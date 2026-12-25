# InnoNestX

**Innovation Nest for Excellence** — practical, elegant, open-source tools for real work.

[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](https://github.com/InnoNestX/.github/blob/main/LICENSE)
[![Follow](https://img.shields.io/github/followers/XuXuClassMate?style=flat-square&label=Follow)](https://github.com/XuXuClassMate)
[![Sponsor](https://img.shields.io/badge/Sponsor-♥-ff69b4?style=flat-square)](https://github.com/sponsors/InnoNestX)
[![Discussions](https://img.shields.io/badge/Discussions-Welcome-blue?style=flat-square)](https://github.com/InnoNestX/.github/discussions)

<p align="center">
  <a href="#about">About</a> ·
  <a href="#projects">Projects</a> ·
  <a href="#contribute">Contribute</a> ·
  <a href="#support">Support</a>
</p>

---

## About

**InnoNestX** builds open-source tools that stay useful in production — multi-agent AI workflows, private AI on your own hardware, production inspection and QA automation, APIs and dashboards for developers, self-hosted market briefings, private web mail, and trading helpers.

We care about:

- **Practical first** — solve real problems, not chase trends
- **Clear UX** — tools should be easy to run, configure, and trust
- **Open collaboration** — permissive licenses, contribution-friendly
- **Ship continuously** — docs, demos, and release discipline

### What we build

| Area | Examples |
|------|----------|
| AI agents & workflows | Relay — skills, MCP server and scoring gate for multi-agent dev + test |
| Local AI | NestGate (private ChatGPT on a Mac), BoostPlugins (inference-time boosts for any LLM) |
| Quality & monitoring | Lookout — scheduled inspection, i18n and API checks; Test Case Generator — test cases from PRDs |
| Developer tools | Open Stats Gateway — Docker Hub stats API, badges, embed cards |
| Communications | Custom Mail — web compose UI on Cloudflare Workers + Brevo |
| Market intelligence | Scheduled briefings on Cloudflare Workers (GlobalPulse) |
| Trading support | Technical analysis & risk helpers for OpenClaw |

---

## Projects

| Project | What it does | Links |
|---------|--------------|-------|
| **[Relay](https://github.com/InnoNestX/Relay)** | Model-agnostic workflow for running a team of AI assistants across development and testing: 25 bilingual skills, an MCP server and CLI, and a scoring gate every delivery must pass. Claude Code, Cursor, ChatGPT, Gemini, Docker, ClawHub | [Docs](https://innonestx.github.io/Relay/) · [Docker](https://hub.docker.com/r/xuxuclassmate/relay) · [Repo](https://github.com/InnoNestX/Relay) |
| **[NestGate](https://github.com/InnoNestX/NestGate)** | Private ChatGPT on your own Mac: LM Studio + Open WebUI, with optional remote access through Cloudflare Tunnel. One command line, no Docker | [Docs](https://github.com/InnoNestX/NestGate#readme) · [Repo](https://github.com/InnoNestX/NestGate) |
| **[BoostPlugins](https://github.com/InnoNestX/BoostPlugins)** | Inference-time plugins that help small models with math, code and instruction-following. Works with any OpenAI-compatible LLM, no fine-tuning, pure Python standard library | [Docs](https://github.com/InnoNestX/BoostPlugins#readme) · [Repo](https://github.com/InnoNestX/BoostPlugins) |
| **[Lookout](https://github.com/InnoNestX/lookout)** | Scheduled production inspection, i18n audit and API checks on Playwright. Self-contained reports, plus alerts to Telegram, Slack and Lark | [Demo](https://demo-website-1ku.pages.dev) · [Docs](https://github.com/InnoNestX/lookout#readme) · [Repo](https://github.com/InnoNestX/lookout) |
| **[Custom Mail](https://github.com/InnoNestX/Custom-Mail)** | Private web mail console on Cloudflare Workers. Markdown compose, attachments, preview, send history — outbound via Brevo | [Demo](https://mail.xuxuclassmate.com) · [Docs](https://innonestx.github.io/Custom-Mail/) · [Repo](https://github.com/InnoNestX/Custom-Mail) |
| **[Open Stats Gateway](https://github.com/InnoNestX/open-stats-gateway)** | REST API gateway for Docker Hub (formerly Docker Hub Pull Counter): user pull totals, SVG stats cards, Shields badges, user compare, pull history, OpenAPI docs, live API console | [Demo](https://open.xuxuclassmate.com) · [Docs](https://open.xuxuclassmate.com/docs.html) · [Repo](https://github.com/InnoNestX/open-stats-gateway) |
| **[GlobalPulse](https://github.com/InnoNestX/GlobalPulse)** | Self-hosted market briefing bot on Cloudflare Workers. A-share / US stock / crypto / hotspot digests → Feishu, WeChat, Telegram, Email (plus Discord / Slack) | [Docs](https://innonestx.github.io/GlobalPulse/) · [Repo](https://github.com/InnoNestX/GlobalPulse) |
| **[Trading Assistant](https://github.com/InnoNestX/trading-assistant)** | OpenClaw trading decision helper: support/resistance, multi-indicator signals, position sizing, stop-loss / take-profit, risk monitoring | [Docs](https://innonestx.github.io/trading-assistant/) · [Repo](https://github.com/InnoNestX/trading-assistant) |
| **[Test Case Generator](https://github.com/InnoNestX/testcase-generator)** | Turn PRDs and multimodal inputs (PDF, Word, images, video) into structured test cases. Export Excel, Markdown, XMind. Docker / npm / OpenClaw | [Docs](https://innonestx.github.io/testcase-generator/) · [Repo](https://github.com/InnoNestX/testcase-generator) |

---

## Contribute

Contributions of all kinds are welcome — code, docs, testing, design, and feedback.

1. Browse a project that interests you
2. Read its README / docs
3. Open or claim an issue (`good first issue` / `help wanted` when available)
4. Fork, branch, and open a pull request
5. Join [Discussions](https://github.com/InnoNestX/.github/discussions) for ideas and questions

Per-project issues and PRs live in each repository. Org-wide conversation stays in [.github Discussions](https://github.com/InnoNestX/.github/discussions).

**Contact:** [mail@xuxuclassmate.com](mailto:mail@xuxuclassmate.com) · [@XuXuClassMate](https://github.com/XuXuClassMate)

---

## Support

If these projects help you:

- **[GitHub Sponsors](https://github.com/sponsors/InnoNestX)** — ongoing support
- **[Buy Me a Coffee](https://www.buymeacoffee.com/xuxuclassmate)** — one-time tip
- Star repos, share them, or open issues with real usage feedback

---

## License

Unless a repository says otherwise, InnoNestX projects are released under the [MIT License](https://github.com/InnoNestX/.github/blob/main/LICENSE). NestGate and BoostPlugins use Apache-2.0.

<p align="center">
  <sub>
    © 2026 InnoNestX ·
    <a href="https://github.com/InnoNestX">Organization</a> ·
    <a href="https://github.com/InnoNestX/.github/discussions">Discussions</a> ·
    <a href="https://www.xuxuclassmate.com">xuxuclassmate.com</a>
  </sub>
</p>
