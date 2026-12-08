# X Offer Eligibility Check

A Muse skill by [@Neonfpin](https://github.com/Neonfpin) for checking X (Twitter) posts about free trials, credits, programs and hackathons **before** applying or claiming anything.

福利帖先核查，再领取：先查官方条款和你的已有账号，确认能正规领，再提交。

## What it checks

- **The offer itself** — identify the actual program, provider and benefit; separate what the post author claims from what the provider officially states.
- **Eligibility** — residency, region, age, student/employer/membership requirements in the official terms.
- **Stacking limits** — whether the benefit can stack with a subscription or trial you already have, and whether it is once per person/account.
- **Hidden payment gates** — e.g. a redemption that only unlocks after the first successful payment, even when the entry step is a "free trial".
- **Auto-renew traps** — every subscription involved, including a course/platform subscription separate from the benefit itself.
- **Existing accounts first** — check whether an account you already have can use the benefit before registering anything new.

## How it acts

- Shows the exact details to be submitted and gets a clear yes before any application or registration.
- Stops at every payment / card-binding step; the user enters payment details themselves.
- Reports confirmation wording exactly as shown, and says plainly when no application number or timeline was given.
- States realistic odds when selection is competitive.
- After submission: optional email watch for the provider's reply, cancellation reminders before trials convert, and verification that saved payment methods were removed after cancelling.

## Files

- [`SKILL.md`](SKILL.md) — the skill instructions
- [`skill.yaml`](skill.yaml) — skill metadata
