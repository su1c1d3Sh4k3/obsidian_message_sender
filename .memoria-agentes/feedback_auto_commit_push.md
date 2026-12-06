---
name: Auto commit and push on every change
description: Always commit and push to production (master) after making any code changes
type: feedback
---

Always commit and push to master after every code change, without asking.

**Why:** User wants changes deployed immediately to production. No need to confirm before pushing.

**How to apply:** After finishing any edit (even small fixes), stage the changed files, commit with a descriptive message, and `git push origin master`. Do not wait for the user to ask.
