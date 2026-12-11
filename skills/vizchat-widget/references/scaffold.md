# Scaffold

The files `create_widget` writes into a new widget's draft are word for word the ones below, with the example names replaced by yours: `author` → your username, `my-widget` → the slug,
`MyWidget` / `myWidget` → the class name and identifier derived from the slug. The platform dependency ranges (`>=<platform version>`) are concrete versions in the draft; leave them as they are.
There are also `.gitignore`, `tsconfig.json`, `pnpm-workspace.yaml` (packages from the VizChat registry are exempt from pnpm's “install only versions published at least a day ago” rule, as in cloud compiles), `LICENSE` (the full Apache-2.0 text) and `NOTICE` (the copyright line), which you leave alone and which aren't listed here. Cloud drafts carry no tests; a local `vizchat widget create` adds `src/__tests__/`. When the widget sits inside the user's own pnpm monorepo, this `pnpm-workspace.yaml` makes the widget folder a workspace of its own; `vizchat` then says to move its settings into the one at the outer root and delete the widget's copy — just follow that.

How to use it: look at the section for the file you're changing and build on it; a file you rewrite in full needn't be read first.

## inline

### `package.json`

```json
{
  "name": "@author/my-widget",
  "version": "1.0.0",
  "license": "Apache-2.0",
  "private": true,
  "type": "module",
  "vizchat": {
    "openSource": true,
    "mount": "inline",
    "displayName": "My Widget",
    "sizeConfig": {
      "width": 400,
      "height": 300,
      "minWidth": 250,
      "minHeight": 150,
      "maxWidth": 1000,
      "maxHeight": 800
    }
  },
  "dependencies": {
    "@vizchat/widget-sdk": ">=<platform version>",
    "@vizchat/ui": ">=<platform version>",
    "react": "19.2.8",
    "react-dom": "19.2.8",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@types/node": "^24.13.3",
    "@types/react": "^19.2.18",
    "@types/react-dom": "^19.2.4",
    "@vizchat/widget-toolchain": ">=<platform version>",
    "typescript": "^6.0.3"
  },
  "scripts": {
    "build": "vizchat-widget build",
    "typecheck": "tsc --noEmit",
    "test": "vizchat-widget test"
  }
}
```

### `pnpm-workspace.yaml`

```
# pnpm only installs package versions published at least a day ago (minimumReleaseAge).
# Packages from the VizChat registry are published by the platform, and a library you
# just published must be usable right away, so they are exempt — the same rule VizChat
# uses when it compiles this widget in the cloud.
minimumReleaseAgeExclude:
  - '@vizchat/*'
  - '@vizw/*'
```

### `src/definition.ts`

```ts
/**
 * MyWidget's data contract: the snapshot's shape, its defaults and the ops. Written the same way for inline and nested.
 *
 * - `snapshotSchema`: content holds the data the author provides; config holds display options adjustable in the property panel.
 *   Put each field's meaning, unit and constraints in `.describe()` (in English) — agents and the property panel both read it.
 * - `defaultSnapshot`: what shows when placed on the canvas before any data. Use neutral placeholders, not data that looks real.
 * - `ops`: what agents and demo scripts can do to this widget. Each op has a one-sentence English `description`.
 */

import { z } from 'zod';
import { defineWidget } from '@vizchat/widget-sdk';

const ItemSchema = z.object({
  id: z.string(),
  label: z.string().describe('Text shown for the item.'),
  value: z.number().describe('Numeric value shown next to the label.'),
});

export default defineWidget({
  // Whether the board's frame (frameStyle) applies to this widget: fill / padding / edge (corners, shadow, border).
  // All three are required. Leave spacing to the frame (padding: follow) and add no padding on the root; content that fills the box (photos, PDFs)
  // uses fill / padding: 'none'; content unreadable without a panel (code, tables) uses fill: 'solid'.
  frameStyle: { fill: 'follow', padding: 'follow', edge: 'follow' },
  snapshotSchema: z.object({
    content: z.object({
      title: z.string().default('').describe('Heading above the list; empty hides it.'),
      items: z.array(ItemSchema).default([]),
    }),
    config: z.object({
      display: z.object({
        showValues: z.boolean().default(true).describe('Show each item value.'),
      }),
    }),
  }),

  defaultSnapshot: {
    content: {
      title: 'Title',
      items: [
        { id: 'a', label: 'A', value: 10 },
        { id: 'b', label: 'B', value: 20 },
        { id: 'c', label: 'C', value: 30 },
      ],
    },
    config: { display: { showValues: true } },
  },

  ops: ({ op, collectionOps }) => ({
    // addItems / updateItems / removeItems / replaceItems, keyed by collection name: addItems({ items: [...] })
    ...collectionOps({ items: { requiredInputFields: ['label', 'value'] } }),

    setTitle: op(
      {
        description: 'Replace the heading above the list. An empty string hides it.',
        args: z.object({ title: z.string() }),
      },
      (snapshot, { title }) => ({ ...snapshot, content: { ...snapshot.content, title } }),
    ),
  }),
});
```

### `src/demo.stb`

```yaml
# Demo script: every declared op must be demonstrated at least once (checked at compile time); referencing an op that doesn't exist also fails the compile.
config:
  sourceLocale: en
slides:
  - id: slide-1
    title: 'My Widget'
    markedText: 'This is My Widget. {@cue-create}Here it is with three items.'
    cues:
      - id: cue-create
        operations:
          - id: demo-create
            widgetId: demo-widget
            widgetType: author/my-widget@draft
            operation: canvas_createWidget
            args:
              position: { x: 120, y: 120 }
              width: 400
              height: 300
              title: 'My Widget'
              data:
                initialSnapshot:
                  content:
                    title: 'Quarterly sales'
                    items:
                      - { id: q1, label: 'Q1', value: 120 }
                      - { id: q2, label: 'Q2', value: 150 }
                      - { id: q3, label: 'Q3', value: 90 }
                  config: {}

  - id: slide-2
    title: 'Editing items'
    markedText: '{@cue-add}Add the fourth quarter. {@cue-update}Correct the third. {@cue-remove}Drop the first.'
    cues:
      - id: cue-add
        operations:
          - id: demo-reuse-slide-2
            operation: canvas_reuseWidget
            args:
              widgets:
                - { id: demo-widget }
          - id: demo-add-items
            widgetId: demo-widget
            operation: addItems
            args:
              items:
                - { id: q4, label: 'Q4', value: 180 }
      - id: cue-update
        operations:
          - id: demo-update-items
            widgetId: demo-widget
            operation: updateItems
            args:
              items:
                ids: [q3]
                updates: { value: 110 }
      - id: cue-remove
        operations:
          - id: demo-remove-items
            widgetId: demo-widget
            operation: removeItems
            args:
              ids: [q1]

  - id: slide-3
    title: 'Replacing everything'
    markedText: '{@cue-replace}Swap in a new list. {@cue-title}And give it a new heading.'
    cues:
      - id: cue-replace
        operations:
          - id: demo-reuse-slide-3
            operation: canvas_reuseWidget
            args:
              widgets:
                - { id: demo-widget }
          - id: demo-replace-items
            widgetId: demo-widget
            operation: replaceItems
            args:
              items:
                - { label: 'North', value: 64 }
                - { label: 'South', value: 48 }
      - id: cue-title
        operations:
          - id: demo-set-title
            widgetId: demo-widget
            operation: setTitle
            args:
              title: 'Sales by region'

pinned:
  widgets:
    - id: demo-slide-title
      widgetType: vizchat/rich-text
      position: { x: 80, y: 24 }
      size: { width: 700, height: 130 }
      snapshot:
        content: ''
        config:
          typography:
            p: { fontSize: 24, color: { token: foreground } }
      bindings:
        content: 'slide.title'
    - id: demo-page-number
      widgetType: vizchat/rich-text
      position: { x: 1620, y: 960 }
      size: { width: 220, height: 100 }
      snapshot:
        content: ''
        config:
          typography:
            p: { fontSize: 14, color: { token: muted-foreground } }
      bindings:
        content: "slide.number + ' / ' + slides.length"
```

### `src/docs.mdx`

````mdx
# My Widget

{/* One sentence: what this is and who it is for. Write for the people using it, not about the implementation (frameworks, libraries, data structures).
Not the same sentence as `description` in package.json — both show on the detail page. */}

## When to use

{/* Three points: when to pick this over other widgets */}

- ...
- ...
- ...

## Operations

<WidgetOperations widgetRef="author/my-widget" />

## Example

{/* The top level is the snapshot's two keys, content and config. Field names must exist in snapshotSchema (checked at compile time). */}

```yaml
content:
  title: Quarterly sales
  items:
    - { id: q1, label: Q1, value: 120 }
    - { id: q2, label: Q2, value: 150 }
config: {}
```
````

### `src/i18n/de.json`

```json
{
  "viewState": {
    "empty": "Noch keine Einträge"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Anzeige",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Werte anzeigen",
        "_rjsf_description": "Zeigt den Wert jedes Eintrags neben seiner Beschriftung"
      }
    }
  }
}
```

### `src/i18n/en.json`

```json
{
  "viewState": {
    "empty": "No items yet"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Display",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Show values",
        "_rjsf_description": "Show each item's value next to its label"
      }
    }
  }
}
```

### `src/i18n/es.json`

```json
{
  "viewState": {
    "empty": "Aún no hay elementos"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Visualización",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Mostrar valores",
        "_rjsf_description": "Muestra el valor de cada elemento junto a su etiqueta"
      }
    }
  }
}
```

### `src/i18n/fr.json`

```json
{
  "viewState": {
    "empty": "Aucun élément pour l’instant"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Affichage",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Afficher les valeurs",
        "_rjsf_description": "Affiche la valeur de chaque élément à côté de son libellé"
      }
    }
  }
}
```

### `src/i18n/ja.json`

```json
{
  "viewState": {
    "empty": "まだ項目がありません"
  },
  "config": {
    "display": {
      "_rjsf_title": "!表示",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "値を表示",
        "_rjsf_description": "各項目のラベルの横に値を表示します"
      }
    }
  }
}
```

### `src/i18n/ru.json`

```json
{
  "viewState": {
    "empty": "Пока нет элементов"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Отображение",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Показывать значения",
        "_rjsf_description": "Показывать значение каждого элемента рядом с его подписью"
      }
    }
  }
}
```

### `src/i18n/zh.json`

```json
{
  "viewState": {
    "empty": "暂无条目"
  },
  "config": {
    "display": {
      "_rjsf_title": "!显示",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "显示数值",
        "_rjsf_description": "在每个条目的标签旁显示数值"
      }
    }
  }
}
```

### `src/index.tsx`

```tsx
import { inlineWidget } from '@vizchat/widget-sdk/react';
import definition from './definition';
import { View } from './View';

export default inlineWidget(definition, { component: View });
```

### `src/View.tsx`

```tsx
import { useWidgetState, useWidgetT } from '@vizchat/widget-sdk/react';
import definition from './definition';

export function View() {
  const { content, config } = useWidgetState(definition);
  const t = useWidgetT('viewState');

  if (content.items.length === 0) {
    return (
      <div className="text-body-medium flex h-full w-full items-center justify-center text-muted-foreground">
        {t('empty')}
      </div>
    );
  }

  return (
    <div className="flex h-full w-full flex-col gap-3 overflow-hidden">
      {content.title && <h2 className="text-title-large">{content.title}</h2>}
      <ul className="flex flex-col gap-2">
        {content.items.map((item) => (
          // data-vizchat-item: the canvas uses it to frame this item and anchor captions during narration
          <li
            key={item.id}
            data-vizchat-item={item.id}
            className="text-body-medium flex justify-between"
          >
            <span>{item.label}</span>
            {config.display.showValues && <span className="tabular-nums">{item.value}</span>}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## nested

### `package.json`

```json
{
  "name": "@author/my-widget",
  "version": "1.0.0",
  "license": "Apache-2.0",
  "private": true,
  "type": "module",
  "vizchat": {
    "openSource": true,
    "mount": "nested",
    "displayName": "My Widget",
    "sizeConfig": {
      "width": 400,
      "height": 300,
      "minWidth": 250,
      "minHeight": 150,
      "maxWidth": 1000,
      "maxHeight": 800
    }
  },
  "dependencies": {
    "@vizchat/widget-sdk": ">=<platform version>",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@types/node": "^24.13.3",
    "@vizchat/widget-toolchain": ">=<platform version>",
    "typescript": "^6.0.3"
  },
  "scripts": {
    "build": "vizchat-widget build",
    "typecheck": "tsc --noEmit",
    "test": "vizchat-widget test"
  }
}
```

### `pnpm-workspace.yaml`

```
# pnpm only installs package versions published at least a day ago (minimumReleaseAge).
# Packages from the VizChat registry are published by the platform, and a library you
# just published must be usable right away, so they are exempt — the same rule VizChat
# uses when it compiles this widget in the cloud.
minimumReleaseAgeExclude:
  - '@vizchat/*'
  - '@vizw/*'
```

### `src/definition.ts`

```ts
/**
 * MyWidget's data contract: the snapshot's shape, its defaults and the ops. Written the same way for inline and nested.
 *
 * - `snapshotSchema`: content holds the data the author provides; config holds display options adjustable in the property panel.
 *   Put each field's meaning, unit and constraints in `.describe()` (in English) — agents and the property panel both read it.
 * - `defaultSnapshot`: what shows when placed on the canvas before any data. Use neutral placeholders, not data that looks real.
 * - `ops`: what agents and demo scripts can do to this widget. Each op has a one-sentence English `description`.
 */

import { z } from 'zod';
import { defineWidget } from '@vizchat/widget-sdk';

const ItemSchema = z.object({
  id: z.string(),
  label: z.string().describe('Text shown for the item.'),
  value: z.number().describe('Numeric value shown next to the label.'),
});

export default defineWidget({
  // Whether the board's frame (frameStyle) applies to this widget: fill / padding / edge (corners, shadow, border).
  // All three are required. Leave spacing to the frame (padding: follow) and add no padding on the root; content that fills the box (photos, PDFs)
  // uses fill / padding: 'none'; content unreadable without a panel (code, tables) uses fill: 'solid'.
  frameStyle: { fill: 'follow', padding: 'follow', edge: 'follow' },
  snapshotSchema: z.object({
    content: z.object({
      title: z.string().default('').describe('Heading above the list; empty hides it.'),
      items: z.array(ItemSchema).default([]),
    }),
    config: z.object({
      display: z.object({
        showValues: z.boolean().default(true).describe('Show each item value.'),
      }),
    }),
  }),

  defaultSnapshot: {
    content: {
      title: 'Title',
      items: [
        { id: 'a', label: 'A', value: 10 },
        { id: 'b', label: 'B', value: 20 },
        { id: 'c', label: 'C', value: 30 },
      ],
    },
    config: { display: { showValues: true } },
  },

  ops: ({ op, collectionOps }) => ({
    // addItems / updateItems / removeItems / replaceItems, keyed by collection name: addItems({ items: [...] })
    ...collectionOps({ items: { requiredInputFields: ['label', 'value'] } }),

    setTitle: op(
      {
        description: 'Replace the heading above the list. An empty string hides it.',
        args: z.object({ title: z.string() }),
      },
      (snapshot, { title }) => ({ ...snapshot, content: { ...snapshot.content, title } }),
    ),
  }),
});
```

### `src/demo.stb`

```yaml
# Demo script: every declared op must be demonstrated at least once (checked at compile time); referencing an op that doesn't exist also fails the compile.
config:
  sourceLocale: en
slides:
  - id: slide-1
    title: 'My Widget'
    markedText: 'This is My Widget. {@cue-create}Here it is with three items.'
    cues:
      - id: cue-create
        operations:
          - id: demo-create
            widgetId: demo-widget
            widgetType: author/my-widget@draft
            operation: canvas_createWidget
            args:
              position: { x: 120, y: 120 }
              width: 400
              height: 300
              title: 'My Widget'
              data:
                initialSnapshot:
                  content:
                    title: 'Quarterly sales'
                    items:
                      - { id: q1, label: 'Q1', value: 120 }
                      - { id: q2, label: 'Q2', value: 150 }
                      - { id: q3, label: 'Q3', value: 90 }
                  config: {}

  - id: slide-2
    title: 'Editing items'
    markedText: '{@cue-add}Add the fourth quarter. {@cue-update}Correct the third. {@cue-remove}Drop the first.'
    cues:
      - id: cue-add
        operations:
          - id: demo-reuse-slide-2
            operation: canvas_reuseWidget
            args:
              widgets:
                - { id: demo-widget }
          - id: demo-add-items
            widgetId: demo-widget
            operation: addItems
            args:
              items:
                - { id: q4, label: 'Q4', value: 180 }
      - id: cue-update
        operations:
          - id: demo-update-items
            widgetId: demo-widget
            operation: updateItems
            args:
              items:
                ids: [q3]
                updates: { value: 110 }
      - id: cue-remove
        operations:
          - id: demo-remove-items
            widgetId: demo-widget
            operation: removeItems
            args:
              ids: [q1]

  - id: slide-3
    title: 'Replacing everything'
    markedText: '{@cue-replace}Swap in a new list. {@cue-title}And give it a new heading.'
    cues:
      - id: cue-replace
        operations:
          - id: demo-reuse-slide-3
            operation: canvas_reuseWidget
            args:
              widgets:
                - { id: demo-widget }
          - id: demo-replace-items
            widgetId: demo-widget
            operation: replaceItems
            args:
              items:
                - { label: 'North', value: 64 }
                - { label: 'South', value: 48 }
      - id: cue-title
        operations:
          - id: demo-set-title
            widgetId: demo-widget
            operation: setTitle
            args:
              title: 'Sales by region'

pinned:
  widgets:
    - id: demo-slide-title
      widgetType: vizchat/rich-text
      position: { x: 80, y: 24 }
      size: { width: 700, height: 130 }
      snapshot:
        content: ''
        config:
          typography:
            p: { fontSize: 24, color: { token: foreground } }
      bindings:
        content: 'slide.title'
    - id: demo-page-number
      widgetType: vizchat/rich-text
      position: { x: 1620, y: 960 }
      size: { width: 220, height: 100 }
      snapshot:
        content: ''
        config:
          typography:
            p: { fontSize: 14, color: { token: muted-foreground } }
      bindings:
        content: "slide.number + ' / ' + slides.length"
```

### `src/docs.mdx`

````mdx
# My Widget

{/* One sentence: what this is and who it is for. Write for the people using it, not about the implementation (frameworks, libraries, data structures).
Not the same sentence as `description` in package.json — both show on the detail page. */}

## When to use

{/* Three points: when to pick this over other widgets */}

- ...
- ...
- ...

## Operations

<WidgetOperations widgetRef="author/my-widget" />

## Example

{/* The top level is the snapshot's two keys, content and config. Field names must exist in snapshotSchema (checked at compile time). */}

```yaml
content:
  title: Quarterly sales
  items:
    - { id: q1, label: Q1, value: 120 }
    - { id: q2, label: Q2, value: 150 }
config: {}
```
````

### `src/i18n/de.json`

```json
{
  "viewState": {
    "empty": "Noch keine Einträge"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Anzeige",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Werte anzeigen",
        "_rjsf_description": "Zeigt den Wert jedes Eintrags neben seiner Beschriftung"
      }
    }
  }
}
```

### `src/i18n/en.json`

```json
{
  "viewState": {
    "empty": "No items yet"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Display",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Show values",
        "_rjsf_description": "Show each item's value next to its label"
      }
    }
  }
}
```

### `src/i18n/es.json`

```json
{
  "viewState": {
    "empty": "Aún no hay elementos"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Visualización",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Mostrar valores",
        "_rjsf_description": "Muestra el valor de cada elemento junto a su etiqueta"
      }
    }
  }
}
```

### `src/i18n/fr.json`

```json
{
  "viewState": {
    "empty": "Aucun élément pour l’instant"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Affichage",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Afficher les valeurs",
        "_rjsf_description": "Affiche la valeur de chaque élément à côté de son libellé"
      }
    }
  }
}
```

### `src/i18n/ja.json`

```json
{
  "viewState": {
    "empty": "まだ項目がありません"
  },
  "config": {
    "display": {
      "_rjsf_title": "!表示",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "値を表示",
        "_rjsf_description": "各項目のラベルの横に値を表示します"
      }
    }
  }
}
```

### `src/i18n/ru.json`

```json
{
  "viewState": {
    "empty": "Пока нет элементов"
  },
  "config": {
    "display": {
      "_rjsf_title": "!Отображение",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "Показывать значения",
        "_rjsf_description": "Показывать значение каждого элемента рядом с его подписью"
      }
    }
  }
}
```

### `src/i18n/zh.json`

```json
{
  "viewState": {
    "empty": "暂无条目"
  },
  "config": {
    "display": {
      "_rjsf_title": "!显示",
      "_rjsf_description": "",
      "showValues": {
        "_rjsf_title": "显示数值",
        "_rjsf_description": "在每个条目的标签旁显示数值"
      }
    }
  }
}
```

### `src/index.ts`

```ts
import { nestedWidget } from '@vizchat/widget-sdk/nested';
import definition from './definition';

export default nestedWidget(definition, {
  // Called once after the handshake: build the DOM skeleton only; data is drawn in render
  mount(ctx) {
    ctx.root.className = 'flex h-full w-full flex-col gap-3 overflow-hidden';
  },

  // Called for the first frame and after every snapshot change. This redraws everything; compare snapshot with prev to update only part
  render(snapshot, _prev, ctx) {
    const { root } = ctx;
    root.replaceChildren();

    if (snapshot.content.items.length === 0) {
      const empty = document.createElement('p');
      empty.className = 'm-auto text-body-medium text-muted-foreground';
      empty.textContent = ctx.t('viewState')('empty');
      root.append(empty);
      return;
    }

    if (snapshot.content.title) {
      const title = document.createElement('h2');
      title.className = 'text-title-large';
      title.textContent = snapshot.content.title;
      root.append(title);
    }

    const list = document.createElement('ul');
    list.className = 'flex flex-col gap-2';
    for (const item of snapshot.content.items) {
      const row = document.createElement('li');
      row.className = 'flex justify-between text-body-medium';
      // data-vizchat-item: the canvas uses it to frame this item and anchor captions during narration
      row.dataset.vizchatItem = item.id;
      const label = document.createElement('span');
      label.textContent = item.label;
      row.append(label);
      if (snapshot.config.display.showValues) {
        const value = document.createElement('span');
        value.className = 'tabular-nums';
        value.textContent = String(item.value);
        row.append(value);
      }
      list.append(row);
    }
    root.append(list);
  },
});
```

## library

### `package.json`

```json
{
  "name": "@author/my-widget",
  "version": "1.0.0",
  "license": "Apache-2.0",
  "private": true,
  "type": "module",
  "vizchat": {
    "openSource": true,
    "displayName": "My Widget"
  },
  "exports": {
    ".": "./src/index.ts"
  },
  "dependencies": {},
  "devDependencies": {
    "@types/node": "^24.13.3",
    "@vizchat/widget-toolchain": ">=<platform version>",
    "typescript": "^6.0.3"
  },
  "scripts": {
    "build": "vizchat-widget build",
    "typecheck": "tsc --noEmit",
    "test": "vizchat-widget test"
  }
}
```

### `pnpm-workspace.yaml`

```
# pnpm only installs package versions published at least a day ago (minimumReleaseAge).
# Packages from the VizChat registry are published by the platform, and a library you
# just published must be usable right away, so they are exempt — the same rule VizChat
# uses when it compiles this widget in the cloud.
minimumReleaseAgeExclude:
  - '@vizchat/*'
  - '@vizw/*'
```

### `src/index.ts`

```ts
/**
 * MyWidget: code other widgets import (`import { … } from '<this package>'`).
 * Everything exported here needs explicit types (parameters, return values, exported constants),
 * so its declarations can be generated file by file when the library is published.
 */

/** A closed numeric interval. */
export type Range = readonly [min: number, max: number];

/** Clamp `value` into `range`. */
export function clamp(value: number, [min, max]: Range): number {
  return Math.min(max, Math.max(min, value));
}

/** Map `value` from one range onto another, linearly. */
export function rescale(value: number, from: Range, to: Range): number {
  const t = from[1] === from[0] ? 0 : (value - from[0]) / (from[1] - from[0]);
  return to[0] + t * (to[1] - to[0]);
}
```
