# Local: developing a widget on disk

Locally, use the `vizchat widget` commands. If the CLI isn't installed or you aren't signed in, set it up following the local steps in `vizchat-basics` and run `vizchat auth login`. Run commands in the widget directory
(the level containing `package.json`), or point to it with `--root <dir>`.

| Command | What it does |
| --- | --- |
| `vizchat widget create [options] [slug] [dir]` | Create a widget (and its cloud draft) and clone it into a local folder |
| `vizchat widget clone [options] <widget> [dir]` | Pull one of your widgets' source into a local folder |
| `vizchat widget fork [options] <widget> [dir]` | Copy another author's open-source widget into your account and clone it into a local folder |
| `vizchat widget dev [options]` | Local preview server, rebuilds on change (long-running; first stdout line is {success, port, previewUrl}) |
| `vizchat widget build [options]` | Build the widget locally (writes dist/ and manifest.json) |
| `vizchat widget test [options]` | Run the widget's tests (failures in the last stdout JSON line) |
| `vizchat widget dep add [options] <widget>` | Depend on a library (or a widget that exports code): writes the package.json alias and the registry mapping in .npmrc |
| `vizchat widget lint [options]` | Static checks that need no rendering: schema and dependency declarations |
| `vizchat widget merge [options]` | Show, finish or abandon a local merge (local and cloud both changed) |
| `vizchat widget tts [options]` | Synthesize demo narration into .vizchat/local/demo-derived/ (pages already synthesized are skipped) |
| `vizchat widget publish [options]` | Make the cloud draft match this folder (fast-forward only), then publish it (irreversible) |
| `vizchat widget show [options] [widget]` | Show a widget |
| `vizchat widget ls [options]` | List widgets |
| `vizchat widget search [options] <query>` | Search widgets |
| `vizchat widget describe [options] <widgets...>` | Describe widgets |
| `vizchat widget get [options] [widget]` | Get a widget |
| `vizchat widget history ls [options] [widget]` | List widget draft history |
| `vizchat widget history restore [options] <snapshot-id>` | Restore a widget draft |
| `vizchat widget note add [options] <text>` | Add a community note to a widget |
| `vizchat widget note vote [options] <note>` | Vote on a community note |
| `vizchat widget note ls [options] [widget]` | List community notes of your widget |
| `vizchat widget note review [options] [widget]` | Keep or delete community notes of your widget |
| `vizchat widget render [options] [widget]` | Render a widget |
| `vizchat widget check [options] [widget]` | Check a widget |
| `vizchat widget sync-upstream [options] [widget]` | Bring the original’s new version into your fork |

## Development loop

1. **Create**: `vizchat widget create <slug> [dir]` creates the widget and its draft workspace in the cloud, then pulls it into a local directory. It defaults to `inline`. Use `--mount` to choose another mount and `--description` to describe the new package. The slug is 3–30 characters long, starts with a lowercase letter, and uses single hyphens to separate groups of lowercase letters and digits. For a widget that already exists in the cloud,
   `vizchat widget clone <author>/<slug> [dir]` (just the slug for your own) pulls its draft down; another author's open-source widget is copied into your account and pulled down with `vizchat widget fork <author>/<slug> [dir]`.
   If you already have a widget folder that is not in the cloud yet (written by hand, taken from git), `vizchat widget create --from-folder <dir>` registers it as a new widget on your account: the slug comes from
   `name` in `package.json` (or put it in front), and the folder stays where it is; the libraries it imports must already exist on your account or the platform, and missing ones are listed (`reason: libraries_missing`).
   Given several directories at once (`--from-folder widgets/*`), it orders them by dependency, so a library is registered before the widgets that import it; if they depend on each other in a cycle, the whole batch is refused (`reason: dependency_cycle`) and nothing is created.
   If one is not registered, the ones that depend on it are skipped and the rest go on; `results[]` in the last line of JSON gives `registered` / `failed` / `skipped` and the reason for each, and if any was not registered the command fails with
   `reason: batch_incomplete`. When a dependent pins a published version of a library, the library must also be published after it is registered (ask the user first); batch registration does not publish for you.
   If a widget with the same name already exists in the cloud (`reason: widget_exists`) and you want to connect this folder to it, use `vizchat widget clone <slug> <dir> --merge`. If the folder is already bound elsewhere,
   follow "When the folder is already bound elsewhere" in the `vizchat-basics` local reference.
   Without a directory, all three commands put it in the desktop app's default location (which then keeps it synced) when the desktop app is installed, otherwise in `./<slug>`; `root` in the output is the directory to work in and `next` the command to run next. For creation and forks, the draft workspace ID is in `workspace`. For creation, `entry_file` and `files` give the entry point and file list. For forks, `forked_from` gives the source. Copy `links.link` exactly when giving the user a link. When the desktop app takes it, the command returns once the app has written the files;
   if they are still not written after a minute the output says `ready: false`: run `vizchat workspace sync` in that directory first and read the files once it finishes. Only the source comes down: in the directory, install dependencies first, preferably with `pnpm install` —
   build, test and publish resolve dependencies on this machine and fail with a "dependencies not installed" error until they are. Cloud compiles install from `pnpm-lock.yaml`; npm or yarn also work, but the cloud does not read their lockfiles,
   so local and cloud dependency versions may differ by one release.
   `build` / `test` / `lint` / `dev` run with the widget's own dev dependency `@vizchat/widget-toolchain` (the test runner, the preview and the same compiler as the cloud; the scaffold already lists it in `package.json`, and it installs from the VizChat registry like the SDK) — `vizchat` hands these commands to it. A project that listed `vizchat` as a dev dependency instead is switched over automatically when you run one of them (the output says so); install dependencies once more afterwards.
2. **Read the skeleton**: the skeleton is a minimal working widget (a title + an item list). Read `src/definition.ts` and the entry first, and build on them.
   The skeleton's `src/demo.stb` and the "## Example" in `src/docs.mdx` use the skeleton's fields: when you change the schema, update both — compiling checks both against the schema.
   A library's skeleton is only an example export `src/index.ts` and its test, with no canvas view: the loop shrinks to change, `build` and `test`, with no preview or rendering.
   Widgets that use it can depend on its draft before the library is published: in that widget's directory run `vizchat widget dep add <author>/<slug> --draft`, then install dependencies again (see "Depending on library drafts" below).
3. **Change**: edit the files directly. `vizchat widget dev` starts a local preview server that refreshes on save.
4. **Compile**: `vizchat widget build` — the same compiler and the same gates as in the cloud. On failure it lists diagnostics one by one (type errors carry `file:line`; gate violations start with `[gate-name]`).
5. **Static checks**: `vizchat widget lint` runs the review items that don't need rendering.
6. **Test**: `vizchat widget test` (see below).
7. **Look at the rendered result**: `vizchat widget render` renders the default snapshot and every demo page (`--theme light|dark` picks the variant, `--scenes` picks pages); screenshots are written under `.vizchat/local/renders/`,
   and the last line of JSON gives the file paths, errors, and warnings — open them with your image-reading ability. A blank picture, misplaced elements, exposed `widgets.…` key paths, or things hard to see in the dark variant are all problems.

For a full review, `vizchat widget check` pushes and compiles the cloud draft before rendering and returning findings by dimension. For local-only checks, use `vizchat widget lint` and `vizchat widget test`.
`vizchat widget show` also pushes before opening. `vizchat widget render` pushes and compiles when it renders in the cloud. If the push is rejected, merge as described below. To push without rendering, use `vizchat workspace sync`.

## Looking up signatures

For signatures and descriptions of every function, hook and component in the SDK and `@vizchat/ui`, the installed type declarations are the source of truth (they match the installed version):
`node_modules/@vizchat/widget-sdk/dist/entries/<entry>.d.ts` (the main entry is `index.d.ts`, `/react` is `react.d.ts`, `/vega/react` is `vega-react.d.ts`) and
`node_modules/@vizchat/ui/dist/entries/index.d.ts`, `dist/entries/widget-editor.d.ts`; follow their `export … from` lines to the declarations. Before installing dependencies, or to browse what an entry offers,
see the API reference `https://vizchat.ai/docs/widgets/api/widget-sdk` and `https://vizchat.ai/docs/widgets/api/ui`: one page per import path, with the main entry split into a few pages by purpose.
This skill covers when and how to use them; for the exact signatures, the type declarations win.

## Tests

Tests live in `src/__tests__/`:

| File | Applies to | Covers |
| --- | --- | --- |
| `definition.test.ts` | All | One normal case + one edge case per custom op; boundary values of business fields |
| `View.test.tsx` | inline | The picture and emitted changes after rendering through a real test host and dispatching ops |

```ts
// definition.test.ts — call ops directly as functions
import definition from '../definition';

const next = definition.ops.setTitle(definition.defaultSnapshot, { title: 'New' });
expect(next.content.title).toBe('New');
```

```tsx
// View.test.tsx — a real host: hooks, reducers, and i18n all run for real
import { createTestWidgetHost } from '@vizchat/widget-sdk/testing';
import widget from '../index';
import en from '../i18n/en.json';
import zh from '../i18n/zh.json';

const host = createTestWidgetHost({ widget, i18n: { en, zh }, locale: 'en' });
render(<host.Widget />);
act(() => host.applyOp({ type: 'setTitle', payload: { title: 'Updated' } }));
expect(screen.getByText('Updated')).toBeDefined();
expect(host.emittedChanges).toHaveLength(1);
```

- `host` also has `getSnapshot` / `replaceState` / `reportedErrors` / `Wrapper` (wraps without rendering).
- The test host is **editable** by default, while the screenshots of `vizchat widget render` / `check`, presentations and thumbnails render **read-only**. Things that only appear while editing (placeholders, drop-zone empty states,
  ghost elements, toolbars) must not appear in read-only, nor carry `data-vizchat-item` (the canvas would point emphasis boxes and callouts at them) — only a read-only test sees these problems; pass `readOnly: true`:

  ```tsx
  const items = [{ id: 'a', label: 'A' }, { id: 'b', label: 'B' }];
  const host = createTestWidgetHost({ widget, initialState: { content: { items } }, readOnly: true });
  const { container } = render(<host.Widget />);
  expect(screen.queryByTestId('placeholder')).toBeNull();
  expect(container.querySelectorAll('[data-vizchat-item]')).toHaveLength(items.length);
  ```

- Don't `vi.mock('@vizchat/widget-sdk/react')` as a whole: once `useWidgetState` is a stand-in, snapshot completion, op routing, and change emission never run, and a misspelled op name won't fail.
- No need to test: the default snapshot satisfying the schema (checked at definition time), i18n keys being complete and consistent (compile gates). Worth testing yourself: i18n keys built at runtime (forms like `` t(`kinds.${k}`) ``
  that static scanning can't see).
- Rendering inside the nested iframe isn't covered by unit tests; check it with `vizchat widget render`.

## Merging: both local and cloud changed

When `vizchat workspace sync` finds the same widget changed on both sides: changes that need no merge (new files, files changed on only one side) are applied automatically; for the remaining files, the three versions are written to
`.vizchat/merge/<id>/{base,local,remote}/<path>`, the working directory keeps your local version, and the command fails with `merge_pending`.

1. Compare `base` (at the last sync) with `remote` (the cloud now), and merge the cloud's changes into the files in the working directory; for binary files changed on both sides, copy the chosen one into the working directory.
   Align cross-file changes together (a function renamed on one side, call sites changed on the other); the goal is that the whole tree compiles.
2. `vizchat widget merge --continue`: compiles locally first; on success it pushes the merged result as one whole push and cleans up the merge directory. If the cloud changed again during the push, it fails with `conflict` and
   refreshes the `remote` copy — go back to step 1. If compiling fails, it fails with `invalid_content` and the merge state is kept; fix it and `--continue` again.
3. Not merging now: `vizchat widget merge --abort` hands your local changes to the cloud as pending merges and restores the working directory to the cloud version.

When the cloud already holds pending merges (for example, created earlier by a background sync, or files both sides changed when accepting someone's change or syncing the original's new version), `vizchat widget merge` fetches them locally to merge with the same steps. If the local toolchain is unavailable, `--continue` reports that and proceeds with server-side compilation. The record is marked as merged once the server compiles the widget successfully. Until the merge is finished, sync, push, and publish are all rejected.

## Restore when you break it

`vizchat widget history ls` lists draft snapshots (before a round of changes, before a manual user edit, at a publish, before a restore); `vizchat widget history restore <id>` returns to that point,
and the state before the restore is saved as another snapshot, so it can be undone. Restoring changes the cloud draft: afterwards run `vizchat workspace sync` to pull it locally.

## Depending on library drafts

When you develop a library together with the widget that uses it, run `vizchat widget dep add <author>/<slug> --draft` in the dependent's directory (it must be your own library), and it installs dependencies for you right after writing the declaration (without running install scripts; if the install fails, the output has `installed: false` and the reason — run the install yourself once it is fixed):

- When the library is also on this computer (it is another widget directory; the desktop app puts it in `widgets/<slug>/` by default), `dev` / `build` / `test` first replace the library in the dependent's `node_modules/` with a link to the library directory:
  builds, tests and the editor's types read the library's source directly, so library changes take effect at once, and `dev` rebuilds when the library changes. The library's own dependencies must be installed in the library directory; if they aren't, the command says where to install them.
  Your next dependency install swaps the link back to the installed draft package and the next command swaps it again; `package.json` and the lockfile are never changed.
- When the library is not on this computer, the package manager installs the library's **current draft** from VizChat; when the library has changed since, the command suggests `pnpm update <alias>` (for your package manager) to get the new draft. The first install of a draft may find it still compiling:
  if the install reports 503, retry shortly.
- The token for installing drafts is issued by the CLI and written to `~/.npmrc` in your home directory (only for your own library drafts, 90 days, renewed automatically) and revoked by `vizchat auth logout`; it never goes into the project directory.
- When you publish the dependent (`vizchat widget publish`), the local library directories are synced to the cloud first, then it is published jointly as described in "Depending on library drafts" under Publish.
