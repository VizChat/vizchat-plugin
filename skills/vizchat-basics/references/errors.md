# Error codes, self-correction and operations that need confirmation

Every failure has the same shape: `{code, reason?, message, hint, retryable, doc_url?, errors?}`. Decide the next step by `code`;
`reason` is only a finer description; `errors` points to each location (`file` + `line`, or `path`).

| `code` | What to do next | Retry |
| --- | --- | --- |
| `invalid_argument` | Fix the arguments and call again. | no |
| `client_outdated` | Upgrade the CLI, then run the command again. | no |
| `auth_required` | Sign in or re-authorize, then retry. | no |
| `invalid_content` | Fix the content listed in `errors`, then retry. | no |
| `confirmation_required` | If the host resumes the operation automatically, stop and wait for the result without calling again. If the tool hands confirmation back to the caller, follow its hint and repeat the same call with the same arguments only after the user approves. Add local acknowledgements (`--yes`, `--acknowledge-*`) only after the user agrees. | no |
| `unavailable` | Retry later; if it keeps failing, tell the user. | yes |
| `permission_denied` | Check the target. If it belongs to someone else, is unlisted, or is outside the granted scope, tell the user. | no |
| `not_found` | Check the reference; list or search first, then retry. | no |
| `conflict` | Re-read the latest content before changing it again, or pick another name. | no |
| `merge_pending` | Merge the pending changes first. | no |
| `quota_exceeded` | Tell the user (top up credits or free storage); do not retry. | no |
| `rate_limited` | Stop retrying this today and carry on without it. | no |
| `notes_pending` | Review the listed community notes (list_widget_notes, then review_widget_notes), then publish again. | no |
| `local_required` | Tell the user this can be done in a full local environment and explain how, following `hint`. | no |
| `internal` | Tell the user. | no |

For these `reason`s from local `vizchat` commands, follow the table below; it takes precedence over the general advice for the `code`:

| Error | Exit code | What to do next |
| --- | --- | --- |
| `confirmation_required` (`reason: take_over_required`) | 5 | The folder is bound under another account, or doesn't record where it was bound. Tell the user the original binding from `message` and the `localChanges`; once they agree, rerun with `--take-over`. To keep a copy in both places, copy the folder and register the copy |
| `conflict` (`reason: sync_paused`) | 9 | The user paused sync for this folder in the desktop app; this round synced nothing. Tell the user the changes are still on this computer and not in the cloud, and let them decide when to resume; don't run `workspace resume` yourself or sync around the desktop app |
| `confirmation_required` (`reason: confirm_in_desktop`) | 5 | Resuming found local changes to push, delete or reconcile, so sync is still paused. Tell the user the counts in `message` and ask them to choose Resume sync in the folder menu of the desktop app and confirm; don't retry |
| `conflict` (`reason: binding_elsewhere`) | 9 | The folder is bound on another server, so it doesn't sync here. Tell the user; don't add `--take-over` on your own to register it here |
| `permission_denied` (`reason: binding_other_account`) | 7 | The folder belongs to another account on the same server, so the signed-in account can't sync it. Tell the user both accounts from `message` and let them choose between signing in as that account and registering the folder to the current one; don't add `--take-over` on your own |
| `conflict` (`reason: connected_to_other_account`) | 9 | The desktop app on this computer has this folder connected for another account; a folder can be connected for only one account, and `--take-over` does not override that. Tell the user to disconnect it in that account first. If that account no longer exists on the server (it was deleted, or a dev database was reset, and the desktop app marks it as needing sign-in), ask the user to switch to it in the desktop app and remove it from this computer on the sign-in page (the folders stay where they are). Or copy the folder and register the copy |
| `invalid_content` (`reason: dependency_cycle`) | 4 | A batch of widget folders depend on each other in a cycle; nothing was created. Fix the dependencies in the `package.json` of the folders in `cycle`, then rerun |
| `reason: batch_incomplete` | the highest among the failed folders; `code` follows it | Read `results[]` one by one: handle each `failed` one by its own `error`, then rerun it together with the folders `skipped` because of it |
| `conflict` (`reason: proposal_changed`) | 9 | The change proposal was updated after you reviewed it: run `list_proposals` again to look at the changes, then decide with the new `head_version` |
| `conflict` (`reason: base_unavailable`) | 9 | When syncing with the original, the version last synced to is no longer stored, so there is nothing to compare against. Tell the user; to catch up with the original, they can fork it again |
| `rate_limited` (`reason: feedback_rate_limited`) | 12 | Too much feedback of the same kind in a short time: combine what you want to say into one message and send it later |
| `conflict` (`reason: widget_exists`) | 9 | A widget with this name already exists in the cloud. To connect this folder to it, use `vizchat widget clone <slug> <dir> --merge`; otherwise register it under another slug |

Operations that require user confirmation (deleting, publishing, writing personal preferences) run only after approval. First check who resumes the operation:

- The VizChat web host handles chat confirmation cards. Stop and wait for the result without calling again. CLI commands that users run in an interactive terminal also wait and resume automatically.
- If the tool returns `confirmation_required` and hands confirmation back to the caller, use `hint` to tell the user where the confirmation page opened, or share the original link. Repeat the original operation with the exact same arguments only after the user says they approved or a background `vizchat confirmation wait <confirmation-url>` returns `approved`. The wait command only checks status.

The confirmation page is valid for one day. If it expires and the operation is still needed, request a new confirmation with the original arguments. If the user declines (`reason: denied`), accept their decision and stop. Never change arguments or switch tools to bypass confirmation. Get the user’s consent before adding local acknowledgement flags.
