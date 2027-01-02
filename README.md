# NextCore

[Tiếng Việt](README.vi.md)

NextCore is software built and operated with AI agents: a live booking platform, a multi-profile browser that runs a fleet of coding agents across machines, browser extensions, and the open tools that came out of that work.

## Products

| Product | What it is | Link |
|---|---|---|
| **HomestayNextCore** | Booking platform for reviewed stays in Đà Lạt, Phan Thiết and Nha Trang: live room availability, direct messages to hosts | [homestaynextcore.org](https://homestaynextcore.org) |
| **NextCore Browser** | Isolated browser profiles (own Chromium data, proxy or VPN, stable fingerprint) plus AI agents and developer tools, for Windows, macOS and Linux. Commercial, closed source | [Download](https://github.com/kennetvn/nextcore-browser-releases/releases/latest) · [Docs](https://docs.nextcoreops.com) |
| **NextCore Agent** | Self-hosted conversation CRM: web chat, an agent that answers from your rules, product table and documents, and hands over to a person when unsure | [agent.nextcoreops.com](https://agent.nextcoreops.com) · [Source](https://github.com/kennetvn/nextcore-agent-public) |
| **NextCore Capture** | Screenshot and screen recording in one shortcut; no account, no telemetry. MIT | [Source](https://github.com/kennetvn/nextcore-capture) |
| **nextcore-skills** | Skills and zero-dependency checks for AI coding agents (Claude Code plugin marketplace), learned on the live products | [Source](https://github.com/kennetvn/nextcore-skills) |

Website: [nextcoreops.com](https://nextcoreops.com)

## Inside NextCore Browser

- **NEXTCORE TERMINAL**: Claude Code, Codex, Gemini CLI and Antigravity tabs from every machine on one screen.
- **NextCore Command**: assigns GitHub issues to agents, locks files, and accepts work on evidence (commit, CI, measurements).
- **NextCore Kernel**: operating decisions, such as which model a task needs by risk.
- **NextCore E2E** and **NEXTCORE DESIGN**: test pages on signed-in profiles; design screens before writing code.
- **Local API, CDP and MCP** on `127.0.0.1` for Playwright, Puppeteer and agents.

## Size of the codebase

Counted by CI once a day from git-tracked files: the web app, the browser extensions and NextCore Browser.

<p align="center"><img src="size.svg" alt="NextCore code size: files, lines and COCOMO estimate" width="820"></p>

- Non-blank lines only. Plans, build output, minified bundles and files over 1.5 MB are excluded.
- COCOMO is an order-of-magnitude estimate of rebuild effort, not a valuation.
- Raw numbers: [quy-mo.json](quy-mo.json).

This repository is overwritten by CI; it keeps no history.
