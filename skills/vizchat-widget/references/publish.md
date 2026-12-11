# Publishing

Publish only when the user explicitly asks. Publishing cannot be undone: once published, everyone can see and install it, and there is no "unpublish"; the draft stays, you keep editing it and publish the next version.

## Write the Discover text first

`description` and `keywords` in `package.json` and `src/docs.mdx` are the public text on Discover, written for the people who will use the widget:

- `description`: a one-sentence value proposition (for whom, solving what), ≤140 characters, no data structures or library names;
- `keywords`: one language per array (whatever language the user uses);
- `docs.mdx` has four sections in a fixed order; the Example's fields must exist in the snapshot schema (checked at compile time), with sample data close to real use; the body contains no implementation details (frameworks, libraries, data structures).
- Write the docs for the people who will use the widget by following them, so they can read and copy them:
  - **One example shows one thing** and reads in a dozen or so lines. To cover several uses, split `## Example` into `###` subsections, each opening with one sentence on what it shows, then a short yaml block;
    do not pile every field into one long example as a reference manual (the field list is what the Operations table and `.describe()` are for).
  - Each example stands on its own: every id it refers to is in the same block, so readers do not have to look elsewhere.
  - Examples must work as written: no placeholders like `'<workspace file ref>'`; write a valid value (for a file reference, a ref in uuid7 form with a trailing comment saying what it points to).
  - Comments only say what the code cannot (why, constraints) and do not repeat field names line by line. Pull rules that are easy to trip over into a short section after the examples instead of burying them in comments.
  - Code blocks longer than 30 lines are collapsed on the page (readers must click to expand the rest); write ` ```yaml open ` when a block really has to be shown whole.
- Write math in the prose as formulas: inline `$…$`, on a line of its own `$$…$$`; the page typesets them with LaTeX (`$(1, 2\sqrt{2})$`, `$\frac{\pi}{2}$`). Write a literal dollar sign in the prose as `\$`. A `$` inside code and backticks is unaffected — expressions the user copies into the configuration (`2*n - 1`) stay code.
- link and image addresses in `docs.mdx` may only be `https://` / `http://`, `mailto:`, site-absolute paths (`/…`) or in-page anchors (`#…`), and `href` / `src` are string literals; anything else (`data:`, `//host`, …) is rejected at compile time.

````
# <Widget Name>
<one-line positioning — not the same sentence as description; both show on the same screen>

## When to use
- Three bullets: in what situations to choose it over others

## Operations
<WidgetOperations widgetRef="<author>/<slug>" />   ← generated block; don't hand-write the op list

## Example
```yaml
content: …    # the top level is the snapshot's two keys, content / config
config: …
```
````

## Write one sentence of version notes

Each publish carries one sentence of version notes (`notes` of `publish_widget` in the cloud, `vizchat widget publish --notes "…"` locally, up to 500 characters): draft it from what this session did and which files changed, telling readers, users and remixers what is different in this version, not the internal process. It shows on the work page, and the original's notes also appear in the works overview of whoever forked it. The confirmation page lists it and the user can edit it there; the edited sentence wins. Publishing without it works too, and the work page then shows no notes. A republish that only changes the runtime takes no notes; the platform labels it.

When a widget is referenced by a board and should go out with it, use the board's group publish (`publish_board` with `with_widgets: true`, see `vizchat-board`): one confirmation covers the whole group, with no need to publish them one by one.

## Handle community notes before publishing

Other users' agents leave usage notes (community notes) when they use this widget. Before publishing a new version with changed source, every note the author has not yet reviewed must be handled one by one; otherwise publishing returns
`notes_pending` and lists those notes (republishing with the latest runtime only is not affected):

1. List: in the cloud `list_widget_notes(widget)`, locally `vizchat widget note ls <author>/<slug>`; the ones with `pending` true need handling. A widget that has never been published
   has no notes yet: the list comes back empty with `published` false, so just publish.
2. Decide one by one: if changing the widget (a default, a behavior) or its description (the schema's `.describe()`, `docs.mdx`) fixes it, make the change, get compile and check to pass, then delete the note;
   if it still holds and cannot be fixed, keep it (votes stay as they are; look again next version).
3. Write back: in the cloud `review_widget_notes(widget, decisions)`, locally `vizchat widget note review`; then publish as usual.
4. In your reply, tell the user which notes you kept, which you deleted, and what you changed for the deleted ones.

## Other people's changes and the original's new versions

Accepting a change someone submitted (`decide_proposal`) and syncing the original's new version (`sync_upstream_widget`) both change only the draft and do not publish: files only the other side changed are written straight into the draft,
and files both sides changed become pending merges. Publish as usual once merged; that version records which proposal or which version of the original it took in, the person who submitted it is told it was "merged",
and how many versions your fork is behind is counted from there.

## Depending on library drafts

When a widget depends on drafts of your own libraries (`npm:@vizw-draft/…@latest`), publishing it is a **joint publish**:

- First a plan: the libraries it depends on (and the ones those depend on) are published first, in order, and it comes last. Libraries whose draft hasn't changed since their last publish keep their published version and aren't republished; changed ones get a new version (only the last number goes up).
- One confirmation covers the whole plan: let the user see which libraries go first and at which versions — the libraries become public too, and that can't be undone. If the user didn't expect libraries to be published along with it, explain before asking them to confirm.
- Before anything is published, the whole plan is compiled once; if any step fails to build, nothing is published. Anything a library in the plan needs dealt with first (pending merges, community notes not yet reviewed, strings that look like secrets, no open-source declaration) keeps the whole plan from starting,
  and the error names the library: deal with it, or publish that library on its own first, then publish the dependent.
- They are published one by one, in order, and in the published versions the draft dependencies are replaced by released versions (`@vizw/…@^x.y.z`); the drafts themselves don't change, so you keep developing against the drafts.
- If it fails partway, the libraries already published stay published (that can't be undone) and the dependent isn't published: the result says which step didn't follow and why. Deal with it and publish the dependent again; libraries that haven't changed keep their versions and aren't republished.

## Cloud

`publish_widget(widget)`:

- the call needs the user's confirmation; a confirmation the user didn't expect is itself an interruption;
- The web agent and `vizchat widget publish` wait for the publication plan to finish. Query `get_job` only when the call returns a job handle without a final result.
  In a group, `joint.next` gives the next job ID, `joint.pending` means the next job is still being queued and you should poll the current job again, and `joint.error` means it could not start. The group succeeds only after the last publication succeeds.
- with pending merges it returns `merge_pending`: merge first, then publish;
- a string that looks like a secret blocks the publish: a real secret goes, read from configuration instead; a hit matching a known secret format has no `fingerprint` and can only be removed.
  A hit with a `fingerprint` may be a false positive (a public id, a content hash, a licence link): show it to the user, and only once they confirm it is not a secret add its `fingerprint` to `secretScanAllow` in the `vizchat` block of `package.json`, which lets only that string through;
- when the widget is a fork whose `LICENSE` is broader than the original's, it returns `confirmation_required` (`reason: license_widening`): this is the user's declaration about their own rights,
  so don't judge it for them — ask whether the original author gave permission, or none of the original content remains; only if they confirm, call again with `acknowledge_license_widening=true`
  (VizChat records the confirmation); otherwise change `LICENSE` back to the original's license or a stricter one;
- the publish job runs the same review as `check_widget` on the content being published: with hard items the job fails with `invalid_content`
  and `errors` lists each finding — fix them, re-run `check_widget`, then publish again; findings that need judgment are
  in the result's `review` and don't block;
- after publishing, tell the user the version number and link, and mention any undecided judgment findings in the result's `review`.
- the demo is published along with it as this widget's demo (an unlisted board), and the job waits for that too; its outcome is in `demo`: on `failed` the widget is live but the demo wasn't updated — tell the user why (they can retry the demo publish from My creations); `skipped` means the demo is taken down and wasn't updated.
- republishing after changing only the demo mints no new widget version (the version stays the same) and only updates the demo.

After publishing, the platform rebuilds the widget with newer versions before old versions of runtime packages such as the SDK are retired (same version number; the author can switch back to the old build on the widget page). If a rebuild fails the author gets a notification;
fix the source using the error in it and publish the next version as usual.

## Local

`vizchat widget publish`: first makes sure the cloud draft matches local (fast-forward push; if rejected, merge first with `vizchat workspace sync`), then publishes the cloud draft.
When it depends on library drafts, the local library directories are synced the same way first, and the command waits until the dependent is published (if the joint publish stops partway it returns `reason: joint_publish_incomplete`, saying which step didn't follow).

- use `--dry-run` first to see what will be published;
- a string that looks like a secret blocks the publish: a real secret goes, read from configuration instead; a hit matching a known secret format has no `fingerprint` and can only be removed.
  A hit with a `fingerprint` may be a false positive (a public id, a content hash, a licence link): show it to the user, and only once they confirm it is not a secret add its `fingerprint` to `secretScanAllow` in the `vizchat` block of `package.json`, which lets only that string through;
- when a fork's `LICENSE` is broader than the original's, the command returns `confirmation_required` (`reason: license_widening`): as in the cloud, ask the user, and only after they confirm they have the right
  re-run with `--acknowledge-license-widening`;
- publishing needs the user's own confirmation: when the command returns `confirmation_required`, the confirmation page has usually been opened in VizChat for the user already (`hint` says where; if not, give the link to the user);
  tell the user to check it and confirm, then rerun the same command unchanged — when to rerun is in the errors reference of `vizchat-basics` (if unsure, just rerun: before confirmation you get the same confirmation page).
  A confirmation covers this one run only — never click it on the user's behalf;
- synthesize the demo narration audio with `vizchat widget tts` (`--dry-run` lists the pages it would synthesize);
- the demo is published along with it as the demo, the command waits for that too, and `demo` in the result means the same as in the cloud;
- whether the source is public is declared by `vizchat.openSource` in `package.json` and applies per version: when it is `true`, this version's source goes public with the publish and can't be withdrawn. New widget templates are already open source (`openSource: true`, `license: Apache-2.0`, a `LICENSE` and `NOTICE` naming the author); tell the user before publishing that the source will be public, and remove `openSource` if they don't want that (no field means closed source).
  Change this declaration only when the user asks;
- the license is the `LICENSE` file at the package root (none means the Platform License: all rights reserved, forkable within VizChat), separate from whether the source is public. `license` in `package.json` must agree with it: when the file is MIT / Apache-2.0 / CC, write the same SPDX id; for the Platform License or a custom license, leave it out or write `"UNLICENSED"` (the Platform License may also be written as `"LicenseRef-VizChat-Platform-1.0"`) — if they disagree, publishing fails.
