# Always-On Agents — Combined Research Report

*Three research passes, November 2026, combined and scrubbed for publication. Part 1 and Part 2 research a commercial always-on agent product; Part 3 surveys open-source always-on and "dream mode" designs on GitHub. Prices, plan names, and star counts are snapshots from the research windows (5 and 20 November 2026) and will drift.*

---

# Part 1 — Grok Bot: Disambiguation and Fit for Offloading Coding + Business Work

## Summary

One product plausibly fits the mission, and it is spelled "Grok Bot" (two words): the AI-teammate agent launched 11 August 2026 by xAI — by research time branded SpaceXAI / SpaceX Super Intelligence — built with and sold through Cursor (Anysphere, acquired by SpaceX in August 2026).

It is not a chatbot you prompt and forget, and it is not a crypto or trading bot. You create named agents — for example an inbox manager, an expense manager, a bug-reproduction agent — message them like colleagues in a desktop or mobile app, and they work on **one persistent cloud computer per user**: browser, filesystem, terminal, signed-in sessions. They sign into your tools, finish multi-step jobs, and return for approval on consequential actions. Work continues 24/7 with your laptop closed.

Key caveats that decide the fit:

- **Business and operations work is its centre of gravity; direct repository coding is not.** It can clone, edit, and test code on its Linux VM, but the credible pattern in both official and critical sources is the agent as the *outer loop* (research, bug reproduction, brief, monitoring) handing the actual code change to a dedicated cloud coding agent included in the same subscription, or to a separate coding CLI.
- **Cost to try is a normal card subscription, not a money transfer to a bot.** Cheapest new-customer entry at research time was Premium at $30/month on the unified subscription. There is no standalone product price, no crypto payment, and no wallet to fund. Extra usage beyond a weekly pool is prepaid top-up credit bought with the card on file. The weekly pool size was unpublished, and in early November 2026 users reported it draining in days.
- **There is no public API for driving the agents.** Another system cannot simply hand it tasks programmatically. The only documented inbound from your own code is a **webhook-triggered routine** (a POST with a bearer credential; the result lands in the agent's chat; there is no callback). Everything else is human-form: chat messages, file attachments, team-chat surfaces, templates, or fragile unofficial bridges that drive the desktop app.
- **The trust boundary is broad by design:** all of a user's agents share one computer, its files, browser sessions, and logins. Separate agents are *not* security boundaries. Do not paste keys or passwords into chat — use the product's vault / secure secret card.

## Disambiguation

Many unrelated things share this name. The ones that matter:

| Candidate | What it actually is | Fit for "subscribe to an agent for coding + business tasks"? |
|---|---|---|
| **Grok Bot (the product page)** | Persistent AI teammates on a shared cloud computer; desktop + mobile apps; subscription-bundled | **Yes — the realistic fit** |
| The Grok chatbot, including its social-media handle | Conversational chatbot: answers, summaries, image generation, real-time search | No — answers questions; does not operate your tools or run delegated jobs end-to-end |
| Grok Build | Official terminal coding CLI: reads project instruction files, supports subagents in worktrees and headless mode | Adjacent — the dedicated coding tool, and the recommended complement for repo work |
| The Grok model API | A model API for building your own apps | No — a key for it cannot create or address an agent or reach its cloud computer |
| Independent GitHub projects with the same name (2025 and 2017) | A free Windows script letting a chatbot control your own mouse/keyboard with your API key pasted into a plaintext file and run as Administrator; a community desktop harness; a 2017 Discord bot framework that pre-dates the vendor entirely | No — unofficial, self-run, elevated-privilege; not a subscription agent service |
| Community bridges with similar names | Unofficial bridges that drive the signed-in desktop app or its webhook routines so other agent tools can delegate to it | Not products to subscribe to — workarounds for the lack of an API |
| "Grok Bot" crypto trading claims + a same-named token | Viral posts claiming overnight trading riches; an unrelated, illiquid token | **No — red-flag / scam-adjacent.** Reality checks found simulation-labelled "proof" videos, mismatched starting balances, and no wallet, exchange, or transaction evidence ever shown |

Directory listings are unreliable here: at least one third-party directory described the product with a standalone price, a different model version, and VM behaviour that contradicted the official product page. Trust only the vendor's own product page, docs, and billing dashboard.

## What it is and what it does

- **Architecture.** Each agent has a name, a defined job, its own conversation and memory, skills (reusable instruction sets), routines (skills on a schedule or event), and approval rules. Every user gets one persistent cloud computer — described in team docs as a managed Linux VM — and all of that user's agents share it, each with its own screen, sharing files, browser sessions, and logins. Durable work belongs in the durable workspace directory; files elsewhere may disappear on recovery, so final artifacts should be copied to the real system of record.
- **Reaching tools, two ways.** (a) Structured connectors where an API exists — faster, cheaper in usage, more reliable. (b) Computer use: signing in and clicking through websites, including platforms with no clean API.
- **Learning and routines.** Show an agent a workflow once (a browser demonstration) and it drafts a reusable skill; put a skill on a routine to run on a schedule or on triggers — a team-chat message, a dev/incident-tool event, an email, or a webhook. Up to roughly 50 routines per agent; every run consumes usage, even a run that finds nothing. **There is no dry-run mode — a test run does the real thing.**
- **Scale signals at research time:** roughly 418,000 weekly users by mid-September 2026 according to cited reporting, and high app-store ratings. Treat these as reputation signals, not capability proof.

## Coding tasks

**Short answer: yes, it can write and run code, and it can orchestrate serious coding work — but hand it the work *around* the code, and let a dedicated coding agent do the repository edit.**

- **Direct capability.** Its cloud Linux machine has a terminal, filesystem, and browser, so an agent can clone a repository, install dependencies, edit files, and run a test suite.
- **The supported serious pattern — delegation.** The vendor's engineering guide describes agents that create cloud coding agents, read their transcripts, review proofs attached to pull requests, and send follow-ups. An internal fleet pattern reviews a shared PR database every 30 minutes for automated review findings, failing CI, and merge conflicts, auto-merging only when highly confident and low blast-radius — that auto-merge is their configured setup, not a default promise.
- **Independent corroboration.** A bug-reproduction agent reproduces a bug in the browser, files a ticket with steps and screenshots, and hands the fix to a coding agent, which opens a PR and returns evidence of the fix. Reviewers converge: strongest role is work around coding; keep repository edits, tests, and PRs with a dedicated coding agent.
- **Structural limits.** No per-task isolation (one shared filesystem and logins; no documented worktree story); no native diff view or plan gate in the agent chat (review happens via the delegated agent's PR, screenshots, and logs); no model picker for the agent itself, and no per-request model disclosure; no dry run. No vendor-published language list was found — capability is whatever the Linux VM plus the delegated coding agents support.
- **Real-world signal.** One user who migrated daily work from another agent system for five days logged 67 jobs: 40 finished unaided, 14 after help, 5 half-done, 8 failed or cancelled — good at research, monitoring, file and admin work; "not yet strong at complex coding."

## Business tasks

Documented workflows (examples, not guarantees — connectors and plan gates vary):

- **Inbox, calendar, chief-of-staff.** A morning briefing summarising inbox, calendar, team chat, and docs; an inbox manager sorting unread mail into urgent / needs-reply / FYI and drafting replies without sending. An agent can claim its own email address to receive receipts or sign up for services.
- **Documents and data.** Native office-suite connectors, plus chat and project tools. Agents build formatted report/dashboard pages with tables and charts, and can extract from attached files and screenshots.
- **Sales, CRM, support.** Prospect research, CRM context, contact scoring, draft outreach for one-tap approval; CRM updating from call transcripts; support-queue work.
- **Operations and finance admin.** Pulling invoices and receipts out of email and filing them; read-only bank/card/investment views via a financial-data connector (the agent does not receive your bank login).
- **Research and monitoring.** Competitive intelligence, social monitoring, scheduled digests, vendor-dashboard checks.
- **Meetings and calls (plan-gated).** Joining video calls, taking notes, and following through with summaries and action items; placing phone calls to third parties only after you press Call on an approval card, with you as caller of record.
- **Purchases (with approval).** Researching and preparing orders, paying through mainstream checkout wallets after an approval showing merchant, items, and total. Safe practice from the deep dives: prefer one-time cards per approved purchase over saving a reusable card.
- **How accounts connect.** Pick the app in a Connect panel and complete that service's OAuth screen. Connections are account-wide — every agent can use them. OAuth tokens are held on the connector backend, never on the agent's computer. Custom connectors can be added as remote or command-run tool servers. Anything without a connector is reached by the agent signing in through its browser, with you taking over for SSO, passkey, CAPTCHA, and second factors.

## How work is handed to it

- **Primary interface: its own app, chat-style** (desktop and mobile). There is no web version of the agent app; billing and account dashboards are web, the work itself is in the app. You message an agent, attach files, watch or take over its computer screen, and approve or deny action cards. Everything syncs across devices; work continues when the app is closed.
- **Other human channels:** team chat, a chat surface on the social platform, tagging the product's account to hand it a post (regionally restricted), and meeting invites.
- **Delegation from another system — the critical limitation.** No public API for driving agents. The one documented programmatic entry is the webhook-triggered routine: an HTTP POST with a bearer credential and an optional JSON body. A success response means a run *started*, not that it finished; the result lands in the agent's chat; there is no callback. Rate limits, retries, idempotency, and key rotation were undocumented. In practice, transfer from another assistant means: a person pastes a prompt and files into the chat; a program POSTs a JSON task brief to a pre-configured webhook routine and collects the result from the chat or a file drop; or an unofficial community bridge drives the signed-in desktop app through undocumented internals — powerful, and able to break on any app update. Bridges that open a local debug port carry an explicit warning: any local process that can reach the port can act in the app as you.
- **Templates are the sanctioned transfer form.** Sharing a copy transfers instructions, selected memories, skills, routines, and first-party integrations — not conversation history, the computer, signed-in sessions, secrets, or custom code. Strip confidential material before sharing; the link exposes the configuration.
- **Secrets form.** Connector keys go through a secure secret card / vault, masked and kept out of the transcript and model context. Never paste a secrets file into chat, and never save secrets in the shared workspace, which every agent on the shared computer can read.

## Cost

**What "transferring money to try it" concretely means: put a normal payment card on file for a subscription. There is no transfer to a bot, no wallet to fund, and the vendor does not take crypto at checkout.**

At research time, new customers bought a unified subscription bundling the chatbot, the agent product, the coding tools, and social premium:

| Plan | Price (US, excl. tax) | Agent product? |
|---|---|---|
| Free | $0 | No (trial credit only, where offered) |
| Plus | $8/mo | No |
| **Premium** | **$30/mo** | **Yes — cheapest entry** |
| Super | $100/mo | Yes, larger usage pool |
| Ultra | $200/mo | Yes, largest pool + earliest access |
| Teams | Same per seat | Yes on every paid seat, plus team features |
| Enterprise | Custom | Yes, admin-enabled |

- **Usage model: subscription + metered overage, not unlimited.** All surfaces draw from the same weekly pool; its size was not published. Past the pool, work is paid from prepaid top-up credit (manual, or auto top-up — off by default — with a threshold, amount, and monthly cap you set; credit expired 365 days after purchase at research time). Usage is metered by agent steps and tokens, not messages — one long task can cost more than a hundred short ones, and every routine run counts.
- **Payment rails:** card managed on the web billing dashboard; legacy coding-tool plans via a mainstream billing portal; app-store purchases managed by the store, at marked-up prices — buying on the web avoids the markup.
- **Free trial, two different things:** an in-app trial credit with a window that never auto-converts (one big task can consume it all — start small), versus a store-started trial, which the store *does* convert unless cancelled.
- **Cost risk in practice:** in early November 2026 subscribers reported weekly allowances running out in days; the vendor acknowledged serving costs were unsustainably high relative to revenue, promised efficiency fixes, and reset weekly limits — with no published pool size and no numbers showing how long a week now lasts. Practical implication: leave auto top-up off on day one, set a monthly additional-usage limit, and budget a trial task tightly.

## Requirements to start

1. An eligible plan (Premium or above for new customers).
2. The coding vendor's account — that is the sign-in; company SSO applies through it. Linking an existing chatbot/social subscription account is permanent and cannot be moved by the user — choose the right account first.
3. A privacy-mode change if applicable: the product needs cloud data storage, so legacy privacy mode accounts must switch first.
4. Platforms: desktop on all major OSes; mobile on recent phone OS versions. No web app. Some administration is desktop-only.
5. No separate identity verification beyond normal account sign-in and a payment method.
6. First-run flow: download → sign in (finishes in the browser) → the app auto-creates your first agent and opens a chat → give it one job and tell it how you want the work done → connect apps only when a task needs them.

## Trust, safety, and red flags

**For the official product:**

- **Access is the main risk.** By design an agent acts *as you* in connected apps and holds persistent signed-in browser sessions. Vendor FAQ, in substance: every agent on your account uses one persistent cloud computer; they share its files, browser sessions, and logins; do not use separate agents as a security boundary. Deleting an agent removes its profile, conversation, and routines, but files and logins on the shared computer may remain.
- **Vendor-stated protections:** the cloud computer is encrypted in transit and at rest, with training opt-out following your account privacy settings; sensitive actions can go through automated review before they run; enterprise admins can set data-loss, certificate, proxy, and network controls. Consequential actions (send, publish, buy, delete, permission or production changes) can stop for an approval card — allow once / always allow / deny — plus narrow "ask first" rules. Passwords, second factors, and CAPTCHAs are handed back to you, never solved by the agent.
- **Prompt-injection risk.** An agent that browses the open web, reads email, and holds logins is exposed to indirect prompt injection in pages and messages it reads. Recommended mitigations: automated review that treats email/web text as data, not instruction; "ask first" on send/publish/delete/purchase/production; prefer connectors over browser clicking; use a dedicated least-privilege account per job where possible; start read-only / draft-only; treat everything returned from web browsing as untrusted input.
- **Reputation:** a major lab plus an established coding-tool vendor, a large reported user base, and high store ratings — against a product only months old at research time, with plan names, pricing, and access rules changing repeatedly, an unpublished pool size, no model transparency, and support running partly through forums. Do not build a critical workflow assuming today's price or pool persists.

**Red flags — similarly named copycats and scams:**

- **"It made me rich trading" posts are a sales funnel, not a product.** Investigations of the most viral claims found simulation-labelled proof, mismatched balances, and no wallet or transaction evidence; the linked setup guides were paper-trading-only. The funnel monetises through paid courses, exchange referral links, paid signal groups, a token the poster holds — worst case, a wallet-draining landing page. Rules: no wallet evidence = no proof; never connect a wallet to "copy" a bot; any request for a seed phrase or private key is always a scam.
- **The same-named token** is not a vendor product, was flagged illiquid with an unrenounced contract owner, and buying it does not buy product access.
- **Unofficial executables** that ask you to run as Administrator with your API key in a plaintext file are not the subscription product. Do not apply their install or auth instructions to it.
- **Fake bots on chat platforms:** there is no official vendor Discord bot; community bots route your messages through a third party's server. Verify any "official" listing against the vendor's own site.

## Comparison and verdict

| Criterion | The agent product | The chatbot | The coding CLI |
|---|---|---|---|
| Delegated work end-to-end, 24/7 | **Yes — cloud computer, routines, approvals** | No — replies only | Coding sessions only |
| Coding | Orchestrates cloud coding agents → PRs; direct VM coding possible but unisolated | Snippets in chat | **Yes — dedicated, worktrees, diffs, headless** |
| Business workflows | **Yes — connectors + browser** | No tool operation | No |
| Hand-off form | App chat, files, team chat, routines, webhook-only programmatic entry | Prompt | Terminal / headless flags |
| Cost to try | $30/mo Premium (web) at research time | Free limited / bundled | Bundled in higher tiers |

**Verdict:** the only candidate that plausibly fits "subscribe to an AI agent and offload coding + business tasks" is the agent product — with expectations set correctly: offload *business, operations, and the work around code* to it, and let it delegate *repository changes* to the dedicated coding agents in the same plan. If the requirement is primarily deep, reviewable repository work with diffs, worktrees, and model choice, the agent product alone is the wrong shape.

**First concrete step:** go only to the vendor's own product page (type it — do not follow a link from a social post, chat message, or directory); take the non-converting trial credit if offered, scoped to one small, checkable, draft-only task; sign in with the account you actually want permanently linked; create **one** agent with **one** narrow recurring job, connect **only** the one app it needs, keep auto top-up off, and keep "ask first" on send/publish/delete/purchase. Expand one agent and one routine at a time only if the trial earns it.

## Could not verify (Part 1)

The exact size of the weekly usage pool for any tier; the current trial form in the app on a given day; a vendor-published list of supported programming languages; whether a niche crypto-checkout note from a secondary payment guide applies to this product; hands-on quality (source-based research, no account created, no agent run); regional availability of specific features.

---

# Part 2 — Web vs. App Setup, and Programmatic Access

*Research question: can the agent product be set up and managed from a web browser, or only from its apps? And what programmatic doors exist for another system?*

## Headline verdicts

**The product cannot be set up or managed from a web browser.** Per the vendor's own docs, agent creation, instruction editing, routine creation, and retrieval of webhook credentials all live exclusively in the desktop app and the mobile companion apps. The browser's roles are: the sign-in handoff when you log into the app; buying and managing the subscription and usage on the billing dashboard; admin governance in the vendor dashboard for teams; and a few one-off web pages (template previews, the account-linking page).

A **webhook-triggered routine is real and officially documented**, but the routine is created by asking the agent in chat **inside an app**, and the webhook URL and key can only be revealed and copied **on desktop**. Once you have them, any external system can POST to the routine — that part is pure HTTP and needs no app.

**For an agent running on a Linux cloud VM:** the desktop app is officially supported on Linux, so a GUI cloud VM is a legitimate host — but there is no official headless, server, or container mode, no documentation for virtual-display hosting, and forced minimum-version updates are a standing risk for unattended installs. There is **no official API, CLI, or tool server for creating or managing agents or sending them tasks**; the webhook routine is the only official programmatic door in (email-triggered routines are a second). All richer programmatic control comes from unofficial community bridges that either use the webhook plus a file-based return lane, or borrow the signed-in desktop session — powerful, but act-as-you authority on that machine, built on undocumented internals. Team-chat surfaces are documented for **linked human accounts**, not as bot-to-bot APIs. Running the Android app in an emulator has no product-specific evidence either way and is strictly worse than the Linux desktop app for this use case.

## Where creation and management live

- The FAQ: use the desktop app or the companion mobile app; the same agents and conversations sync across signed-in devices. The chatbot app and the agent app are two different apps; the agent app signs in with the coding vendor's account.
- Get started: download the app; "Sign in" finishes in the browser — the browser is only the handoff; the app then sets up your first agent and opens a chat with it.
- Create/manage: creation is in-app (a New control, or a keyboard shortcut) → name and appearance → the app opens a chat → in your **first message**, give the agent its job, sources, and approval boundaries and ask it to remember them. Personal agents have no settings page — to change what one does, tell it in chat.
- Web exceptions that touch agents but are **not** a web client: the template gallery opens in the browser, but finishing the add requires the app; account linking lives on a web page; account deletion goes through the vendor dashboard.

## Routines and the webhook trigger

- A **skill** is reusable instructions for how; a **routine** tells one agent when to run a workflow: on a schedule, or when something happens — a team-chat message, a dev/incident-tool event, an email, or a webhook call.
- **Creation is by chat, in an app.** Review is on desktop: open the agent's details to see each routine's name, schedule or paused state, instruction, and trigger; editing starts a chat message; a Test, when offered, performs real work. The phone view is more limited.
- Event triggers include team-chat variants (mentioned, a word or phrase, a reaction, any message; one channel or all), dev/incident-tool events, email to the agent's own address, or a webhook call.
- **Webhook, per the official docs:** ask the agent to add a webhook trigger, then **open the routine on desktop**. The Webhook section shows three fields — the POST URL, the secret key (senders include it as a bearer authorisation header), and the full header ready to copy. Click a field to copy it. Send an HTTP POST with the header and optionally a JSON body; the agent receives the body with the routine instruction. A success response means the call was accepted and a run started — not that the agent finished; check the agent's chat for the result. Any other response means a run did not start.
- **Conclusion: no web creation path exists.** Routine creation is by chat in the desktop or phone app; webhook credentials can only be retrieved on desktop.
- Limits: up to 50 routines per agent; the 20 most recent run records kept per routine; schedules at least 5 minutes apart; hourly run caps across and per routine; a rate-limited failed run is not retried automatically.
- The exact webhook URL format and key prefix appear only in secondary sources; the official docs describe the fields but do not print them.

## What the web actually does vs. what requires the app

**Web:** usage dashboard (weekly pool and reset); billing (additional-usage credits, auto top-up, monthly limit); plan purchase pages; team/enterprise admin governance in the vendor dashboard (enable switch, group access, agent management, network and team rules, a download row) — governance and download, not personal agent creation, chat, or routine editing; one-off pages (template previews, account linking, account deletion).

**App-only:** creating agents; setting or changing an agent's instructions (in chat); creating and editing routines; revealing webhook credentials (desktop only); testing routines (desktop only); chatting with agents in the product's own UI. Other surfaces where you can *talk to* agents (not manage them): team chat, meetings, and the social platform's chat and tagging.

## Step-by-step for a new subscriber

**Create a first agent with custom instructions:** (1) web — purchase only: subscribe at Premium or above. (2) Desktop: download and install the app. (3) Desktop app + browser handoff: sign in with the account holding the plan; switch off legacy privacy mode if prompted. (4) App: the first agent is created automatically; open its chat. (5) App: for an additional custom agent, use New, name it, create it. (6) App, in chat: state the one job, its sources, and its approval boundaries, and ask it to remember them; then send a real first task. Thereafter instructions change by telling the agent in chat.

**Create a webhook-triggered routine:** (1) App (desktop preferred): in that agent's chat, ask it to create a routine with a webhook trigger only, giving the instruction — including what the incoming JSON body means — plus approval boundaries. (2) **Desktop, required:** open the agent's details, open the routine, copy the POST URL, key, and header from the Webhook section. (3) Desktop: confirm the routine is not paused. (4) Desktop, optional: Test if offered — noting Test performs real work. (5) External system, pure HTTP: POST to the URL with the bearer header and an optional JSON body. Success = run started; the result appears in the agent's chat — the official docs describe no callback.

## Changes in the research window

A subscription unification (chatbot + coding tools + social premium in one plan, billing managed on the web dashboard); a 1.0 release adding shared team agents in team chat and video calls, proactive agents, and better browser use; a changelog running to mid-November 2026 with per-connector permissions and routine fixes. **No entry announced a web version of the agent app.** One web-adjacent line described an OAuth return to the billing dashboard after connecting a team-chat app — an OAuth return, not agent management.

## Linux VM, headless, and container hosting

Official deployment docs support Linux desktop packages (with signed package repositories, hold/update mechanics, and a public release feed). The docs also clarify the architecture: the apps are clients for chat, review, and approvals; the agents' work runs on the hosted cloud computer — which is not a way to host the *client*. What the official docs do **not** contain: named distro minimums, a GUI dependency list, any headless/server mode, any virtual-display documentation, and any statement supporting Docker or cloud-VM hosting of the client. Sign-in assumes an interactive browser handoff. Old builds eventually show an "Update required" screen (minimum version set remotely, values unpublished) — a standing risk for an unattended install, including held packages.

Community evidence: the app is a GUI Electron app; pre-official community Linux ports needed the usual GUI library surface; one community shim provides local login and agent lifecycle on Linux with a virtual desktop and remote takeover, relying on undocumented integration points. **No verified report was found of the official client running headless in a container on a cloud server.** Projects that run a desktop in a container are clones of an agent's cloud computer, not the official client.

**Practical verdict:** officially supported on a desktop-class machine — physical, or a full GUI VM with a display, a browser for sign-in, and regular updates. Headless/container hosting is undocumented and unsupported per every official page found.

## Official API / CLI / tool server beyond webhooks

- **No official public API, SDK, CLI, or tool server exists to list or create agents, send an agent a message, or read a transcript.** A vendor staff reply quoted by a secondary source says exactly this, with UI automation "basically the only option" and a feature request logged with no timeline.
- The one official programmatic door in is the routine webhook. The docs describe no result callback or response schema, no key rotation, no idempotency, and no retry semantics.
- Official API-shaped exceptions are **admin/governance only**: an admin API to enable/disable the product, manage capabilities, review settings, access, network rules, and setup manifests (usage/spend/audit endpoints can filter to the product); and an organisation API to recreate, terminate, or delete members' hosted computers. Neither sends chat.
- The reverse direction **is** official: agents *consume* external tool servers and APIs as tools. That lets an agent call *your* tools; it does not let your code call the agent.
- Not this product: the coding CLI (with headless modes) and the model API are separate products; neither drives these agents.

## Unofficial community bridges

All projects in this section are unofficial. They fall into two families — webhook-based, and session-borrowing — with common limits: either the one-way webhook (no result channel, no idempotency, so duplicate POSTs can start duplicate runs), or borrowed session authority (full act-as-the-user authority on that machine, dependent on undocumented internals that can break silently on forced updates, still subject to in-app approval cards).

- **Debug-port bridge (CLI + tool server):** drives the desktop app on your own machine via a local browser debug port, using the app's own stores and send queue rather than typing into the message box. A dozen tools: list agents, ask, send, wait, read, stop, download, routines, usage, create/update/delete agent. Routine changes are made *by the agent itself* via a chat request ending in a machine-readable result line the bridge parses. Its own security note: the debug port gives local programs control of the app — any process on the machine that connects can act in the app as you; a restore command closes the port.
- **Marketplace staff plugin for another agent framework:** a local specialist team plus an optional fail-closed bridge to the agent product. It "does not call any API (there is none)": delegation POSTs a JSON handoff to a webhook routine URL you configure, and/or writes a handoff file into a shared inbox folder; results are collected from result files in that folder (with symlink and size guards) or from a pasted answer — the routine itself must write the result file. Its security note: do not put passwords or tokens in a handoff task; it is sent to your webhook and written to disk as plain text.
- **Cross-framework bridges (experimental):** one joins the agent's cloud computer to the same private network as a self-hosted agent server and shells into it to run a one-shot CLI (replies can take minutes); another exposes a two-tool gateway beside the self-hosted agent, reached through an HTTPS tunnel with an OAuth flow gated by a private owner code kept only on the server.
- **Terminal CLI reusing the desktop session:** list/create/update agents, groups, threads, skills, send — reusing the app's encrypted session and routing credentials; explicitly no remote transport, so it must run on the registered machine. The strongest community evidence that a signed-in Linux desktop session can be driven from a terminal on the same machine.
- **Read-only transcript CLI:** reads transcripts via the live internal RPC the desktop app uses; its login *adopts* the session the desktop app already holds — it cannot mint a credential.
- **Session-reuse gateway (Mac):** reads the app's local session stores via the OS keychain and calls internal backend methods to list agents, read transcripts, and send messages. Its warning: a gateway credential "can send chat as you. Treat it like a password."
- **Accessibility-API tool server (Mac only):** drives the real app through the OS accessibility API — every click happens live in the real app.
- **A four-lane design from a practitioner write-up:** send = POST to a dedicated agent's webhook routine; return = the agent writes the result to a folder via its local execution, and the sender polls the folder; configure = drive the app UI over a localhost debug port, rarely and with human OK; read = read chats from the app's local cache (a cache, not the source of truth). The author explicitly rejected using an undocumented protocol handler and internal RPC because they act on the signed-in session outside the app and can change with any update.

## Team chat, meetings chat, social chat, and email as doors

- **Team chat (three distinct pieces):** a personal connector (the agent reads and posts *as the connected user*, only in channels that user can post in); routine triggers (a routine starts when the agent is mentioned, a word/phrase appears, someone reacts, or any message arrives); and a published team agent with its own app and handle (teammates link their accounts; it acts for the person who asked and uses their usage).
- **A second team-chat platform:** requires a published team agent, admin enablement, and per-agent approval in that platform's admin centre (setup can take up to an hour); the first message returns a link-account card.
- **Social chat and tagging:** you can chat with your agents in the social app and on its web surface — the same agents as in the agent app; connecting works only for personal accounts. Tagging the product's account in a post hands that post to your main agent as a task; the product replies only with a short confirmation, and the work and results stay in the agent app. Regional exclusions apply.
- **Bot-to-bot messages — not documented as supported.** No official page found states that the product responds to messages authored by another bot or app. The documented model everywhere is a linked human account asking. One *plausible but undocumented* path is a routine trigger on "any message" or a phrase: the docs describe triggers firing on message events without stating whether bot-authored messages are included — inference, not documented support.
- **Email — an additional official inbound door:** a routine can be started by an email to the agent's own address (one claimable address per account, plus-addressing works). Routines can watch mail from anyone, specific senders, a domain, or an alias, with sender-authentication checks on by default; the agent treats other people's email as information, not instructions; outgoing routine mail waits as a draft until approved. Any SMTP-capable system can send email, so this is — alongside the webhook — a genuinely machine-usable official trigger.

## Android app in an emulator

Official mobile facts: recent Android versions, installed from the app store; sign-in completes in the browser, with authenticator alternatives. Mobile connects to the same agents, conversations, routines, connectors, and cloud computer as desktop; the phone can create agents, message, approve, and watch or take over the computer. Updating or recovering the cloud computer is not available on mobile, testing a routine requires desktop, and some advanced desktop controls are not available on mobile.

**No product-specific emulator evidence exists:** no report of anyone running this app in an emulator, and no statement that the app checks device-integrity attestation. Whether it enforces integrity checks is unknown and must not be asserted either way. General Android context (not product-specific): integrity verdicts come back empty for emulators that do not pass; hardware-backed attestation cannot be produced by rooted or emulator environments; the app publisher decides whether a failed verdict blocks, degrades, or is ignored. Containerised Android on Linux exists and can be driven programmatically — in principle. Practical blockers as *risks, not confirmed facts*: store-only distribution, the need for a store-equipped system image and an account, browser-based sign-in inside an emulator, possible unconfirmed attestation enforcement, and the fact that several management tasks require the desktop app anyway — making the emulator route strictly worse than the Linux desktop app unless a mobile-only surface is specifically needed.

## Could not verify (Part 2)

Whether team-chat entry points respond to bot-authored or API-posted messages; whether the Android app enforces device integrity or has ever run in an emulator; an official Linux distro list or any headless support statement; the webhook URL format and key prefix (secondary sources only), plus callback, rotation, idempotency, and retry semantics; one announcement date discrepancy; and anything requiring a signed-in account — research was signed-out throughout.

---

# Part 3 — Always-On / Dream-Mode Agents on GitHub

*Question: what exists for always-on autonomous agents that work overnight, especially any with an explicit "dream mode," sleep-time compute, or dreaming / memory-consolidation mechanism inspired by sleep? Star counts are as fetched 5 November 2026 — order-of-magnitude maturity signals, not exact figures.*

## Summary

- **"Dreaming" stopped being a metaphor and became the industry's default name for one specific job:** a background process that runs *between* sessions, reads recent transcripts plus the existing memory store, and rewrites that store — merging duplicates, superseding contradicted or stale facts, and promoting recurring patterns. One open-source project shipped it first ("sleep-time agents," April 2025), another built the most carefully gated open-source version, and then two major closed vendors adopted the same name and the same architecture for hosted products. A hosted memory platform added a "Dream" layer with the same operations.
- **Literal dream/sleep mechanism ≠ generic always-on.** Only a handful of projects actually implement a sleep phase. Of those, only two are production-credible at scale; the rest range from a tidy proof-of-concept to a two-commit existence proof to a label with rule-based code behind it.
- **One framework is the trap in this landscape:** despite its name, it has **no dream or sleep mechanism at all** — its "dreams" entry point is just its agent factory function. Its memory work happens *inline* during a run, and the framework itself is now deprecated by its own maintainers in favour of a commerce SDK.
- **The adjacent patterns are older and, in one case, better verified than dreaming itself:** importance-triggered reflection (2023), evaluator-gated verbal memory (2023), and a *verified-only* executable skill library (2023) each contain a gating idea the newer dreaming systems are re-learning — most importantly, **don't let an unverified reflection write to durable memory**.
- **What to borrow, in one line:** one project's *separation* (the foreground agent can't edit its own core memory; a stronger, slower background agent can, asynchronously), another's *promotion gates and audit trail* (multi-signal scoring, provenance exclusion, pre-image backup, a diary that is never itself a promotion source), a small project's *review tiers* (facts auto-apply, skills pending review, identity/value changes never auto-apply), and the game agent's *verification before storage* for anything procedural.

## Letta (formerly MemGPT) — sleep-time agents / sleep-time compute

The reference implementation of the idea. Repositories: the original project (~25.4k stars, Apache-2.0; its README now points to the current codebase), the current harness (~3.8k stars, hundreds of releases), the paper-code repo (reproduction scripts only), and a demo observer described below.

**The original design (blog, April 2025).** Creating a "sleep-time enabled" agent actually creates **two agents sharing memory**:

- The **primary agent** converses, calls user tools, and searches external memory. Critically, it is **not given tools to edit its own core memory**.
- The **sleep-time agent** holds those memory-editing tools and can manage both the primary's in-context memory and its own. It runs asynchronously, turning "raw context" into "learned context" — reorganising, consolidating, and rewriting memory blocks, and pre-parsing uploaded documents into memory.
- Writes are **"anytime"**: the primary can read memory mid-rewrite without waiting for the sleeper to finish.
- The two agents are **model-configured independently, deliberately heterogeneously**: a fast, cheap model for the latency-bound primary; a **stronger, slower model for the sleeper**, because the sleeper is not latency-constrained. Trigger frequency is configurable — higher frequency means more tokens and more thoroughly revised learned context.
- Rationale: in the original single-agent design, one agent did conversation *and* memory management, making it slower and less reliable, and incremental memory formation made memories "messy and disorganized over time."

**The paper** (sleep-time compute, arXiv:2504.13171). Sleep-time compute = letting a model "think" offline about a context *before* queries arrive, anticipating likely queries and pre-computing useful quantities. Results on modified reasoning benchmarks: roughly **5× less test-time compute for the same accuracy**; scaling sleep-time compute raised accuracy up to +13% / +18% on the two benchmarks; amortised across ten related queries per context, average cost per query fell up to 2.5×. Caveats: the 2.5× figure uses the paper's own cost model (a test-time token priced at ten sleep-time tokens); efficacy correlates strongly with **how predictable the future query is from the context**; and the one realistic agentic case study was mixed. This is pre-computation evidence, not a production study of memory-consolidation outcomes.

**The current product form — "Dreaming."** The project has renamed sleep-time compute to dreaming:

- Background subagents review recent conversations, consolidate useful lessons, and update memory "without interrupting your active work."
- Trigger is **event/count-based, not clock-based**: after a set number of completed agent steps, or when the context window is compacted. Manual dream and reflect commands also exist.
- Optional **"agent reviews before applying"**: a second background conversation reviews and revises the proposed updates before they land. Note precisely what this is — a model self-review for quality, **not human approval** (the docs say so explicitly). It costs extra tokens.
- Memory itself is now a **git-backed filesystem** of Markdown files the agent inspects, edits, and reorganises. Larger cleanups back up the current repository first. Audit and bootstrap commands handle placement checks and explicit teaching.
- The always-on surface around it: schedules and heartbeats, headless and remote-computer execution, messaging channels — the harness is now positioned as an always-on personal-agent harness, not just a memory API.
- Transition risk: secondary analyses report the older server-side sleep-time architecture was deprecated in favour of this client-side subagent + git-backed-memory design. Build on the current shape, not on the retired server API in older tutorials.

**Spin-off worth stealing from:** a demo (~2.9k stars) in which a background agent runs *underneath* a coding CLI: hooks send each session transcript to it asynchronously; it reads the codebase, updates eight structured memory blocks (guidance, preferences, project context, session patterns, pending items, self-improvement, and more), and "whispers" guidance back before the next prompt — never blocking. The README is explicit that **it is a demo, "not intended to be used in production."** As a *pattern* — an observer agent with read-only tool access and a single guidance block as its only output channel — it is one of the cleanest in this report.

**Maturity: production-credible — the reference implementation.** Funded company, hosted cloud plus self-host, thousands of commits and releases, and the only dreaming design with a peer-style paper behind its core claim. Discount: the architecture has pivoted twice, so APIs churn.

## Daydreams — the naming trap

Repository ~624 stars, MIT, TypeScript. Originally a generative-agent library for onchain games, later repositioned around composable contexts and agentic commerce.

**What a "dream" actually is here — a correction the reader needs:** its `createDreams()` entry point is the **agent factory**. There is **no sleep phase, no idle trigger, no offline consolidation pass, and nothing in the framework called a dream as an event or artefact.** A similarly named "router" is a separate hosted multi-provider model gateway. Anyone evaluating this framework *for* a dream mode will find zero mechanism to borrow for that purpose. Its relevance is its memory model and its cautionary status.

- **Composable contexts** are the core abstraction: isolated, typed workspaces, each with its own persistent memory, composable together. Context instances are keyed by type plus arguments.
- **Working memory** — a per-run, per-context log of inputs, outputs, thoughts, action calls, results, and events, persisted via a key-value store.
- **Context memory** — durable, developer-defined state returned by a context's setup function.
- **Episodic memory** — the one consolidation-like step: a thought + action + result is summarised by a model call into a structured episode stored in a **vector store** for similarity retrieval at the start of later runs. This happens **inline, during the run that produced the experience** — the opposite scheduling choice from the dreaming systems. The default vector store is a no-op stub; real use requires plugging in a database.
- **Always-on execution: essentially none built in.** The framework is an embeddable library — an agent runs when your host process calls it. No schedules, heartbeats, idle detection, or background workers.

**Status: deprecated — do not build on it.** The current README redirects to a commerce SDK and recommends a different harness for the agent part. Historically interesting TypeScript design (context composition is genuinely neat); **not a dreaming system and not a live framework bet**.

## OpenClaw — the other production-credible one, and the most borrowable design

Repository ~394k stars, MIT — a self-hosted personal assistant with state and memory on your own hardware. Its dreaming system is the most carefully gated open-source version found.

**Phase model — one sweep, Light → REM → Deep, and only Deep may write durably:**

| Phase | Purpose | Writes to long-term memory? |
|---|---|---|
| Light | Sort and stage recent short-term material; dedupe signals; stage candidate lines; record reinforcement signals | No |
| REM | Build theme/reflection summaries from short-term traces; record reinforcement signals | No |
| Deep | Score candidates, gate them, promote survivors into long-term memory; write a summary to the diary | **Yes — the only writer** |

**Promotion is evidence-gated, not vibes-gated.** Deep ranking uses six weighted signals — relevance 0.30, frequency 0.24, query diversity 0.15, recency 0.15, consolidation (multi-day recurrence) 0.10, conceptual richness 0.06 — plus a small recency-decayed boost for phase hits. A candidate must pass **all three thresholds simultaneously**: a minimum score, a minimum recall count (recalled at least N times), and a minimum unique-query count (surfaced by at least N distinct queries). In other words: *nothing becomes long-term memory unless it was independently resurfaced, repeatedly, by different questions.*

**Verification before behaviour change — the strongest in this report:**

- **Provenance gate:** before the consolidation prompt is even built, candidates whose indexed provenance is untrusted or system-generated are structurally excluded — a direct defence against consolidating injected or tool content into permanent memory. Tool output, web content, and non-owner turns are likewise excluded from the ingestion path.
- **The model returns operation decisions, not prose.** A tool-free completion chooses additions, merges, and supersessions against current long-term memory; a deterministic writer then applies them using each candidate's bounded, sourced entry. A rewrite is accepted only if it preserves prior entries within a configured loss fraction, includes every promoted candidate's source reference, and stays within the file budget.
- **Pre-image + fallback:** the previous long-term memory is stored before any change; if the model is unavailable or the rewrite fails validation, it **falls back to the previous append-only promotion path** rather than failing or forcing the rewrite.
- **Audit surface:** a "Dream Diary" gets counts and short diff-style highlights of what was added, merged, and superseded, plus per-phase reports. Crucially, **the diary is explicitly not a promotion source** — diary and report artefacts are excluded from promotion, so the agent cannot dream something into the diary and then "remember" it as fact. Only grounded memory snippets can promote. Diary entries are also generated in a fresh context, with no session retained and no chat reply delivered.
- **Scheduling:** a single managed scheduled job per sweep, deduped across workspaces; older published docs give a daily 03:00 default, with per-phase schedules in some versions. **Version drift warning:** the docs-site version describes dreaming as opt-in, while the current main-branch doc says enabled by default. Check the version you install. The docs explicitly cite sleep-time compute and Generative Agents as their informing research.
- **Ingestion discipline:** only *interactive* sessions are eligible for the dreaming corpus — scheduled, heartbeat, subagent, and unknown sessions are excluded — and recalled context is stripped so recalled snippets cannot be re-learned as new memories.

**Maturity: production-credible, very actively developed, huge user base** — with the standard caveat for a project moving this fast (behaviour changing between doc versions, and a large attack surface inherent to an always-on assistant with host tool access; its own README warns to read the security and sandboxing guides before exposing it).

**Derivative:** a one-star archived port of this algorithm to another agent framework — deterministic scripts do the scoring (promotion at a high score threshold with signal and diversity minimums), a nightly scheduled job runs a model agent that rewrites promoted candidates, writes a diary, and sends a report. Useful as readable reference code for the algorithm; itself abandoned.

## The small literal implementations

**Anima — the most literal "sleeping agent," and the least mature.** ~10 stars, 2 commits, no releases. Roughly 1,700 lines of dependency-free Python, a small local model on a laptop, one database file.

- An always-on daemon with an arousal-based heartbeat (fast ticks under stimulation, slowing when idle), proactive speech, and self-set goals; state survives process death.
- **Sleep trigger: a fatigue accumulator** — when sleep pressure crosses threshold *and* the user is idle, it enters an **interruptible** sleep cycle: salience tagging → deep consolidation (episodes into semantic gists) → reflection → **REM dreaming + insight mining** → decay and forgetting → **self-model rewrite**.
- Dreams that do work (its claim): importance-weighted random memories are recombined at high temperature into free-associative narratives, then **mined for insights that join long-term memory** as a distinct memory type (episodic / semantic / reflection / **dream / insight** are separate classes).
- Forgetting: retrieval scores recency × importance × relevance; during sleep, decay archives weak memories (recoverable) then purges them. The versioned self-model — its identity — is rewritten each sleep "from lived experience only" and loaded into every waking thought. A separate model slot can route latency-insensitive sleep phases to a larger model while waking thought stays cheap — the heterogeneous-model trick, independently re-derived.
- **Maturity: existence proof, not a dependency.** Read its sleep module for ideas — the fatigue-plus-idle dual trigger, dream/insight as quarantined memory types — don't adopt the codebase.

**llm-sleep — a "dream emulator" proof-of-concept with the best safety gate in the small-project tier.** ~3 stars, MIT, Python. Self-described in its own README: *"a proof of concept, not a production system."*

- One "night" is repeated cycles of seven per-stage model calls, each with its own prompt, temperature, and routable model: drift (select fragments) → spindle (cluster/tag) → deep (compress episodes into semantic facts and rules) → REM (high-entropy narrative recombination) → nightmare (conditional) → lucid (goal-directed rehearsal) → dawn reflection (a strict-JSON plan). REM lengthens each cycle; deep shrinks.
- Replay selection is explicit math: salience = surprise + arousal + recency decay + an anti-forgetting boost for under-rehearsed memories + goal relevance.
- Nightmares as curriculum: adversarial scenarios targeted at the agent's competence frontier, triggered only by unresolved negative memories; every nightmare must output a recovery path.
- Morning reflection contract: the only schema-critical output — strict JSON with themes, insights, contradictions, skill gaps, and a consolidation plan (keep / compress / forget / train-on / value-changes) plus hints for the next night.
- **Safety gate (borrow this in spirit):** deep-stage facts **auto-apply** to semantic memory; skill changes are **pending human review**; value changes are **never auto-applied** — *"Dreams can propose; only waking review disposes."* No tool use or code execution during sleep at all.
- Storage and economics: append-only logs (episodic in; semantic, dreams, reflections out), roughly 8–14 model calls and about $0.01–$0.50 per three-cycle night depending on routing. Its evaluation plan is unbuilt — the README concedes that without a dream-vs-flat-replay A/B harness "this is well-engineered theatre."

**RemAgent — REM consolidation as a shared memory service.** ~2 stars, Apache-2.0, published as an installable package. Local-first, zero-vector (no embeddings): one database file of structured entity–attribute facts, exposed to any tool-server host, so several agents share one consolidated "brain."

- REM cycle: awake turns are buffered raw; the daemon then prunes ephemeral noise, extracts facts into the graph, **resolves contradictions by supersession** — the old fact is kept, marked inactive, with a pointer to its replacement (an enforced invariant: an update never erases knowledge) — and extracts operational heuristics.
- **Both trigger families, explicitly:** idle-triggered (dreams after a configurable inactivity period) or scheduled (session hooks / scheduler). Its own guidance: **nightly is the sensible scheduled default** — dreaming too often over a young store mostly re-processes the same entries.
- Auditability as a feature: every dream writes an audit row; a doctor command self-audits; if a consolidation response cannot be parsed, **the dream fails loudly and writes nothing**.
- **Maturity: small and new, single-maintainer, but unusually honestly documented.** A design reference for cross-agent shared memory and supersession, not a battle-tested platform.

**Brief / marginal literal implementations:**

- **A bicameral "dreamer" design (~5 stars):** a fast conscious model does no consolidation; a slow background model wakes when an idle timer exceeds a threshold, synthesises narrative arcs and entities from raw logs, and writes consolidated memories to a vector store. The current version has pivoted away from the model implementation to an abstract blueprint — cite the early report for the pattern, not the current code.
- **A "dream mode" label (~0 stars):** markets idle learning prominently; the README concedes the shipped implementation is **rule-based consolidation with no model call**, with model-powered dreaming only on the roadmap. A useful calibration example: in this niche, the label is cheap.
- **An opt-in dream mode in a small kit (~1 star repo, many commits):** while the machine is **idle *and* plugged in**, it replays the day's *signed* audit traces, distils lessons, **proposes (never auto-applies) memory patches** for human review, flags stale memories report-only, and emits a signed audit bundle plus a morning briefing; the scheduler **fails closed** when power state is unknown. The gating discipline is exemplary; the project itself is tiny and new.

## Not GitHub, but they define the term — closed vendor "Dreaming"

Include these so the reader isn't blindsided; neither is borrowable code.

- **A major vendor's managed-agents "Dreaming"** (announced May 2026, research preview, access-gated): a **scheduled, between-sessions** job — input is an existing memory store plus past session transcripts; output is a **new, reorganised memory store; the input store is never modified** (non-destructive by design). It merges duplicates, replaces stale entries with the latest value, and surfaces cross-session patterns. Operators choose automatic application or human review. A vendor-reported customer result (~6× task completion) is unaudited, single-customer, marketing-grade evidence.
- **Another major vendor's chatbot "Dreaming"** (first shipped April 2025; a V3 architecture in June 2026): a background process synthesises memory state from many conversations, including **temporal rewriting** ("going to a city in July" becomes "went to that city in July 2026" after the trip). Synthesised memories are reviewable and editable via a memory summary page. The vendor reports cutting the compute to serve dreaming roughly 5× to extend it to free users.
- **A hosted memory platform's "Dream"** (the open-source repo is ~68k stars; the Dream feature is platform-only and **not in the open-source SDK**, whose current algorithm is pointedly single-pass add-only — nothing overwritten): platform Dream = merge (duplicates folded into one canonical memory) and supersede (contradicted fact flagged outdated), both running on add, non-destructively, plus synthesis (higher-order "pattern memories") on a background schedule — weekly or daily by plan, gated on a minimum memory count.

## Adjacent always-on / overnight patterns

These do **not** implement sleep or dreaming. They contribute the mechanisms dreaming systems are built from.

**Generative Agents (2023) — reflection, the ancestor of all of it.** ~22.3k stars, Apache-2.0; research simulation code (agents in a game town), not a framework — but every system above cites its loop. Memory stream: an append-only natural-language log; retrieval scores recency × importance × relevance. **Reflection is not scheduled and not idle-triggered** — it fires when the sum of importance scores of recently perceived events exceeds a threshold, which worked out to roughly 2–3 reflections per agent per day. The agent generates salient questions, retrieves evidence, and writes higher-level inferences back into the same memory stream, forming recursive reflection trees. Ablations made reflection the single largest contributor to believable behaviour. **Borrowable:** importance-accumulation as a *trigger* (consolidate when there is enough significant material, not merely because the clock struck 03:00), and reflections as first-class, typed memories distinct from observations — several modern systems add the guardrail the original lacked: reflections and dreams must not be re-ingested as if they were ground-truth observations.

**Reflexion (2023) — in-line verbal reflection with an evaluator gate.** ~3.4k stars, MIT. Loop: actor attempts a task → an evaluator returns feedback → a self-reflection model converts the failed trajectory plus feedback into a short verbal lesson → the lesson is stored in an episodic buffer and prepended to the next trial. No weight updates — "verbal reinforcement learning." Paper result: 91% pass@1 on a coding benchmark vs. 80% for the strong baseline of the time. **Contrast with dreaming:** Reflexion is immediate and task-scoped; dreaming is deferred and cross-session. Its enduring lesson is about **verification**: its gains depend on a *real* evaluator signal; later re-analyses found self-evaluation without ground truth can *hurt* accuracy. A dream system whose reflection is judged only by the same model that wrote it inherits exactly this weakness.

**Voyager (2023) — skill accumulation with verification before storage.** ~7.3k stars, MIT. A game-world lifelong-learning agent — a demo, but its memory discipline is the strictest in this report. An automatic curriculum proposes the next task; an iterative prompting loop writes code for it, incorporating environment feedback and execution errors; a self-verification module checks completion. **Only on verified success is the program admitted to the skill library** — an ever-growing store of executable code, indexed by description embedding, retrievable in similar situations, and compositional. **Borrowable:** treat *procedural* memory (skills, runbooks, scripts) completely differently from *factual* memory — a dream may **propose** a skill overnight, but it should be **admitted only after it executes and passes a check**.

**A self-hosted agent with a background review + weekly curator (no "dreaming," but the closest shipped self-improvement loop at scale).** ~261k stars, MIT. After turns, a forked agent with a restricted memory-and-skills toolset decides whether anything should be saved as memory or as a **skill** (a Markdown skill file); complex tasks can be distilled into reusable skills, with optional write approval. A **curator** agent on a weekly cycle grades the skill library, consolidates related skills, archives dead ones, and writes per-run reports. The honest limit, noted by source-level analyses: the curator *organises* learned content and tracks usage — it does **not** measure whether a skill actually improves outcomes. Curation ≠ validation. Its ecosystem reached dreaming by plugin, not natively.

**A background-consolidation SDK (the boring, production-shaped version).** ~1.7k stars, MIT. It names the two formation modes every system here picks between: **hot-path** tools (the agent itself creates and searches memories mid-conversation) and a **background memory manager** with a reflection executor that **debounces** — a burst of activity collapses into one consolidated write per thread. It handles semantic, episodic, and procedural memory, where procedural means optimising the agent's own prompts from feedback. No sleep branding, no diary — a good reminder that the engineering content of "dreaming" is async extraction and consolidation over a store, with inserts and deletes explicitly toggleable.

**Autonomous coding agents for unattended runs.** Neither dreams nor carries memory between tasks in canonical form. What they contribute is the unattended-execution half: sandboxing, resumability, event-sourced state.

- One (~20.7k stars, MIT) turns an issue into a patch via a purpose-built agent-computer interface with guardrailed file viewing/editing and linter checks. Its loop is a single episodic trajectory: **no cross-session memory, no idle-time processing — each run starts fresh.** Borrowable: trajectory logging as the raw material a separate consolidator could later mine.
- Another (~92.7k stars, MIT) has re-centred on a self-hosted control centre marketed as turning coding agents into an **"always-on engineering team"** — multiple agent backends run locally, in containers, on VMs, or in cloud, with an automation server dispatching work **on schedules or webhook events**, and conversations whose workspace and persisted state **survive container replacement**. Borrowable: schedule/webhook dispatch plus durable conversation state as the *substrate*; you would still have to build the consolidation layer yourself.

**An always-on system with no daemon at all.** ~787 stars, MIT, a template repo (forks are deployments). The unit of deployment is a schedule line in a config file. Each tick spawns a fresh hosted CI runner, executes a **skill** (a single prompt file; dozens bundled), delivers output to chat channels, commits state and memory as files to git, and dies. No server, no process to keep alive — "always-on" as a sequence of short independent invocations. Its self-improvement loop: a cheap model scores every run; a health check detects failing skills and opens fixes; a research skill generates competing rewrites of other skills informed by their run logs. Caveats: single-maintainer, deliberately "no approval loops" (treat as a warning for unattended write access), and entangled with a crypto token in some skills. Borrowable: the **score-every-run + auto-file-issue + repair-after-N-failures** maintenance loop, and git-committed state as the simplest possible audit trail.

## Comparative synthesis

### Literal dreaming vs. generic always-on

| Project type | Literal sleep/dream phase? | What the "dream" does | Maturity |
|---|---|---|---|
| Letta (current harness) | **Yes** — sleep-time agents, now "dreaming" | Separate background agent/subagents rewrite shared memory from raw → learned context | **Production-credible** |
| OpenClaw | **Yes** — Light/REM/Deep | Gated promotion of short-term signals into long-term memory + a human-readable diary | **Production-credible** |
| Closed vendor "Dreaming" (×2) | Yes | Same consolidation job, hosted and closed | Production, but not borrowable as code |
| Hosted memory platform "Dream" | Partial — mostly hygiene | Merge/supersede on add; scheduled synthesis (platform only) | Production platform; OSS SDK does not include it |
| Anima | **Yes** — fatigue-triggered multi-phase sleep | Consolidation + dream generation + forgetting + identity rewrite | Toy / existence proof |
| llm-sleep | **Yes** — multi-stage night | Offline replay → semantic facts + a gated JSON consolidation plan | Proof-of-concept (self-declared) |
| RemAgent | **Yes** — "REM sleep cycle" daemon | Prune → extract → supersede → heuristics into a shared memory service | Small/new but packaged |
| Bicameral dreamer design | Yes (early version) | Idle-triggered slow-model synthesis into vector memory | Blueprint/research; code pivoted away |
| Label-only "dream mode" | Label only | Rule-based summarisation; model version is roadmap | Negligible |
| Daydreams | **No** | Nothing — the name is a factory function; summarisation is inline | Deprecated by maintainers |
| Background-review agent + curator | No (plugin adds it) | Background review fork + weekly skill curation | Production-credible as an agent; curation ≠ dreaming |
| Generative Agents / Reflexion / Voyager | No | In-simulation reflection / in-task verbal learning / verified skill library | Landmark research code |
| Coding-agent substrates | No | Unattended episodic execution; scheduling + durable state | Production-credible execution substrates |
| CI-cron agent template | No | Scheduled skills; scored runs; self-repair of skills | Niche but real, single maintainer |

### Patterns that recur

1. **Separate consolidation beats in-line reflection — and has won.** Every 2025–26 system moves memory work **off the foreground agent's critical path**, into a different process or agent that shares the store. The stated reasons repeat: foreground latency; foreground reliability (one agent doing conversation plus memory-tool calls does both worse); and the freedom to use a **stronger, slower, more expensive model** for consolidation. In-line approaches survive as *complements* — cheap capture and immediate lessons — not as the consolidation mechanism.
2. **Triggers: three families, often combined.** (i) **Clock/schedule** — a nightly sweep, a weekly synthesis, a weekly curator: simple, predictable, batches a full day's material (one small project explicitly recommends nightly for this reason). (ii) **Event/count** — after N agent steps, on context compaction, or when accumulated importance crosses a threshold: consolidation happens when there is *enough* material, regardless of the clock. (iii) **Idle/fatigue state** — fatigue plus user idle (interruptible), an idle timer, inactivity, idle-and-plugged-in: the most biologically faithful and the most operationally fiddly. A robust personal-agent design probably wants **idle-or-nightly, whichever comes first, with a minimum-material threshold** — no system surveyed implements all three cleanly.
3. **Memory rewriting vs. append-only: the field split, then hedged.** Pure rewriting gives a compact, current, in-context memory but risks silent loss and hallucinated "facts." Pure append-only preserves everything and pushes the mess to retrieval. **The credible 2026 systems hedge identically:** rewrite a small curated layer, but keep the raw layer untouched underneath and make the rewrite *recoverable* — pre-image storage with mandatory source references; a *new* store produced without modifying the input; a **git-backed** memory so every consolidation is a diffable, revertible commit; facts **superseded with pointers** instead of deleted. If you take one architectural rule from this report: **a dream may rewrite the index/summary freely; it may never be the only copy of anything.**
4. **Verification of dream outputs is the differentiator between serious and demo systems — and it comes in five grades:**
   - *None* — dream output writes straight to memory. Acceptable in a simulation; dangerous for a personal agent, because a confabulated "insight" becomes tomorrow's ground truth and then gets re-consolidated. (Several systems now explicitly guard against re-ingesting their own diary or reflections as evidence.)
   - *Evidence thresholds* — multi-signal score + recall-count + query-diversity gates + provenance exclusion. The dream can only promote what the waking agent independently kept needing.
   - *Structural validation* — the model proposes *operations*, deterministic code applies them; source references mandatory; a loss-fraction cap; fallback to append-only. Or: an unparseable consolidation fails loudly and writes nothing; an audit row per dream; a supersession invariant enforced in code.
   - *Review tiers by stakes* — facts auto-apply / skills pending human review / value changes never auto-apply; or automatic application *or* human-review mode; or an optional second-model review (weaker — a model reviewing a model, and the docs are honest that it is not human approval); or patches proposed, never auto-applied.
   - *Execution verification* — a skill enters the library only after the environment confirms success; in a weaker scored form, every run is rated and repeated failure triggers repair. **No memory-consolidation system surveyed applies this grade to factual memory** — there is no equivalent of a test suite for "the user now prefers this database." That gap is the open design problem.
5. **What the dream produces is converging:** (a) a rewritten curated memory, (b) a **human-readable audit artefact** (a diary, git history, audit rows, a morning briefing), and increasingly (c) **procedural artefacts** — skills. The diary-as-audit-trail pattern is worth copying even if nothing else is: it is how a human stays able to supervise a process that runs while they sleep.
6. **Economics are the original point, and they're favourable but conditional.** Sleep-time tokens are off the latency path, batchable, and can be spent on a better model; the paper's gains depend on **future queries being predictable from stored context** — true for a personal agent's recurring projects and preferences, false for one-shot novel work. Small projects cluster at cents per night; the expensive failure mode is high-frequency triggering over a small store, re-processing the same material.

### Production-credible vs. demos — honest ranking

- **Build on / run today:** the two production-credible dreaming systems (one if you want dreaming built in and accept API churn; the other if you want the most carefully gated consolidation and accept a fast-moving, high-privilege codebase); the background-review agent (if skills and self-improvement matter more than literal dreaming); the execution substrates and the CI-cron template (if the problem is unattended execution and scheduling, not memory).
- **Steal designs from, don't depend on:** the background-consolidation SDK; the shared-memory service (supersession + audit); the dream emulator (stage decomposition, salience formula, safety gate); the observer demo (observer agent + guidance-block pattern); Generative Agents (importance trigger + typed reflections); Voyager (verified-only procedural memory).
- **Read for inspiration only:** the literal sleeping agent (the fullest literal sleep architecture in the smallest codebase); the bicameral design's early report.
- **Avoid as foundations:** the deprecated naming-trap framework; the label-only project; the archived port; a per-issue coding agent for anything memory-related (it has none by design).

## Could not verify (Part 3)

Live-browser verification (the research browser failed for this run; all facts come from pages fetched through the web index); one project's dreaming defaults, which conflict between its own docs versions (the mechanics agree; the default on/off state should be checked against the exact release installed); vendor outcome claims, which are unaudited single-source reports; whether an early version of the deprecated framework contained an experimental idle routine (not present in the current codebase); and a rumoured coding-CLI "auto dream" feature, which could not be confirmed from the vendor's own documentation.

---

## Sources

All sources were read during the November 2026 research windows. Vendor pages and docs are primary; independent guides and repositories are labelled in the text where they carry a claim.

**Part 1–2, vendor:** the product launch post, product page, and engineering guide on the vendor's site; the subscription announcement; the product docs (get-started, FAQ, bots, skills/routines/automations, teams, deployment, computers, mobile, troubleshooting, chat/tagging pages); the changelog; the coding vendor's billing and admin help.

**Part 1–2, independent:** deep dives and guides (Flavio Copes; Paralect; Continuum Code; CodeWalkers; Layer3Labs), app-store listings, usage-limit reporting, a 67-job real-world migration log, a practitioner write-up on controlling the product with no API, connector summaries, and reality-check investigations of the trading claims.

**Part 3, primary repositories and docs:** Letta / Letta Code / sleep-time-compute paper code / the observer demo; the sleep-time compute blog and paper (arXiv:2504.13171); OpenClaw and its dreaming doc; Daydreams; Anima; llm-sleep; RemAgent; the bicameral dreamer repo; the label-only and opt-in dream-mode projects; Generative Agents (arXiv:2304.03442); Reflexion (arXiv:2303.11366); Voyager (arXiv:2305.16291); the background-review agent and its curator; LangMem; the coding-agent substrates; the CI-cron template; the hosted memory platform and its Dream pull request; and the two closed vendors' Dreaming announcements.

*End of report.*
