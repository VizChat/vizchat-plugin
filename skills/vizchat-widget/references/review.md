# Reviewing a widget

Follow this page as the last step of building, or when the user asks you to check a widget.

## 1. Get the machine-checkable findings

`check_widget` renders the most recently compiled version — run `compile_widget` first; without a build it fails with `invalid_content`. Locally, `vizchat widget check` pushes and compiles first. It renders the default snapshot and every demo page (including the dark variant), returning screenshots and findings grouped by dimension:

| Dimension | What it checks |
| --- | --- |
| Runtime correctness | Exceptions during render, reported errors, console errors, readiness timeouts, failed ops; "snapshot changed but the picture didn't", "op ran but the snapshot didn't change" |
| Interfaces | Capabilities only through the SDK and declared dependencies: no requests to undeclared origins, no `window.parent` / `postMessage`, no direct `localStorage` / cookie access, no changes to the host DOM |
| Languages | All seven interface languages are present, keys match across languages, and each file really is in its language (not copied English); no UI strings in source outside i18n; no key paths show on screen when rendered |
| Theme | Colors use theme tokens; nothing becomes "invisible" in the dark variant compared with the light one |
| Visibility | The default snapshot is not a nearly blank box; no label in the default snapshot is set but invisible; no label that must show is crowded out |
| Performance | Size of the code (JS, CSS, HTML) and, counted separately, total size of the assets loaded on demand (models, images, wasm, fonts), first-frame time, time per demo op, memory after rendering, number of long tasks |
| Accessibility | Interactive elements are focusable and have readable names; text contrast reaches 4.5:1 |
| Code | Type checking; no `any` in the exported schema |

There is one finding per rule in the result: `severity` (`hard` / `judgement`), `suggestion` (how to fix it), and `occurrences`, which lists each hit's location,
description, measured value (`measured`, stating the comparison with the limit) and screenshot index (`image_index`); `hard_count` is the number of hard hits. Scenes carry only screenshots and timings;
the problems are all in the findings.

For a quick look at the picture use `render_widget` (locally `vizchat widget render`); it only renders and gives no full review: problems are in each scene's `errors` /
`warnings`, and `ops` lists only the ops that failed or ran without changing the snapshot. When no screenshots are attached (your environment can't read images), judge from the text report and measurements.

## 2. Then look at what needs judgment

- Defaults hold for "a read-only presentation where the reader doesn't interact": labels are visible by default, not on hover;
- Proportions in the screenshots work: icons against the text beside them, buttons against tick labels, data points against line widths. **Look at both the editable and the read-only state** — toolbars and the like appear only when editable,
  and `check_widget`'s screenshots show the read-only presentation, so open the editable state on the canvas yourself (how to write the sizes is in the styling guide's "Sizes on the canvas");
- The default snapshot's dark screenshot: are text, borders and backgrounds all still legible in the dark variant — hard-coded interface colors give themselves away here;
- Go through the compile result's `warnings` (fixed font sizes and the like) one by one: fix the slips, keep what's deliberate;
- The content fills the frame: in `check_widget`'s screenshots, does the content take up only a corner with the rest empty (the cover is exactly this picture's frame; see "Layout" in the demo guide);
- The default snapshot shows at a glance what the widget is for: an author importing it, an agent creating it and its card on Discover all see it first. Where only the author can write the content (a cover, body text, code),
  draw a placeholder in every context (muted text, dashed outline) that says what goes there, without passing itself off as the author's content;
- Ops, picture, and description agree: what the schema's `describe`, the docs, and op names promise matches what is drawn;
- Op granularity and naming: one op does one thing, and its name says what it does;
- The snapshot schema is serializable, minimal, with self-explanatory field names;
- Empty, loading, and error states all have a visible presentation; config option names and defaults match an ordinary user's common sense;
- Does the demo show this widget's main capability; every page shows its value; one real topic, no op names in the narration, math written as formulas, a background. Go through the compile result's
  "ops not demonstrated" one by one: add the ones the walkthrough has a reason for; editing ops need not be added.

## 3. Make a decision for each finding

**Hard items** are fixed directly, no choice — they break the widget for other users or make it unsafe, and they also block listing: exceptions during render, reported errors, readiness timeouts, failed ops;
i18n keys missing at runtime (the UI shows key paths); unauthorized interface use (`window.parent` / `postMessage`, requests to undeclared origins).

`widget.strict_host` is a note and does not block publishing: the widget evaluates strings as code at runtime (`eval`, `new Function`) or compiles WebAssembly. It works in VizChat;
embedded in hosts that follow the MCP Apps default CSP (in AI chat apps) it shows a placeholder with "Open in VizChat". Remove it only when the user cares about those hosts: if the reported source file is in a dependency,
upgrade or replace that dependency (when choosing dependencies, avoid libraries that work by eval, such as runtime template compilation or expression evaluators); otherwise just mention it in your report.

Every other finding gets one of three decisions:

| Decision | When | What to do |
| --- | --- | --- |
| Fix | The fix is clear, doesn't change the widget's intended behavior, and is cheap | Change it directly, then check again |
| Accept | There is a sound reason: the content itself needs it, it matches personal preferences, the nature of the widget dictates it (a full-screen 3D scene has no "alignment") | Give the reason when you report |
| Ask the user | It involves the user's intent or taste, personal preferences conflict with the standard, fixing it changes behavior, or you're unsure | See below |

When you **ask the user**, merge similar findings into one question instead of interrupting item by item: say what kind of problem it is and where it appears, offer two or three options with their consequences, and add your recommendation. Example:

> In the dark variant, 3 pieces of secondary text have low contrast (about 3:1). Options: A. switch to `text-muted-foreground`, clear in both variants; B. keep the current brand color, slightly dark in the dark variant.
> I recommend A.

**Decisions are not recorded per finding**: reviews are not stored, so a later check raises the same judgement findings again — follow what you and the user already settled in this conversation instead of asking again.
When the user makes a choice of taste, ask whether to save it to personal preferences; if they agree, `update_preferences` (density and narration length go in their own fields, everything else in `instructions`);
every later turn then follows the preference.

## 4. Report

Tell the user what you fixed, what you accepted (with reasons), and what still awaits their decision. The publish job runs the same review again on the content being published: findings that need judgment appear in the publish summary and don't block publishing; unfixed hard items make the publish fail and prevent listing.
