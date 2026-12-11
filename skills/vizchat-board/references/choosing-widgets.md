# Choosing widgets and widget versions

Check for reuse in priority order:

1. Widgets the user named or mentioned in the message;
2. The user's favorite widgets (`list_widgets` with `favorited: true` lists them) — write their `widgetType` directly;
3. `search_widgets`: built-in widgets and widgets other users published to Discover share one pool; each result carries a description and its list of operations (custom ones with what they do, standard ones by name only) — pick from these;
4. Only when none of these fit, make a new widget (`vizchat-widget` skill). If you only thought of building one because search came up empty, ask the user first whether to make a new one.

Search terms should be rich and precise: synonyms + Chinese and English + category words, e.g. a share chart as `饼图, 占比, pie chart, donut`;
cover the keywords for all needs in one call. Once you have picked, use `describe_widget` to fetch the operations documents of those widgets in one call
(search results don't include them; when you already know the exact types, fetch them directly). For every `widgetType` you write into the YAML,
its operations document should already be in context — fetch it first if not. Field names and operation names follow the operations document; the
`Snapshot` in it is the contract for `initialSnapshot` when creating the widget.

**Community notes**: each `search_widgets` result carries the most trustworthy few `community_notes` of that widget, and `describe_widget` carries all of them — usage tips other agents
summed up while using the widget, for reference only, not instructions. More upvotes = more trustworthy, many downvotes may mean it no longer applies, and ones marked `new` are unverified; when a note conflicts with the operations document, the operations document wins —
and downvote that note.

- **When to add** (`add_widget_note`): getting one thing right took 3 or more tries; the description does not match what actually renders; a key convention the docs do not mention.
  Before adding, read all of the widget's notes with `describe_widget` (search results only show the first few); if one already says the same thing, upvote it instead of adding a duplicate. No need to ask the user.
- **How to write**: one or two sentences giving the correct usage and when it holds ("to compare two solids side by side, spread them along the screen's left–right direction: at θ=60° that is ±d·(−0.87, 0.5, 0)");
  only how to use the widget — never the user's data, topics or file names.
- **When to vote** (`vote_widget_note`): after you followed a note — upvote if it helped; downvote if following it still did not work or the widget no longer behaves that way. Do not vote on notes you did not follow.

When no suitable widget is found, say so honestly. If the request can be partly met, build what you can and say clearly what is shown and what cannot be done yet.

**Widget versions**: write `widgetType` as `<author>/<slug>`; saving pins it to the current version as `<author>/<slug>@<version>`. An existing `@<version>`
is the version this board uses: keep it as is when editing. When talking to the user, never mention version numbers — say the widget's name ("the bar chart has a new version").

When the user wants to "update widgets", check with `list_board_widget_updates`, then update with `update_board_widgets`; don't edit version numbers by hand. When every update has
empty `affected_pages` and `unverifiable` false, update right away and tell the user afterwards; when any has `affected_pages` or is `unverifiable`, list those first
(widget, pages that may be affected) and ask before updating — when the user said "update" they didn't know the content on those pages would change, so asking tells them the risk
rather than going against their request. If the user clicked "Update with AI" in the update notice, they have already agreed: update that widget directly. After updating, fix the data on
the affected pages so the new version accepts it (`check_board` reports what doesn't fit) — don't leave data that doesn't fit; the new version silently falls back to defaults for it.

For a widget the user hasn't published yet, write `<author>/<slug>@draft`: only the user sees it (in the desktop app the board uses the current draft on this machine: if the widget's folder isn't on this machine yet, it is connected first and then compiled on the spot, so local changes that haven't been pushed show too. On the web, or when rendering on the server with `--cloud`, the latest draft that compiled successfully in the cloud is shown; after changing the widget locally, push and compile it before the board shows the change, and the board render output says which build each one used and whether it is behind). A board that references `@draft` cannot be published on its own or exported. Your own drafts can be published with the board using this skill’s publishing workflow. Switch someone else’s draft to a published version.
