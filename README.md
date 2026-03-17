# OpenClaw — A Multi-Agent Production System Built on Claude

> 4 specialized AI agents collaborating 24/7 through Claude Code, Claude API, and structured A2A protocols.
> Built by [Keyang](https://github.com/Kosmoray) in Chengdu, China.

## What is OpenClaw?

OpenClaw is a production-grade multi-agent system where 4 AI agents ("Lobsters") work together to run a one-person company. Each agent has its own personality, responsibilities, tools, and workflows — all powered by Claude.

```
🐉 Kiryu (Architect)  — Product development, code review, system design  [Claude Opus]
🌟 Ichiban (Manager)   — Content creation, social media, daily ops       [Claude Sonnet]
🐺 Majima (Hunter)     — Business opportunities, market research, MVPs   [Claude Sonnet]
👠 Seong-hui (Secretary)— Admin, health reminders, governance, monitoring [Claude Haiku]
```

## System Architecture

```
                    ┌─────────────────────────────┐
                    │     Human (Owner/CEO)        │
                    │   Feishu ← → Decision Only   │
                    └──────────┬──────────────────┘
                               │
                    ┌──────────▼──────────────────┐
                    │    OpenClaw Gateway          │
                    │    A2A Protocol Engine        │
                    │    Heartbeat Scheduler        │
                    └──┬────┬────┬────┬───────────┘
                       │    │    │    │
                 ┌─────▼┐ ┌▼────▼┐ ┌▼─────┐ ┌──────▼┐
                 │Kiryu │ │Ichiban│ │Majima│ │Seong  │
                 │Opus  │ │Sonnet │ │Sonnet│ │-hui   │
                 │      │ │       │ │      │ │Haiku  │
                 └──┬───┘ └──┬────┘ └──┬───┘ └──┬────┘
                    │        │         │         │
              ┌─────▼────────▼─────────▼─────────▼────┐
              │         Shared Knowledge Hub           │
              │   workflows/ │ SKILL_REGISTRY │ A2A    │
              └────────────────────────────────────────┘
```

## Key Features

### 1. Agent-to-Agent Protocol
Structured task cards with confirmation → execution → completion flow. Max 3 ping-pong rounds before escalation. No free-form chatting — only structured handoffs.

```markdown
@Kiryu [TASK]
taskId: T20260315-001
from: Ichiban
to: Kiryu
goal: Fix SSE streaming in session API
input: User reports connection drops after 30s
done_when: Streaming stable for 5+ minutes
deadline: 30m
reply_to: Ichiban
```

### 2. Overnight Farm (Autonomous Night Operations)
While the owner sleeps, agents work autonomously:
- 21:30 — Hunter scans App Store/Reddit for product opportunities
- 22:00 — Manager scans AI/crypto/tech news, generates topic recommendations
- 23:00 — System syncs all knowledge bases
- 09:00 — Secretary delivers morning briefing via Feishu

The owner wakes up, reads the briefing, and replies with one line: "Write topic #1" or "Build that app."

### 3. Workflow Engine
Each agent has documented, repeatable workflows:

| Workflow | Agent | What it does |
|----------|-------|-------------|
| Content Production | Manager | 8-step pipeline: signal scan → topic pick → draft → review → publish → retrospective |
| Content Blast | Manager | 1 topic → 7 deliverables across 4 platforms (WeChat, XHS, Douyin, Twitter) |
| Wild Hunt | Hunter | AI-autonomous product discovery → build → ship → 72h revenue check → kill or keep |
| Overnight Farm | All | Autonomous overnight operations with morning briefing |

### 4. Skill Registry
A capability marketplace — every agent's skills are documented with inputs, outputs, and cross-agent collaboration points.

### 5. Context Guards & Token Optimization
Each agent has explicit context budgets (what to load on startup) and tool permissions (what they can/cannot touch), preventing token waste and unauthorized actions.

### 6. Dashboard & Monitoring
```
═══════════════════════════════════════════════
  真岛建設公司 · Agent Dashboard
  2026-03-17 12:00:29
═══════════════════════════════════════════════

  🐉 Kiryu    (main)      ● Online   Model: opus
  🌟 Ichiban  (butler)    ● Online   Model: sonnet
  🐺 Majima   (hunter)    ● Online   Model: sonnet
  👠 Seong-hui(secretary) ● Online   Model: haiku

  Overnight Farm: 4/4 completed
  Errors: 0
═══════════════════════════════════════════════
```

## Products Built with This System

### Peer Advisory Board (私董会)
An AI-powered deep dialogue experience with 9 distinct characters who challenge users' cognitive blind spots.
- **Stack**: Next.js 14 + TypeScript + Supabase + Claude API + Stripe
- **Architecture**: Ensemble mode — single API call drives multi-character dialogue
- **Key innovation**: Dynamic scoring system that adapts questioning intensity based on user's emotional state

### AI Butler Service
B2B consulting service helping small businesses integrate Claude into their workflows. Already serving paying clients with per-project and monthly retainer models.

### Content Matrix
Investment research content operation across WeChat Official Account, Xiaohongshu, Douyin, and Twitter/X.

## Claude Products Used

- **Claude Code** — Primary development environment for all agents
- **Claude API** — Powers the Peer Advisory Board product (server-side)
- **Claude.ai** — Strategic thinking and research
- **Model lineup**: Opus (architect), Sonnet (operations), Haiku (admin)

## Design Philosophy

Inspired by:
- **Austin Lau** (Anthropic Growth) — Skill-based workflows + experiment memory
- **张三** (OPC Pioneer) — "Loan system" where AI must earn back its costs before getting more resources
- **Like a Dragon (Yakuza)** — Each agent is named after a character from the game series, with matching personalities

## About the Builder

Based in Chengdu, China. Background in communications & media studies, with 10 years of Fortune 500 corporate experience (PetroChina, China Taiping) spanning executive management, marketing, and investment research. Serial entrepreneur. Active in local AI builder communities. Believes the future of work is one human + multiple AI agents, each doing what they do best.

---

*Built with Claude. Orchestrated by Claude Code. Powered by Anthropic.*
