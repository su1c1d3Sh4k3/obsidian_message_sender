---
name: Run Supabase migrations directly
description: Always run database migrations directly — never ask user to run SQL manually
type: feedback
---

Always execute Supabase migrations directly. Never ask the user to run SQL manually.

**Why:** User has full access and expects all changes (including DB schema) to be applied automatically.

**How to apply:** Try multiple methods until one works: `npx supabase db query --linked`, direct fetch to `/pg/query` endpoint, or a Node script using supabase-js. Always verify the result after execution.
