---
description: Publish my VizChat works - see what is ready to publish, then publish it after I confirm (boards together with their unpublished widgets)
---

Publish the VizChat works I have been working on.

1. Call `get_works_status` (locally: `vizchat works status`) and summarize the works whose suggestion is `publish_group`, `publish` or `fix_first`: what is ready, what has to be fixed first and why. If I named a work, look only at that one (`works`).
2. For each work I want out, draft one sentence of version notes from what changed (pass `works` to see `changed_files`), and tell me what will be published - for a group, every widget and library in `groups[].order` before the board - and that publishing cannot be undone. Wait for my answer.
3. Once I agree, publish: a group with `publish_board` and `with_widgets: true` (locally: `vizchat board publish <file> --with-widgets`), with the board's notes in `notes` and each widget's in `widget_notes`; anything else with `publish_widget` / `publish_board` and `notes`. I can still edit the notes on the confirmation page.
4. Poll the returned job with `get_job` until it ends (the same job ID tracks the entire board group) and tell me what was published, with links.

$ARGUMENTS
