# moody-box

A minimal moodboard app for collecting and arranging visual inspiration on an infinite canvas.

## Features

- **Card types** — ideas, notes, images, links, and color palettes
- **Drag-and-drop** — arrange cards freely on a dot-grid canvas
- **Auto-save** — changes persist to IndexedDB automatically
- **Link a file** — link a `board.json` file once via the File System Access API; all changes sync to it silently (Chromium browsers)
- **Keyboard shortcuts** — `n` to add a card, `Esc` to close the modal, double-click canvas for quick-add
- **Zero dependencies** — single HTML file, no build step

## Usage

Open `index.html` in a browser. That's it.

To persist to a file on disk, click **Link File** in the toolbar and pick (or create) a `board.json`. The handle is remembered across sessions — subsequent saves happen automatically.

## Board Schema

The `board.json` file follows [`schema.json`](schema.json). Agents can edit it directly:

```json
{
  "cards": [
    {
      "id": 1,
      "type": "idea",
      "content": "Short thought or inspiration",
      "x": 200,
      "y": 150
    }
  ]
}
```

| Field     | Type    | Description                                                                 |
|-----------|---------|-----------------------------------------------------------------------------|
| `id`      | integer | Unique card ID. Must not collide with existing IDs.                         |
| `type`    | string  | One of: `idea`, `note`, `image`, `link`, `palette`                          |
| `content` | string  | Card text. For `image`: a URL. For `palette`: comma-separated hex colors.   |
| `x`       | number  | X position on canvas (0–4000)                                               |
| `y`       | number  | Y position on canvas (0–4000)                                               |

When editing `board.json` directly, click **Reload** in the app (or call `moodyBox.reload()`) to pick up changes.

## Programmatic API

The `window.moodyBox` object exposes:

```js
moodyBox.add(type, content, x, y) // 'idea' | 'note' | 'image' | 'link' | 'palette'
moodyBox.remove(id)
moodyBox.list()
moodyBox.reload()
moodyBox.clear()
```
