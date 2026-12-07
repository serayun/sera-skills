---
name: parallel-handoff
description: "Use when several workers edit one project and their write scopes or dependencies may overlap."
license: MIT
---

# Coordinating edits

1. Record the task, owner, base revision (or file version), read/write scope, dependencies and acceptance check. Inspect the authorized task board, notes in the target file, current branch and uncommitted changes. “Cleaning up”, “in progress”, “정리 중” and “작업 중” reserve the stated scope. A missing lockfile or a silent owner does not release it.
2. Parallelize independent writes and dependencies. Have one owner sequence changes to shared files. Track dispatch, acknowledgement and actual execution separately. Label an unsent task packet as a draft.
3. On overlap, leave the shared file intact and **write the smallest usable proposal to a separate writable file**. For a timeout change, a one-line patch with the observed and requested values suffices. Include the target, base, when to apply (after release and comparison with the latest version), and how to check it. Reopen the proposal and give its path. If no separate file can be written, include the proposed change in chat and explain why it was not saved.
4. At integration, verify release, current base and diff. Preserve the other worker’s edits. Adapt and review the proposal if the base moved. Run the relevant checks on the combined candidate. Hand over changed paths, observed results, open work and the actual reviewer, identifying self-review. Merge, push or deploy only within the applicable authorization.
