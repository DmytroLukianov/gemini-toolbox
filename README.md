# Gemini Toolbox

A collection of reusable skills for **Gemini Web (`gemini.google.com`)**, Gemini CLI, and Antigravity focused on triaging, prioritizing, and summarizing Gmail inboxes safely and concisely.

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

- **Gemini Web (`gemini.google.com`):** Ensure the **Gmail / Google Workspace** app connection is enabled in your Gemini settings so Gemini can read your Gmail threads.
- **CLI / IDE Agents:** Requires a Gmail integration or MCP server exposing `gmail:list_threads` (or `gmail:search_threads`), `gmail:batch_get_messages`, and `gmail:get_thread`.

## How to Add to Gemini Web (`gemini.google.com`)

### Method 1: Upload `SKILL.md` (Recommended)

1. Download the `SKILL.md` file you want from this repository:
   - English: [`skills/gmail-priority-digest/SKILL.md`](./skills/gmail-priority-digest/SKILL.md)
   - Ukrainian: [`skills/gmail-priority-digest-ua/SKILL.md`](./skills/gmail-priority-digest-ua/SKILL.md)
   *(Or download the repository as a `.zip` / zip a single skill folder with `SKILL.md` at its root.)*
2. Open **[gemini.google.com](https://gemini.google.com)**.
3. In the left sidebar, click **Customize** (or **More** → **Customize**) and select **Skills**.
4. Click **Add / Create skill** and choose **Upload**.
5. Upload the `SKILL.md` file (or `.zip` bundle) and save — Gemini automatically reads the YAML frontmatter (`name` and `description`).

### Method 2: Create & Paste Manually

1. On **[gemini.google.com](https://gemini.google.com)**, open **Customize → Skills** and click **Create skill**.
2. Set the **Name** (e.g. `gmail-priority-digest` or `gmail-priority-digest-ua`) and **Description** from the frontmatter at the top of `SKILL.md`.
3. Paste the Markdown body (everything below the `---` frontmatter block) into **Instructions** and click **Save**.

### Using the Skill in Chat

- **Manual trigger:** Type `/gmail-priority-digest` or `/gmail-priority-digest-ua` in the Gemini chat box followed by your timeframe (for example, `/gmail-priority-digest last 7 days`).
- **Automatic trigger:** Ask naturally (e.g., *"Summarize and prioritize my Gmail messages from the last week"*), and Gemini will match the skill automatically based on its description.

## Other Installation Options (CLI & IDE)

- **Antigravity CLI (`agy`):**
  ```bash
  agy plugin install https://github.com/DmytroLukianov/gemini-toolbox
  ```
- **Project Workspace:** Copy the desired folder(s) from `skills/` into your project's `.agents/skills/` directory.
- **Global Skills Directory:** Copy the desired folder(s) from `skills/` into `~/.gemini/skills/`.

## Example Prompts

- `/gmail-priority-digest last 7 days`
- *"Check my inbox for the last month — focus on security alerts, tax/accounting, and government notices."*
- `/gmail-priority-digest-ua за останній тиждень`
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
