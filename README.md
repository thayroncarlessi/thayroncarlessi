# Thayron Carlessi

`financial infrastructure` · `automation` · `AI systems`

I started writing Visual Basic at 13 and later kept IRC networks in order as an IRCOp. I never really stopped building systems; the systems just became more consequential.

Today I work where software, structured finance, security and operations meet.

```text
origin   visual-basic / irc / self-hosted systems
current  typescript / python / postgres / tailscale / gemini
focus    securitization / structured credit / private automation
rule     automate the repetitive; audit the consequential
```

## Open source

### [finmath-br](https://github.com/thayroncarlessi/finmath-br)

[![CI](https://github.com/thayroncarlessi/finmath-br/actions/workflows/ci.yml/badge.svg)](https://github.com/thayroncarlessi/finmath-br/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f.svg)](https://github.com/thayroncarlessi/finmath-br/blob/main/LICENSE)

A typed Python toolkit for deterministic Brazilian financial math: B3 business
days, Business/252, DI/CDI accumulation, dated cash-flow pricing, duration,
convexity and yield solving. The implementation is source-referenced, tested
across Python 3.11-3.14 and deliberately keeps market data outside the math core.

## Systems in progress

### Vantti OS

An operational cockpit for financial structuring: pipeline, companies, documents, decisions, calendars and AI-assisted workflows.

```text
┌─────────────────────────────────────────────────────────────┐
│                         Vantti OS                           │
├──────────────┬──────────────┬──────────────┬────────────────┤
│  Operations  │  Documents   │  Decisions   │  Intelligence  │
└──────┬───────┴──────┬───────┴──────┬───────┴───────┬────────┘
       │              │              │               │
   Next.js        PostgreSQL    Google Workspace   Gemini
       └──────────────┴──────────────┴───────────────┘
                              │
                        Annie / Telegram
```

### Annie

A personal agent that already connects Telegram, Gemini, Google Calendar and scheduled briefings. The current version runs locally on macOS and is designed to move cleanly to Linux when uptime becomes the constraint.

### Reproducible workstation

A private macOS/Linux bootstrap built around Homebrew, chezmoi, mise and explicit runtime versions. A new machine should be a restore operation, not an archaeology project.

## Engineering stance

- Security keys over SMS.
- Private networks over exposed administrative surfaces.
- Boring primitives over accidental complexity.
- Explicit audit trails over silent automation.
- Portable environments over snowflake laptops.
- Human approval wherever software can create financial or legal consequences.

## Working stack

| Layer | Tools |
|---|---|
| Product | TypeScript, React, Next.js |
| Services | Python, FastAPI, Node.js |
| Data | PostgreSQL, SQLite |
| AI | Gemini API, retrieval pipelines, structured extraction |
| Infrastructure | Linux, macOS, Tailscale, Cloudflare, PM2, launchd |
| Tooling | GitHub Actions, uv, mise, chezmoi, Bitwarden, YubiKey |

## Current direction

Building software that turns fragmented financial operations into explicit data, controlled workflows and decisions that can be traced back to their source.

[Vantti on GitHub](https://github.com/vantti-finance)
