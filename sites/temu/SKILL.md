---
name: bowmark-temu
description: |
  Read Temu for your agent. Shop Temu: its shopping categories. Typed results through
  Bowmark, tested on a schedule, no Temu API key. Use when the user names Temu or a link to www.temu.com.
allowed-tools: mcp__bowmark__get_library, mcp__bowmark__run
---

# Temu through Bowmark

1. `get_library({ query: "www.temu.com" })` for the exact signatures.
2. `run({ script })` with one call, or several in `Promise.allSettled`:

```js
const temu = bowmark.providers.temu;
return await temu.listCategories();
```

Public, no sign-in: listCategories.

Install: see github.com/bowmark-ai/plugin. A key starts with 300 free runs.
