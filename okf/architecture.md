---
type: Architecture
description: Structure and runtime flow of coupon-stack.user.js.
tags: [userscript, architecture, coupon]
generated: { by: claude-code, at: 2026-12-07 }
---

# Architecture

One IIFE in `coupon-stack.user.js`. Metadata: `@match *://*/*`, `@grant none`, `@noframes`, `@run-at document-idle`.

## Flow

1. `boot()` injects a style sheet, builds the panel and chip, and starts `routeTick()` every 1000 ms.
2. `routeTick()` runs on URL change. It shows the chip only if `hasField()` finds a promo field, or the user pool has a code scoped to this host.
3. A `MutationObserver` re-attaches the panel and chip if the page removes them.
4. `Alt+H` toggles the panel. The keydown handler returns early when `isTyping()` is true.

## Main functions

- `promoInputs()`: finds text-like `input`/`textarea` elements whose name, id, placeholder, aria-label or nearby text matches promo words. One slot per form or parent. `findApplyBtn()` picks the submit button.
- `poolFor()`: merges user codes from `localStorage` (`cps_user_pool_v1`) with `BUILTIN_POOL`. Subdomains inherit the parent host. User codes with `welcome|new|first` become tier `newcust`, others `promo`.
- `tryCode()`: sets the value with the native setter, clicks apply, waits `SETTLE_MS` (900 ms), and tests nearby text against `POS_RE` and `NEG_RE`. Result: `applied`, `rejected`, `changed` or `silent`.
- `sweep(mode)`: `dry` only renders the plan. `apply` tries up to `MAX_SWEEP` (8) codes in slot 1 and stops on `applied`. `stack` also tries a different-tier code in slot 2 if one exists.

## Tiers

| Kind | Color | Meaning |
|------|-------|---------|
| `newcust` | gray `#9aa0a6` | new-customer only |
| `promo` | amber `#f0b429` | retailer margin |
| `referral` | blue `#58a6ff` | referral |
