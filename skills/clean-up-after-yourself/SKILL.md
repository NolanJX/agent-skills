---
name: clean-up-after-yourself
description: "Take stock of the temporary changes left behind in this session, then undo the ones the user confirms."
disable-model-invocation: true
---

1. **List the temporary changes.** Find the changes you made in this session (anything you created, modified, deleted, started, or stopped) that are still in effect but shouldn't remain after the session. List them along with exactly how to undo each one. If you're unsure whether a change is temporary, list it anyway and say so.

   **Done when**: You've checked every change you made in this session to see whether it's temporary.

2. **Check with the user.** Show the user the list and ask which changes to undo. If they correct the list, update it and ask again, repeating until they confirm without further corrections.

   **Done when**: The user has confirmed which changes to undo.

3. **Undo only the confirmed changes.** If an attempt to undo a change fails, or you find a temporary change that isn't on the list, stop and ask the user before doing anything else.

   **Done when**: Each confirmed change has been undone and verified by checking the current state, or handled according to the user's decision.
