---
name: bug-fix-strategies
description: "Identify a bug's root cause and the class of bugs that share it, then propose three fixes: a redesign, a sweep, and a patch."
disable-model-invocation: true
---

1. **Find the bug class.** Start from the bug's immediate cause and use first-principles reasoning to trace it back to the root cause that defines the bug class. For example, when a single quote breaks a SQL query, framing the bug class as "special characters aren't escaped" leads only to better escaping, while framing it as "data and code share one string" leads to a design that keeps the two apart.

   **Done when**: You've defined the bug class by its root cause and pinpointed the part of the current design where the root cause lives, whether in code, architecture, infrastructure, or tooling.

2. **Draft the three fixes.** For each tier, describe a concrete fix and its scope of change:
   - **Redesign**: Change the part of the current design where the root cause lives, eliminating the root cause.
   - **Sweep**: Fix the whole bug class within the current design; the root cause remains.
   - **Patch**: Fix only this one bug, or mitigate its symptoms; the root cause remains.

   Check each fix's tier with two questions:
   1. Does it eliminate the root cause from the current design? If so, it's a redesign.
   2. If not, does it target the whole bug class or this bug alone? If the whole bug class, it's a sweep; if this bug alone, it's a patch.

   If a fix lands in another tier or between tiers (for example, it eliminates the root cause from only part of the current design, or covers only part of the bug class), adjust it to fit its intended tier.

   **Done when**: All three tiers have a fix with its scope of change, and each fix lands in its intended tier.

3. **Check the bug class with the user.** Present the bug class and the three fixes neutrally, without recommending a tier, and then ask whether the bug class is accurate. If it isn't, restate the bug class with the user's correction and ask again, repeating until the user confirms it. Once the user confirms a corrected bug class, redo step 2 for it and present the revised fixes neutrally, without recommending a tier.

   **Done when**: The user has confirmed the bug class you first presented, or you've presented the revised fixes for the corrected bug class.

If you're unsure whether you've reached the root cause or assigned a fix to the right tier, consult [EXAMPLES.md](EXAMPLES.md).
