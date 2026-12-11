# Manual edits on the canvas

## What they are

Users can change the text and numbers inside widgets directly on a storyboard's canvas (double-clicking a table cell, a chart title, a value on an axis, or using a widget's own editing UI), and can also add widgets or delete widgets and edges. The edits take effect at once and are held in a `canvas_manualEdits` on the slide where they were made:

```yaml
- id: manual-edits-s5            # at most one per slide; the id derives from the slide id
  operation: canvas_manualEdits
  args:
    widgets:
      t:
      - {ptr: '/content/rows/[id=r0]/cells/c3', value: '$O(\log n)$', was: '$O(1)$'}
      - {ptr: '/content/rows/[id=r0]/cells/c0', value: 'Self attention', was: 'Self-attention', locale: en}
    added:                       # widgets added on this slide
      note-1: {widgetType: vizchat/text, position: {x: 120, y: 640}, width: 480, height: 120, snapshot: {...}}
    removed: [legend]            # widgets no longer shown from the end of this slide
    removedEdges: [effect-edge-a-b]   # edges not shown on this slide
```

- `widgets`: content edits, each saying "at the end of this slide, this field of this widget has this value". `ptr` points to a field in the widget's snapshot, `was` is the value before the edit (for explanation only), and an entry with `locale` was made in that language's view and shows only in that language.
- `added`: added widgets, with the same fields as `canvas_createWidget`; the user's later edits to them are merged in here, not recorded as separate content entries.
- `removed`: no longer shown from the end of this slide; later slides' reuse of it is hidden too, earlier slides are unchanged.
- `removedEdges`: edges are declared per slide, so this affects only this slide.

It is a holding place, not the presentation's real form: the edit applies only from this slide on, and the narration, slide titles and translations into other languages don't know about it. You integrate it into the real operations and narration, then delete it.

## Read-only

Only the canvas produces `canvas_manualEdits`. Don't add or change its entries — the server rejects that; all you can do is delete entries after integrating them, or delete the whole operation. A board with manual edits not yet integrated can't be published or exported; the strict mode of `check_board` reports them.

## How to integrate

When the user picks edits in the outbox and hands them to you, the message carries a list headed "manual edits on the canvas not yet integrated": each content edit gives the pointer, the old value and the new value; each added widget, deleted widget and deleted edge gets one line.

1. **First compare with what you restated last time.** If the user confirmed it and the list hasn't changed → integrate directly; if something was added or changed → restate only those parts and wait for confirmation; if it's all new → restate everything and don't change the document this turn — even if the user only says "integrate it for me": that asks you to integrate, it doesn't confirm your restatement. Before restating, read this widget's operations in the document to work out which step each value first came from and how you plan to integrate it (by default change the step that first wrote it, taking effect from that slide; if the user wants it only from the slide where they made the edit, add a real operation on that slide) — but this is your own basis, not part of the restatement. Restate in terms the user understands, one line per edit: "slide N · which widget (call it by the title or content it shows): what changed → how you plan to handle it (from which slide it takes effect, whether the narration and other languages follow)", with no operation names, field paths or ids. At the end ask only about real ambiguities, such as an edit that makes another widget disagree (the table renamed a region while the chart still has the old name). Differences in writing only, with the same rendered result (list markers, emphasis markers, escapes, line breaks), aren't the user's intent: keep the original writing and don't ask.
2. **Change only after confirmation.** Delete each entry once it's handled; when a slide's entries are all handled, delete the whole `canvas_manualEdits`.
   - Added widget: integrate it as a `canvas_createWidget` on that slide (copy the type, position, size and snapshot), add a line of narration that introduces it and fit it into the slide's cues; if it overlaps existing widgets or runs off the canvas, adjust the position and size of related widgets on the same slide.
   - Deleted widget: remove it from that slide on — a `canvas_destroyWidget` at the end of that slide, and drop later slides' reuse and operations on it, leaving earlier slides unchanged; rewrite or delete narration about it (including a whole span wrapped in `{@id:start}...{@id:end}`), and rebalance the other widgets on the slide to fill the gap.
   - Deleted edge: remove the `canvas_addEdge` that creates it on that slide, and adjust narration about that relationship.
3. **Edits with a `locale`**: wording only → change that translation with `update_board_translations`; the new value equals the source → set `keep: true`; the meaning changed → handle it as a source edit and sync every language.
4. Use `check_board` to confirm nothing is left.

When the user asks you for some other change and it touches a widget or slide with unintegrated edits (changing the same overridden value, deleting or rewriting the slide, changing this widget's operations), fold those edits into your restatement first and handle them together after confirmation; unrelated changes go ahead as usual.

## Examples

**Changing the initial snapshot.** On slide 2 the table was created with a cell reading `Pending`, and the user changed it to `In progress` on slide 2. The value comes from the table's `canvas_createWidget`: change its `initialSnapshot` and delete this entry. If the narration reads out "pending", change that too.

**Changing a later operation's arguments.** A row's score in the table on slide 5 comes from an `updateItems` on slide 4, and the user changed that score on slide 5. By default change the arguments of that operation on slide 4 (taking effect from slide 4); if the user says it should change only from slide 5 on, add a real `updateItems` on slide 5. Either way, delete the entry.

**Adding a real operation on the edited slide.** On slide 6 the user raised a number in a bar chart, meaning "by this slide the number has changed". Add a real `updateItems` in a cue that fires on slide 6 (the cue of the sentence in the narration that mentions the change fits best) and delete the entry.

**Added widget.** On slide 3 the user added a text box stating the conclusion. Integrate it as a `canvas_createWidget` on slide 3 (copying the type, position, size and snapshot from `added`), add a cue where the narration reaches the conclusion so it enters there, and delete this item from `added`.

**Deleted widget.** On slide 4 the user deleted the legend. Add a `canvas_destroyWidget` at the end of slide 4, drop its reuse and operations from slide 5 on, rewrite "see the legend on the right" in the narration, and delete this item from `removed`.

**Edits in a language.** In the English view the user changed `Self-attention` to `Self attention` (only the wording): change the English translation with `update_board_translations` and delete the entry. The user changed it in the English view back to the same text as the source: set `keep: true`. The edit changed the meaning: treat it as an edit to the source text — change the source first, then update every language.

## Slide order

Slide order doesn't go into `canvas_manualEdits`. After dragging slides in the slide list, the user can hand the new order to you:

- **Slides reordered, check transitions**: the new order is already saved. Check whether transitions around the moved slides ("next, let's look at…", "back to that chart") still hold, and whether widgets reused across slides and the sections still make sense; restate what you'd change and change it after confirmation, or just say so if nothing needs changing.
- **Wants to reorder, needs restructuring**: the moved slides use widgets created on earlier slides, so moving them directly would lose those widgets, and the order hasn't changed yet. Read the document first, restate a restructuring plan (have the slide create those widgets itself, or move the step that creates them earlier), and after confirmation change the order and the operations, then check the transitions.
