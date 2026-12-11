---
description: Update my published VizChat widgets and boards - see what has updates, then apply them in one batch after I confirm
---

Update the VizChat works I have published.

1. Call `get_works_status` (locally: `vizchat works status`) and summarize the works whose suggestion is `apply_update` (listed in `also` counts too): which works have updates and why. Mention anything marked `fix_first` that blocks them.
2. Tell me what `apply_updates` would do for this batch - widgets republished with the current runtime, board widgets moved to new versions where the data fits - and that publishing cannot be undone. Wait for my answer.
3. Once I agree, call `apply_updates` (locally: `vizchat works update --yes`) and report what started, what was updated, and what needs attention.
4. For each item in `needs_attention`, offer to fix it in my workspace (change the widget source or the board data), then publish as usual.

$ARGUMENTS
