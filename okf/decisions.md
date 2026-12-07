---
type: Policy
description: Design decisions evident in coupon-stack code and AGENTS.md.
tags: [decisions, safety]
generated: { by: claude-code, at: 2026-12-07 }
---

# Decisions

- Single file, zero dependencies, `@grant none`. No server and no discount API.
- Broad `@match *://*/*` on purpose; the chip is gated on a detected promo field or a host-scoped code.
- Dry run first. Applying is user-triggered and capped at 8 attempts.
- Success is claimed only from visible page feedback. Otherwise the log says to verify the order total.
- Global hotkeys are guarded by `isTyping()` because the script types into inputs.
- Stacking is a separate, opt-in action (**3 · Stack pair**) and uses a different tier for slot 2.
- Three tiers only. New tiers need a README note.
- Install steps live in the shared userscript install guide, not here.
