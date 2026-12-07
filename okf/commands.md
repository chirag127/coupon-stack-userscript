---
type: Reference
description: Local commands for checking coupon-stack, with healthy output.
tags: [commands, checks]
generated: { by: claude-code, at: 2026-12-07 }
---

# Commands

No package.json, build or test suite exists.

## Syntax check

```sh
node --check coupon-stack.user.js
```

Healthy output: nothing, exit code 0. Verified 2026-12-07.

## Copy check

```sh
cmp coupon-stack.user.js coupon-stack-userscript.user.js && echo SAME
```

Healthy output: `SAME`. Verified 2026-12-07.

## Manual browser test

Install the script, open a cart with a promo box (or `example.com` for the demo seed), press `Alt+H`, run **1 · Dry run**, then **2 · Apply best**. Dry run logs `Dry run · N code(s) · M slot(s). No page change.` Not run here (needs a browser).
