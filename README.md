# influencer-email-triage

An anonymized Agent Skill for daily influencer collaboration email triage. It sorts unread outreach into an A–G priority queue, supports one-by-one operator review, then batch-executes replies, labels, and read-state updates.

**中文摘要：** 面向 DTC / 电商品牌红人营销团队的 Agent Skill。每日整理未读合作邮件，按 A–G 分拣，逐封审阅后批量回复、打标签并更新已读状态。仓库内文档已脱敏，仅含通用占位符。

## Features

- **Daily A–G sorting** — Collect unread collaboration mail and rank it A through G (newer first within each category)
- **Auto-exclusion rules** — Skip prior no-collab senders, over-threshold quotes, previously skipped mail, and decided-but-not-yet-executed items
- **One-by-one review cards** — Show progress, original text, translation, and attachment images; record decisions only
- **Mid / end-of-queue batch execution** — Apply recorded decisions as thread replies, labels, and per-message read updates
- **Customizable reply templates** — Gifted collab, quote request, polite decline, and order-submitted templates with placeholders

## Configuration overview

Before use, replace placeholders in `SKILL.md` with your own values. Examples below are format-only, not real accounts.

| Placeholder | Purpose | Example |
| --- | --- | --- |
| `<BRAND_NAME>` | Brand name in replies | Example Brand |
| `<SENDER_NAME>` | Outbound signature name | Alex |
| `<SENDER_EMAIL>` | Collaboration inbox | collab@example.com |
| `<BRAND_WEBSITE>` | Brand site | https://www.example.com |
| `<BRAND_INSTAGRAM>` | Official social handle to exclude | @examplebrand |
| `<PRODUCT_COLLECTION_URL>` | Default product selection link | https://www.example.com/collections/featured |
| `<BRIEF_PDF_PATH>` | Default collaboration brief attachment | briefs/collaboration-brief.pdf |
| `<NO_COLLAB_LABEL>` | No-collaboration label | 不合作 |
| `<MAX_QUOTE_THRESHOLD>` | Auto no-collab quote ceiling | 2000 |
| `<DEFAULT_QUOTE_REQUEST_OPTION>` | Default quote-request review option | Ask for rate for one try-on reel + 30-day whitelist |
| `<TIMEZONE>` | Display / schedule timezone | Asia/Shanghai |
| `<DAILY_SORT_TIME>` | Daily auto-sort time | 08:00 |

Optional category links and send mode (`direct` / `preview`, plus `excluded_drafts`) are documented in `SKILL.md`.

## Using `SKILL.md`

1. Open [`SKILL.md`](./SKILL.md) — the full Agent Skill specification.
2. Replace every `<PLACEHOLDER>` with your brand configuration. Keep published copies anonymized if you redistribute the skill.
3. Point your agent or skill loader at this file (or copy it into your skills directory per your runtime’s conventions).
4. Run the daily sort → one-by-one review → batch execution flow described in the skill.

Core rule: **review only records decisions; batch execution is when replies, labels, and read state are applied.**

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

Do not commit real brand credentials, inbox addresses, or personal data into this repository.
