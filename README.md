# ui-flow.js

A lightweight, zero-dependency web sketching tool for creating UI flow diagrams and exporting them as AI-readable ASCII art in Markdown format.

## Features

- **Browser-based**: No installation required - just open `index.html`
- **Box Tool**: Click to add boxes, double-click to edit text
- **Arrow Tool**: Draw connections between boxes with Manhattan routing
- **Delete Tool**: Remove elements by clicking
- **Grid Snapping**: All elements snap to 40px grid
- **Auto-save**: State persists via `localStorage`
- **Export**: Download as `.md` or copy ASCII to clipboard
- **Keyboard Shortcuts**:
  - `1`, `2`, `3`: Switch between Box, Arrow, and Delete tools
  - `Del`/`Backspace`: Remove selected element
  - `Ctrl+C`: Copy ASCII to clipboard

## Getting Started

1. Clone this repository
2. Open `index.html` in any modern browser
3. Start creating your UI flow diagram

## Tech Stack

- Vanilla JavaScript (ES6+)
- HTML5 Canvas
- CSS Grid/Flexbox
- Zero external dependencies
- Bundle size: Under 50KB

## License

See LICENSE file for details.
