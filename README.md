# Gemini Toolbox

A collection of reusable skills for Gemini and Antigravity focused on triaging, prioritizing, and summarizing Gmail inboxes safely and concisely.

## Skills Included

| Skill | Language | Description | File |
| --- | --- | --- | --- |
| `gmail-priority-digest` | English | Scans recent Gmail threads over a requested timeframe (`1d`, `7d`, `30d`), filters noise, groups repetitive alerts, masks secrets/PII, and returns a prioritized digest with direct Gmail links. | [`skills/gmail-priority-digest/SKILL.md`](./skills/gmail-priority-digest/SKILL.md) |
| `gmail-priority-digest-ua` | Ukrainian | Same prioritized Gmail digest workflow, with all headings, category labels, and summaries strictly formatted in Ukrainian. | [`skills/gmail-priority-digest-ua/SKILL.md`](./skills/gmail-priority-digest-ua/SKILL.md) |

## How the Gmail Digest Skills Work

1. **Timeframe Scoping:** Supports custom windows (`newer_than:1d`, `newer_than:7d`, `newer_than:30d`) and defaults to the last 7 days when unspecified, excluding spam and trash.
2. **Full Message Hydration:** Reads full plain-text bodies (`gmail:batch_get_messages` / `gmail:get_thread`) rather than relying only on truncated snippets.
3. **5-Tier Prioritization:**
   - **Tier 1 — Security & Account Access:** Login alerts, 2FA/password changes, suspicious activity, bank/server warnings.
   - **Tier 2 — Accounting, Tax & Financial:** Invoices, tax notices, accountant emails, ZUS/VAT/PIT filings, bank statements, payment failures.
   - **Tier 3 — Government & Official Legal:** Municipal, national, visa/residency, court, or postal notices.
   - **Tier 4 — Direct Personal & Work Action Items:** Messages from people, clients, or services requiring a reply, signature, or deadline action.
   - **Tier 5 — Routine Updates & Grouped Notifications:** Shipping updates, calendar invites, and clustered notifications with counts (e.g., `GitHub notifications (14 emails)`).
4. **Privacy & Secret Masking:** Redacts passwords, 2FA/OTP codes, PINs, API keys, recovery links, and masks IBANs, card numbers, tax/PESEL/passport IDs, and home addresses.
5. **Curated Promotions:** Surfaces 2–5 genuinely relevant offers in a dedicated final section without cluttering priority items.
6. **Direct Links Only:** Links directly via `viewUrl` without exposing raw internal thread or message IDs.

## Prerequisites

Both skills require a Gmail integration / MCP server exposing the following tools:
- `gmail:list_threads` or `gmail:search_threads`
- `gmail:batch_get_messages`
- `gmail:get_thread`

## Installation

### Option 1: Antigravity CLI (`agy`)

Install the full repository as a plugin:

```bash
agy plugin install https://github.com/DmytroLukianov/gemini-toolbox
```

### Option 2: Project Workspace

Copy one or both skill folders into your project's `.agents/skills/` directory:

```text
.agents/skills/
├── gmail-priority-digest/
│   └── SKILL.md
└── gmail-priority-digest-ua/
    └── SKILL.md
```

### Option 3: Global Skills Directory

Copy the desired folder(s) from `skills/` into your global skills directory (for example, `~/.gemini/skills/`).

## Example Prompts

- *"Summarize and prioritize my Gmail messages from the last 7 days."*
- *"Check my inbox for the last month — focus on security alerts, tax/accounting, and government notices."*
- *"Зроби пріоритетний дайджест моєї пошти Gmail за останній тиждень."*

## Repository Structure

```text
gemini-toolbox/
├── .gitignore
├── README.md
├── plugin.json
└── skills/
    ├── gmail-priority-digest/
    │   └── SKILL.md
    └── gmail-priority-digest-ua/
        └── SKILL.md
```
