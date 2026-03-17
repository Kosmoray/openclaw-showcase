# Overnight Farm — AI Works While You Sleep

## Concept

Inspired by 张三's "QQ Farm" model: plant seeds before bed, harvest in the morning.

## How It Works

```
21:00  Secretary sends "goodnight" notification
21:30  Overnight Farm starts automatically (cron)

       ┌─────────────────────────────────────┐
       │  Phase 1: Hunter Signal Scan        │
       │  - App Store paid app reviews       │
       │  - Reddit "looking for X" posts     │
       │  - Product Hunt new launches        │
       │  → Output: hunt-signals.md          │
       ├─────────────────────────────────────┤
       │  Phase 2: Manager Intel Scan        │
       │  - AI industry news                 │
       │  - Crypto/finance signals           │
       │  - Chinese internet trends          │
       │  → Output: daily-intel-scan.md      │
       ├─────────────────────────────────────┤
       │  Phase 3: Manager Topic Picks       │
       │  - Filter intel into 3-5 topics     │
       │  - Score: timeliness/audience/diff   │
       │  → Output: topic-picks.md            │
       ├─────────────────────────────────────┤
       │  Phase 4: Sync & Error Check        │
       │  - Dual-root directory sync         │
       │  - Aggregate error logs             │
       │  → Output: morning-brief.md         │
       └─────────────────────────────────────┘

06:00  Farm complete, results ready

09:00  Secretary morning briefing:
       "Overnight results:
        🐺 Hunter found 4 signals, 2 passed filter
        🌟 Manager has 3 topics, recommends #1 (⭐⭐⭐⭐⭐)
        🐉 Architect: all builds green
        Time to pick."

       Owner replies: "Write #1, Hunter build those 2"
       → Manager starts content pipeline
       → Hunter starts Wild Hunt workflow
```

## Retry Mechanism

Each phase retries up to 3 times with 30-second intervals.
If all retries fail → Feishu alert to owner + error logged.

No silent failures. No wasted mornings.

## The Philosophy

> "The future is not about humans working harder.
> It's about humans sleeping better while AI works."
