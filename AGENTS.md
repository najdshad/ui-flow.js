# ui-flow.js - Agent Guidelines

## Development Commands
- No build system required - open `index.html` directly in a browser
- No test suite exists
- No linting configured

## Code Style Guidelines
- **Language**: Vanilla JavaScript (ES6+), HTML5 Canvas, CSS Grid/Flexbox
- **Dependencies**: Zero external libraries
- **Bundle Size**: Must remain under 50KB total (JS/CSS/HTML)
- **State Management**: Use `localStorage` for auto-save/restore

## Naming Conventions
- Variables: camelCase
- Object properties: camelCase
- IDs: string-based (e.g., `box-1`, `arrow-1`)
- Constants: UPPER_SNAKE_CASE

## Data Structures
- Box: `{ id, text, x, y, w, h }`
- Arrow: `{ id, from, to, label }`
- Use 40px grid snapping for all coordinates

## Constraints
- Max 50 elements (boxes + arrows)
- Use Manhattan routing (orthogonal 90-degree turns) for arrows
- Labels cycle: None → (valid) → (invalid)
