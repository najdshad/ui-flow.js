```markdown
# ui-flow.js - Enhanced Specification

## Project Overview
A lightweight, zero-dependency web sketching tool for developers to create UI flow diagrams and export them as AI-readable ASCII art in Markdown format.

## Tech Stack
* **Frontend**: Vanilla JavaScript (ES6+) + HTML5 Canvas.
* **Styling**: CSS Grid/Flexbox.
* **Dependencies**: None.
* **Persistence**: `localStorage` (Auto-save/restore state on reload).
* **Bundle Size**: Under 50KB.

---

## UI Layout

### Canvas Area
* **Viewport**: Scrollable/expandable with a 40px grid.
* **Interactivity**: Supports box placement, dragging, and arrow drawing.
* **Live Preview**: Optional toggleable text area showing real-time ASCII output.

### Toolbar (Top Bar)
* **Tools**: Box Tool (1), Arrow Tool (2), Delete Tool (3).
* **Actions**: Clear All (Reset) button.

### Export Panel (Bottom Bar)
* **Primary Actions**: "Download .md" and "Copy to Clipboard" buttons.

---

## Interaction Model

### 1. Selection & Manipulation
* **Click**: Select an element (box or arrow).
* **Drag**: Move a box across the canvas; connected arrows re-route in real-time.
* **Snap**: All movement and creation snaps to the 40px grid.

### 2. Box Management
* **Creation**: Click empty space to add a box centered at the grid intersection.
* **Editing**: Double-click box for inline text input; `Enter` to save, `Esc` to cancel.
* **Sizing**: Width = `max(text.length + 4, 8)` characters; Height = 3 lines.

### 3. Arrow System (Manhattan Routing)
* **Creation**: Click Source Box -> Drag "ghost" line -> Release on Destination Box.
* **Routing**: Arrows use 90-degree "elbows" (orthogonal) for cleaner ASCII representation.
* **Labeling**: Double-click arrow to cycle: `None` -> `(valid)` -> `(invalid)`.
* **Constraints**: No self-references and max 1 connection between any two boxes.

### 4. Keyboard Shortcuts
* **`1`, `2`, `3`**: Switch between Box, Arrow, and Delete tools.
* **`Del` / `Backspace`**: Remove the currently selected element.
* **`Ctrl+C`**: Instantly copy ASCII to clipboard.

---

## ASCII Export Format

### Orthogonal Logic
Boxes connect via horizontal (`-`) and vertical (`|`) characters, using `+` for corners.

**Example Output:**
```text
+-----------+       +-------------+
| Login     |-------| Validate    |
| Screen    |       | Credentials |
+-----------+       +-------------+
      |                    |
      | (invalid)          | (valid)
      v                    v
+-----------+       +-------------+
| Error     |       | Dashboard   |
| Message   |       | Screen      |
+-----------+       +-------------+

```

---

## Data Structures

### Application State

```javascript
{
  boxes: [
    { id: string, text: string, x: number, y: number, w: number, h: 3 }
  ],
  arrows: [
    { id: string, from: string, to: string, label: string }
  ],
  settings: {
    selectedTool: "box" | "arrow" | "delete",
    selectedId: string | null
  }
}

```

---

## Implementation Phases

1. **Phase 1: Core Engine**: Canvas rendering with 40px grid and `localStorage` sync.
2. **Phase 2: Box Interaction**: Implement drag-to-move and snapping logic.
3. **Phase 3: Manhattan Routing**: Algorithm to calculate L-shaped paths and ghost-line previews.
4. **Phase 4: ASCII Translation**: Coordinate-to-character mapping for `-`, `|`, and `+`.
5. **Phase 5: Export & Polish**: Keyboard listeners and `.md` file generation.

---

## Technical Constraints

* **Max Elements**: 50 total for performance and ASCII clarity.
* **Browser**: Modern ES6+.
* **Size**: Total JS/CSS/HTML must remain under 50KB.
