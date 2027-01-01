# Always-On Agents — the GrokBot Pattern + Dream Mode

**Agents that work while you sleep — and what they should be doing while they're awake in the dark.**

A combined research write-up in three parts: what a commercial always-on agent product actually demonstrated, where its control surface stops, and what open-source "dream mode" designs add on top. Researched November 2026 from vendor documentation, primary GitHub repositories, and independent deep dives. All figures are as reported in those sources at research time.

## The pattern

Most AI assistants are synchronous: you prompt, you wait, you babysit. The always-on pattern breaks that loop in three moves:

1. **Delegate whole jobs, not prompts.** A named agent with a defined job, its own memory, reusable skills, and approval boundaries — messaged like a colleague, not queried like a search box.
2. **Give it a persistent place to work.** A durable computer / workspace that survives your laptop closing, with signed-in tools, files, and sessions — so work continues 24/7 and routines fire on schedules and events, not only when you are watching.
3. **Let a second, slower process consolidate.** Between sessions, a background "dream" pass reads recent transcripts and the existing memory store, then rewrites that store — merging duplicates, superseding stale facts, and promoting patterns that kept recurring. The foreground agent gets faster because the background agent did the housekeeping.

## What the GrokBot example demonstrated

The product researched in Parts 1–2 — Grok Bot, launched August 2026 by xAI (by research time branded SpaceXAI) with Cursor — is the clearest commercial proof of moves 1 and 2:

- Named, single-purpose agents on **one persistent cloud computer per user**, working across inboxes, calendars, documents, CRM and the open web, returning only when an action needs approval.
- **Routines**: a skill put on a schedule or a trigger — a message, an event from a dev or incident tool, an email, or a webhook call.
- The honest limits matter as much as the features: business and operations work is the centre of gravity; repository coding is best delegated *by* the agent to a dedicated coding agent. There is **no public API** for driving the agents — a webhook-triggered routine is the only documented programmatic door in. And all of a user's agents share one computer, so separate agents are **not** security boundaries.

## What dream-mode designs add

Part 3 surveys the open-source landscape for the third move. Two systems are production-credible reference designs — Letta's sleep-time agents (now called "dreaming") and OpenClaw's Light → REM → Deep promotion sweep — and the closed vendor systems that followed adopted the same name and the same architecture. The recurring lesson:

> A dream may rewrite the index freely. It may never be the only copy of anything — and nothing unverified should be promoted into durable memory.

The borrowable stack: a **separate** consolidation process (stronger, slower model, off the latency path), **evidence gates** before promotion, **review tiers by stakes** (facts auto-apply, skills pending review, identity/value changes never auto-apply), a **pre-image backup** so every rewrite is recoverable, and a **human-readable audit diary** that is never itself a source for promotion.

## The verdict

- **Adopt the pattern, not the babysitting.** Long-running autonomous agents earn their keep on research, monitoring, briefs, and multi-step operations work — delegated as whole jobs with checkable outcomes.
- **Keep the inner loop specialised.** Let the always-on agent do the work *around* code — reproduction, context, monitoring — and hand the actual repository change to a dedicated coding agent.
- **Build the dream layer with gates, or don't build it.** Ungated reflection writing straight to durable memory is how an agent confidently remembers things that never happened. Evidence thresholds, provenance exclusion, and verification-before-storage are the difference between a serious system and a demo.
- **Name traps are real.** Several products sharing a name are chatbots, unofficial harnesses, or outright scams. Disambiguation is part of the work — Part 1 does it in full.

## Contents

- [`REPORT.md`](REPORT.md) — the full combined report:
  - **Part 1** — Grok Bot disambiguation, capabilities, coding/business fit, cost, and trust boundaries
  - **Part 2** — Web vs. app setup, routines and the webhook trigger, and programmatic-access alternatives
  - **Part 3** — Always-on / dream-mode agents on GitHub: Letta, OpenClaw, the small literal implementations, and the adjacent patterns worth borrowing

## Method and scope

Source-based research only: vendor pages and docs, primary repositories, papers, and independent guides, all read in November 2026. No accounts were created and no agent product was run for Parts 1–2; Part 3 is index-verified from fetched pages. Pricing, plan names, and star counts are snapshots from the research window and will drift — check the primary source before acting on any of them.

## License

MIT — see [`LICENSE`](LICENSE). Copyright (c) 2026-2027 Nathan Beitelman.
