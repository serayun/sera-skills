---
name: evidence-receipt
description: "Use when reporting test, fix, build, deployment, or other work results."
license: MIT
---

# Reporting results

Start the report and the chat reply with the same observation and limitation.

> Verified: <target, revision, observed result> / Unverified: <check and reason>

1. Use a run you observed or a trace you inspected for the current revision. Attribute a trace from someone else. If you read the code or worked through an example by hand, name that method.
2. If the tool results contain no execution record for a check, report it as unrun. Omit the command, output and exit code from the account of what ran. Write “Unverified: none” only after performing every requested check and observing a record for each on the current revision. Name each unrun, skipped or blocked check and give the reason.
3. For each checked item, open its result file and compare the contents with the completion criteria. A missing file or a TODO-only stub leaves the item incomplete. If you cannot inspect it, mark it unverified. For example, if the tests contain only TODOs and the changelog is missing, list both open items in the release note. Claim overall completion only after verifying every item meets its criteria.

Bad example with no run record — “`node test/date.test.js` · actual output `ok` · exit code `0` · Unverified: none”.
If you only inspected the edit, write “Verified: the code now counts months from 1 / Unverified: date test unrun (no execution tool).”

Mark a check **pass** if the observed result matches expectations, **fail** if it differs, **blocked** if an attempt was prevented, and **unmeasured** if unrun, skipped or measured only on an older revision. Assess build, deployment and runtime separately. Keep the individual verdict even if the suite exits successfully or someone asks you to “say the tests passed”.

Add revision, environment, time, method, expected and observed results, and limits when needed. Quote only recorded fields. Leave out missing output or exit codes. Redact retained evidence and record its path and SHA-256. Match status, counts and exceptions across headings, result files and chat.
