---
name: gmail-priority-digest-ua
description: Scan, filter, prioritize, and summarize recent Gmail messages over a requested timeframe (such as the last 1 day, 1 week, or 1 month) with output strictly in Ukrainian. Use when the user asks to check, triage, summarize, or digest recent emails, find important messages, or review their inbox for urgent items, security alerts, accounting/tax documents, government notices, and notable promotions. Requires Gmail MCP (or a Gmail integration) in order to use this skill.
---

# Gmail Priority Digest (Ukrainian)

Scan recent Gmail threads across a specified timeframe, filter out spam and low-value noise, group repetitive notifications, and present a prioritized summary in Ukrainian with direct Gmail links.

## When to Use

  - The user asks to check, summarize, triage, or digest emails from the last 1 day, 1 week, 1 month, or another recent period.
  - The user wants a prioritized overview of important emails (security, accounting, government) plus a separate section for interesting offers or promotions.

## Steps

1.  **Determine the Timeframe**
    
      - Identify the requested window (`newer_than:1d`, `newer_than:7d`, or `newer_than:30d`).
      - If the user does not specify a timeframe, default to `newer_than:7d` and note the window used.

2.  **Retrieve and Hydrate Threads**
    
      - Call `gmail:list_threads` or `gmail:search_threads` with `-in:spam -in:trash` and the timeframe operator (for example, `newer_than:7d -in:spam -in:trash`). Paginate with `pageToken` if `nextPageToken` is returned and the window requires complete coverage.
      - Do not rely solely on truncated `snippet` previews for important emails. Call `gmail:batch_get_messages` with `messageFormat="PLAIN_TEXT"` (up to 25 message IDs per call) or `gmail:get_thread` (`messageFormat="PLAIN_TEXT"`) for relevant messages so summaries reflect accurate dates, amounts, and actions.

3.  **Filter and Prioritize**
    
      - Exclude spam, trash, automated delivery receipts of zero consequence, and routine noise.
      - Rank remaining emails from highest to lowest priority using these tiers:
        1.  **Tier 1 - Безпека та доступ до акаунтів:** Login alerts, 2FA/password changes, suspicious activity, bank/brokerage security notices, or domain/server security warnings.
        2.  **Tier 2 - Бухгалтерія, податки та фінанси:** Invoices, tax office notices, accountant messages, ZUS/VAT/PIT filings, bank statements, and payment failures.
        3.  **Tier 3 - Державні та офіційні установи:** Municipal, national, visa/residency, court, or postal official notices.
        4.  **Tier 4 - Особисті та робочі завдання:** Messages from real people, clients, contractors, or services requiring a reply, signature, or deadline action.
        5.  **Tier 5 - Поточні оновлення та згруповані сповіщення:** Shipping updates, calendar invites, or recurring service alerts. Group repetitive emails from the same sender or topic into a single entry showing the total count (e.g., `Сповіщення GitHub (14 листів)`).

4.  **Mask Sensitive and Private Information**
    
      - **Never show passwords or secrets:** Never display passwords, temporary passwords, 2FA/OTP verification codes, PINs, API keys, or private recovery links in the summary. Replace them with `[ПРИХОВАНО]` or refer to them generically (e.g., «містить одноразовий код входу»).
      - **Mask private identifiers:** Mask sensitive personal or financial details such as full bank account/IBAN numbers, full card numbers, PESEL/TIN/tax IDs, passport/ID numbers, and full home addresses (show only the last 4 digits where helpful, e.g., `****1234`, or mask as `[ПРИХОВАНО]`).

5.  **Extract Interesting Promotions (Separate Final Section)**
    
      - From filtered promotional or newsletter threads (`category:promotions` or marketing senders), pick 2 to 5 genuinely relevant discounts, deals, or announcements tailored to the user's known interests rather than generic mass ads.
      - Keep this section strictly at the very end, separated from the priority list.

6.  **Format the Output (Strictly in Ukrainian)**
    
      - Write the entire response, headings, category labels, and summaries in **Ukrainian**, unless the user explicitly asks for a different language. Keep original email subjects or sender names intact (and translate/explain subject context in Ukrainian if helpful).
      - Present the prioritized list with the highest-priority items at the top.
      - For each item (or grouped cluster), include:
          - **Пріоритет / Категорія** (for grouped items, include the count)
          - **Відправник** (display name and/or address)
          - **Тема**
          - **Короткий зміст** (1-2 concise sentences in Ukrainian highlighting required actions, deadlines, or key amounts, with all passwords and private identifiers masked)
          - **Посилання** using the message or thread `viewUrl` formatted as a Markdown link (e.g., `[Відкрити в Gmail](viewUrl)`). Never expose raw internal IDs.
      - End with a `## Цікаві пропозиції та знижки` section listing the selected deals with sender, subject, short summary in Ukrainian, and `[Відкрити в Gmail](viewUrl)`.

## Gotchas

  - **Language rule:** Always deliver the digest in Ukrainian, even when the user triggers the skill with an English prompt.
  - **Never answer from snippets alone:** Always hydrate full plain-text bodies via `gmail:batch_get_messages` before summarizing financial, tax, government, or security details.
  - **Strict privacy & password protection:** Never output passwords, 2FA codes, PINs, or unmasked private identifiers (IBAN, card numbers, PESEL/IDs, full addresses) even if present in the email body.
  - **No raw IDs:** Never display raw thread IDs or message IDs in the response; always use the `viewUrl` returned by the Gmail tool.
  - **Keep noise out:** If a promotional email is generic or irrelevant, omit it completely rather than padding the final section.

