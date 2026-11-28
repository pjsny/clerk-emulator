---
"clerk-emulator": patch
---

Mark session tokens with Clerk's session `cat` header, so `@clerk/backend` 2.33.9+ and 3.16.9+ accept them instead of rejecting them as `token-type-mismatch`.
