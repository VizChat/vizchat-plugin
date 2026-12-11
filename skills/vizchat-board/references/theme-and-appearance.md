# Theme and appearance

`config` sets the look of the whole document; write it when creating, and the whole document follows it:

```yaml
config:
  canvas: { width: 1920, height: 1080 } # canvas size in pixels; pick it by use (see the canvas and layout reference)
  theme: graphite # color theme, e.g. graphite / notebook / elegant-luxury
  background:
    base: { kind: solid, color: { token: background } } # or kind: gradient
  widgetDefaults: # default config per widget type; fields an instance doesn't set come from here
    vizchat/rich-text:
      config:
        typography: # each level's size is a type style name; use pt only when there is a specific reason
          h1: { fontSize: headline-large, color: { token: foreground } }
          p: { fontSize: body-large }
    vizchat/bar-chart:
      config:
        appearance: { colorScheme: business }
```

- Font sizes: every widget shares one fixed type scale (15 type styles: display / headline / title / body / label × large / medium / small,
  from label-small 12pt to display-large 80pt), and a style is the same size on every board. Font-size fields in widget config take a style name (`body-large`,
  `title-large`); write pt only when there is a specific reason, and no smaller than label-small's 12pt (the review flags anything smaller). Sizes don't vary per document: to make text look bigger on screen or
  fit more content, change the canvas size (see the canvas and layout reference), not the font size.
- Every theme has a light and a dark variant that follows the viewer's setting; the document must be readable in both. Write background colors as theme references `{ token: background }` (also
  `card` / `muted` / `accent` / `primary` / `border`, etc.), which change with the variant; a hard-coded `'#f0f0f0'` stays the same in the dark variant, and light text on it becomes unreadable.
  The same goes for text color: write rich-text's `typography.*.color` as `{ token: foreground }` / `{ token: muted-foreground }` / `{ token: primary }`;
  a hard-coded dark hex sits on the dark background in the dark variant and the whole heading disappears. Geometry and lines are no different: write the colors of function curves, points, segments and axes as `{ token: foreground }` /
  `{ token: muted-foreground }` instead of copying `#333333` or `#111827` from how the light variant looks. Only semantic colors are hex (a peak in red, a color a textbook convention fixes), and they must stay visible in both variants —
  a dark hex disappears in the dark variant and a light one in the light variant. Subtitle `color` / `bgColor` are the exception and take hex only: subtitles sit on their own box and don't change with the variant. When done, switch to the dark variant and look at every page.
- Widget frame `frameStyle`: gives widgets a box — fill, border, shadow, corner radius. `config.frameStyle: { preset: glass }`; the presets are `hairline` / `glass` /
  `spotlight` / `float` / `bento` / `beam` / `neon` / `brutal` / `clay` / `tilt` / `soft-glass`, and any attribute can be overridden (`{ preset: glass, radius: 28 }`).
  Leaving it out means no frame — clean teaching boards leave it out. Each widget declares whether it follows: text meant to float on the background (body text, cover, countdown) takes no frame,
  photos and PDFs take only the frame's corners and shadow, and the code panel keeps a solid panel even without a frame. Override one widget type under `widgetDefaults.<type>.frameStyle`
  and one instance with `args.frameStyle` on its `canvas_createWidget` (`frameStyle` on the node in dashboards); `'none'` means this layer explicitly wants no frame.
  Boards with a colorful background need a frame: small-text widgets such as tables and data explorers are transparent without one and become unreadable on color.
- Light / dark `colorMode`: `auto` (default) follows the viewer's setting; `light` / `dark` locks one variant — lock `dark` for a pitch deck meant to look one way.
  `neon` and `beam` only work in dark, so their boxes are drawn dark even in the light variant.
- Canvas background (storyboards only): just an ordinary pinned widget — a `vizchat/html-embed` that covers the whole canvas and comes first in
  the pinned list (the bottom layer), referencing a background HTML file in the workspace, with `config.quiet: true` (nothing is drawn while
  loading or on error; problems go to the author). Put colors, speed and the like in `config.params` (CSS variables on the page root); vary them per slide
  with `bindings` or `pinnedOverrides` — the background is not rebuilt on a page turn. Write the animation as a pure function of time (CSS
  `@keyframes`, or scripts reading the time the bridge takes over) so playback, seeking and video export agree. It must come before
  other pinned widgets such as the page number, or it covers them. See the reference on pinned widgets and canvas backgrounds (animated shader
  backgrounds such as auroras and flowing gradients use `shaders/core`, which ships with html-embed; it has a template); ready-made backgrounds are html-embed's built-in presets (`source: { kind: preset, value: <name> }`, following the theme); that page also has the list to pick from by scene.
- rich-text shrinks its font size proportionally by default when the text doesn't fit (with no floor), so the size you set is only a ceiling: when text renders smaller than set, enlarge the frame or cut text — raising the size does nothing (with the frame unchanged
  it shrinks even more). The review flags text shrunk below 70% of its size.
- Use `colorScheme` for colors instead of writing `color` on each data item: it is functional, so items the user adds later automatically get harmonious colors. Write `color` only for semantic colors —
  marking one item out (a peak in red `#ef4444`), or a geometric object that needs a fixed color.
- A bar chart without `color` has all bars the same color, and that is right: height already encodes size, so coloring by order double-encodes; to highlight one bar, give that bar its own `color`.
  Each slice of a pie chart is a different category; leave it to `colorScheme`.
- `colorScheme: theme` (the chart default) makes a chart use the document theme's 8 categorical colors, and they change with the theme; in every theme those 8 colors are distinct from one another and readable on both variants' backgrounds,
  so parallel categories in several lines or a pie chart work as is. The other schemes (`default`, `business` and so on) don't depend on the theme; switch to one only to keep the same colors across themes.
- When writing colors, reference the categorical colors `{ token: chart-1 }`–`chart-8` for parallel categories; for ordered or ranked values (heat, density, levels) reference the sequential ramp `chart-seq-1`–`chart-seq-7`,
  where 1 is closest to the background and 7 the most prominent — larger values take later steps.
- Put the chart's unit in the title (`'Quarterly revenue ($K)'`); when it doesn't fit in the title, use the axis title in the widget config.

## Built-in themes

Set `config.theme` to a name from the table below (a name that doesn't exist gets a `board check` warning and renders as if no theme were set). The "Data colors" column: a categorical theme brings its own set of categorical colors with distinct hues; a single-hue theme's data colors are shades of one hue, and its categorical colors are derived from the primary color. Both can draw side-by-side categories; the former's categorical colors are more vivid, while the latter's sequential palette `chart-seq-*` uses the designer's colors.

| `theme` | Name | Data colors |
| --- | --- | --- |
| `amber-minimal` | Amber Minimal | single-hue (series colors derived from the primary) |
| `amethyst-haze` | Amethyst Haze | single-hue (series colors derived from the primary) |
| `bold-tech` | Bold Tech | single-hue (series colors derived from the primary) |
| `bubblegum` | Bubblegum | single-hue (series colors derived from the primary) |
| `caffeine` | Caffeine | single-hue (series colors derived from the primary) |
| `candyland` | Candyland | single-hue (series colors derived from the primary) |
| `catppuccin` | Catppuccin | categorical |
| `claymorphism` | Claymorphism | single-hue (series colors derived from the primary) |
| `clean-slate` | Clean Slate | single-hue (series colors derived from the primary) |
| `cosmic-night` | Cosmic Night | single-hue (series colors derived from the primary) |
| `cyberpunk` | Cyberpunk | categorical |
| `darkmatter` | Darkmatter | single-hue (series colors derived from the primary) |
| `elegant-luxury` | Elegant Luxury | single-hue (series colors derived from the primary) |
| `graphite` | Graphite | single-hue (series colors derived from the primary) |
| `kodama-grove` | Kodama Grove | single-hue (series colors derived from the primary) |
| `midnight-bloom` | Midnight Bloom | single-hue (series colors derived from the primary) |
| `mocha-mousse` | Mocha Mousse | single-hue (series colors derived from the primary) |
| `modern-minimal` | Modern Minimal | single-hue (series colors derived from the primary) |
| `mono` | Mono | single-hue (series colors derived from the primary) |
| `nature` | Nature | single-hue (series colors derived from the primary) |
| `neo-brutalism` | Neo Brutalism | categorical |
| `northern-lights` | Northern Lights | single-hue (series colors derived from the primary) |
| `notebook` | Notebook | single-hue (series colors derived from the primary) |
| `ocean-breeze` | Ocean Breeze | single-hue (series colors derived from the primary) |
| `pastel-dreams` | Pastel Dreams | single-hue (series colors derived from the primary) |
| `perpetuity` | Perpetuity | single-hue (series colors derived from the primary) |
| `quantum-rose` | Quantum Rose | single-hue (series colors derived from the primary) |
| `retro-arcade` | Retro Arcade | single-hue (series colors derived from the primary) |
| `sage-garden` | Sage Garden | single-hue (series colors derived from the primary) |
| `sketchbook` | Sketchbook | categorical |
| `soft-pop` | Soft Pop | categorical |
| `solar-dusk` | Solar Dusk | single-hue (series colors derived from the primary) |
| `starry-night` | Starry Night | single-hue (series colors derived from the primary) |
| `sunset-horizon` | Sunset Horizon | single-hue (series colors derived from the primary) |
| `tangerine` | Tangerine | single-hue (series colors derived from the primary) |
| `vintage-paper` | Vintage Paper | single-hue (series colors derived from the primary) |
| `violet-bloom` | Violet Bloom | categorical |
| `whiteboard` | Whiteboard | categorical |

## Custom themes

When the user supplies brand colors or a palette reference, copy the template below into `config.theme`, then change the name and the design inputs for light and dark. Use the built-in name when a built-in theme is enough. To start from a specific theme, copy it in Appearance → Theme → Customize…, then read the board source and make further edits.

Write lowercase `#rrggbb` colors and let the theme system derive the rest. Set `overrides` only when the user explicitly requests a derived color. Choose fonts from the list below. Copy the same theme to other boards as needed, then run `check_board`.

```yaml
config:
  theme:
    schemaVersion: 1
    label: Modern Minimal
    radius: 0.375rem
    light:
      background: "#ffffff"
      foreground: "#333333"
      card: "#ffffff"
      popover: "#ffffff"
      primary: "#3b82f6"
      secondary: "#f3f4f6"
      muted: "#f9fafb"
      accent: "#e0f2fe"
      border: "#e5e7eb"
      input: "#e5e7eb"
      ring: "#3b82f6"
      muted-foreground: "#6b7280"
      fonts:
        sans: Inter, sans-serif
        serif: Source Serif 4, serif
        mono: JetBrains Mono, monospace
    dark:
      background: "#171717"
      foreground: "#e5e5e5"
      card: "#262626"
      popover: "#262626"
      primary: "#3b82f6"
      secondary: "#262626"
      muted: "#1f1f1f"
      accent: "#1e3a8a"
      border: "#404040"
      input: "#404040"
      ring: "#3b82f6"
      muted-foreground: "#a3a3a3"
      fonts:
        sans: Inter, sans-serif
        serif: Source Serif 4, serif
        mono: JetBrains Mono, monospace
    dataHint:
      - "#3b82f6"
      - "#2563eb"
      - "#1d4ed8"
      - "#1e40af"
      - "#1e3a8a"
```

| Font group | Families |
| --- | --- |
| Self-hosted | `Antic`, `Architects Daughter`, `Caveat`, `DM Sans`, `Fira Code`, `Geist`, `Geist Mono`, `IBM Plex Mono`, `Inter`, `JetBrains Mono`, `LXGW WenKai`, `Libre Baskerville`, `Lora`, `Merriweather`, `Montserrat`, `Noto Sans SC`, `Noto Serif SC`, `Open Sans`, `Outfit`, `Oxanium`, `Playfair Display`, `Plus Jakarta Sans`, `Poppins`, `Quicksand`, `Roboto`, `Roboto Mono`, `Source Code Pro`, `Source Serif 4`, `Space Mono`, `Ubuntu Mono`, `ZCOOL KuaiLe`, `ZCOOL QingKe HuangYou` |
| System | `Arial`, `Courier New`, `Georgia`, `Helvetica`, `Menlo`, `Signifier`, `Times`, `Times New Roman`, `Verdana`, `cursive`, `fantasy`, `monospace`, `sans-serif`, `serif`, `system-ui`, `ui-monospace`, `ui-rounded`, `ui-sans-serif`, `ui-serif` |

## Theme color names

Every name you can write in a color field as `{ token: <name> }` (written `Token` in widget operations documents), and the color that reads well on top of it — when you put text on a color, take the text color from the right column.
A misspelled name is rejected by validation, and the error lists every allowed value.

| `token` | Readable on it |
| --- | --- |
| `background` | `foreground` |
| `foreground` | `background` |
| `card` | `card-foreground` |
| `card-foreground` | `card` |
| `popover` | `popover-foreground` |
| `popover-foreground` | `popover` |
| `primary` | `primary-foreground` |
| `primary-foreground` | `primary` |
| `secondary` | `secondary-foreground` |
| `secondary-foreground` | `secondary` |
| `muted` | `muted-foreground` |
| `muted-foreground` | `muted` |
| `accent` | `accent-foreground` |
| `accent-foreground` | `accent` |
| `destructive` | `destructive-foreground` |
| `destructive-foreground` | `destructive` |
| `emphasis` | `emphasis-foreground` |
| `emphasis-foreground` | `emphasis` |
| `border` | `foreground` |
| `input` | `foreground` |
| `ring` | `primary-foreground` |
| `chart-1` | `chart-1-foreground` |
| `chart-2` | `chart-2-foreground` |
| `chart-3` | `chart-3-foreground` |
| `chart-4` | `chart-4-foreground` |
| `chart-5` | `chart-5-foreground` |
| `chart-6` | `chart-6-foreground` |
| `chart-7` | `chart-7-foreground` |
| `chart-8` | `chart-8-foreground` |
| `chart-1-foreground` | `chart-1` |
| `chart-2-foreground` | `chart-2` |
| `chart-3-foreground` | `chart-3` |
| `chart-4-foreground` | `chart-4` |
| `chart-5-foreground` | `chart-5` |
| `chart-6-foreground` | `chart-6` |
| `chart-7-foreground` | `chart-7` |
| `chart-8-foreground` | `chart-8` |
| `chart-seq-1` | `foreground` |
| `chart-seq-2` | `foreground` |
| `chart-seq-3` | `foreground` |
| `chart-seq-4` | `foreground` |
| `chart-seq-5` | `foreground` |
| `chart-seq-6` | `foreground` |
| `chart-seq-7` | `foreground` |
