# moody-box

A minimal moodboard app for collecting and arranging visual inspiration on an infinite canvas.

## Features

- **Card types** — ideas, notes, images, links, and color palettes
- **Drag-and-drop** — arrange cards freely on a dot-grid canvas
- **Auto-save** — changes sync to a linked file on disk via the File System Access API (Chromium browsers)
- **Keyboard shortcuts** — `n` to add a card, `Esc` to close the modal, double-click canvas for quick-add
- **Zero dependencies** — single HTML file, no build step

## Setup

1. Create an empty `board.json` in the directory where you want to store your board data:

   ```json
   { "cards": [] }
   ```

2. Open `index.html` in Chrome (via `file://` or a local server).

3. Click **Link File** in the toolbar and select your `board.json`. This is a one-time step per browser — the file handle is remembered across sessions.

All changes (adding, deleting, dragging cards) will auto-save to the linked file.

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
