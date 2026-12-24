+++
title = "Simple personal finance"
date = 2026-12-24
updated = 2026-12-24
+++

When your pay is a mix of cash and volatile stock, plus loans and scattered investments, a single 1% market swing easily outweighs most daily spending. At that point, tracking every receipt is a waste of time.

Here is the simple setup I use to keep my numbers clean, stress-test big decisions with AI, and ignore the noise.

---

## Planning vs. tracking

The one mental model worth keeping from my favorite budgeting app, YNAB[^ynab], is separating **planning** from **tracking**. Most people mix them up, which is why expense trackers rarely change behavior.

| Concept      | Time direction | What it does                                         |
| ------------ | -------------- | ---------------------------------------------------- |
| **Planning** | Forward        | Assigns current cash to future jobs before you spend |
| **Tracking** | Backward       | Records past spending to expose your real habits     |

They feed each other: past tracking shows which subscriptions to cut next month, and new plans show which bills or accounts I need to start tracking.

Without a forward plan, a big bank balance lies to me. I used to see extra cash sitting there and impulse-buy electronics or trips. Assigning money ahead of time exposes how much is already reserved for taxes, loans, and fixed bills, turning spending into an honest trade-off: do I want this one-off purchase more than my regular fun budget?

Unlike most software, a budget is not built to last. Life shifts, so I edit the plan from time to time and move on.

---

## Focus on the big stuff, not small details

The numbers that actually matter are housing, loans, taxes, and investments, not coffee receipts. Once I accepted that, I simplified how I run my budget:

- **Merge small categories:** Movies, music, and exhibitions all used to have their own budget categories. Now they live in one `Fun` bucket. Breaking them down just adds more busywork.
- **Reconcile with a catch-all:** With multiple credit cards and tiny charges like foreign transaction fees (~1.5% in Taiwan), hunting down every mismatch is not worth it. When the bill arrives, I reconcile to the exact balance so the account total stays 100% accurate, dump any small gap into an `Unknown` entry, and move on.

---

## Give AI clean numbers, then stress-test

When money and debt live across bank accounts, brokerages, and credit cards, the hard part of using AI for finance is not the prompt. It is getting **clean, complete numbers** into the context.

I feed my numbers to AI in three tiers, from lowest to highest effort:

1. **Direct connection via MCP[^mcp]:** For example, YNAB now has an MCP integration that connects straight to AI tools like Gemini. No more exporting files by hand just to ask a question.
2. **Easy exports (CSV/Excel):** Exportability is a real factor when picking financial platforms. I like those one-click CSV or Excel download buttons. Platforms that only give printable PDFs force extra extraction work and waste tokens on page decorations.
3. **A simple manual sheet:** Last resort for expenses with no digital records, like big purchases on 12-month cash installment plans. I log them in a Google Sheet and let the AI read it.

Once the AI sees the full picture, even a short one-line prompt gets sharp answers:

- **Cash-flow stress tests:** Catching blind spots early.

  > "Are my finances healthy? Should I sell stock now?"

- **Fun what-if scenarios:** Testing wild ideas without building a messy spreadsheet.

  > "If I buy a sports car, how bad would my finances get?"

  > "If my stock stays flat next year, will I be in trouble?"

---

## Takeaway

Plan your cash forward, keep your totals accurate, ignore the small details, and feed clean data to AI for the big decisions. Less stress, less work.

[^ynab]: "You Need A Budget", a zero-based budgeting app built around assigning every dollar a job.

[^mcp]: Model Context Protocol, a standard way for AI tools to connect directly to external apps and data sources.
