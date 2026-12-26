# Free Email-Validation Checklist — Dec 26

A practical audit for free email-validation and deliverability API tiers before signup depends on them.

## The eight checks

1. **Cap maths** — Bulk vs realtime checks; do retries, tests and duplicates count?
2. **What is checked** — Syntax, domain/MX, disposable, role-based, catch-all and mailbox signals.
3. **Accuracy** — False positives block real users; false negatives let junk through. Test both.
4. **Speed and bulk** — Latency, batch size, concurrency, timeouts and result expiry.
5. **Privacy** — Addresses stored, hashed, shared or used for training; retention and deletion.
6. **Compliance** — Consent and suppression; never email addresses you have no right to use.
7. **Integration** — Keys, rate limits, webhooks, SDKs and safe fallback if validation is down.
8. **Quota end** — Pause vs degrade to syntax-only vs bill; export results.

Daily free-tier checklists: https://t.me/day_method
