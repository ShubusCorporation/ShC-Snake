# shc-snake — Recommendations

This file lists recommended improvements and modernizations for `shc-snake.htm`.

## Priority (High)
- Replace usage of `document.onkeydown` / `event` with standard `addEventListener('keydown', handler)` and `removeEventListener`.
- Replace `arguments.callee` usage — it is not allowed in strict mode and is deprecated.
- Replace recursive `aiSearchPath` (DFS-like) with BFS to guarantee shortest-path search and avoid deep recursion.
- Avoid assigning raw HTML via `innerHTML` where possible; use `createElement` / `appendChild` to reduce risks and improve clarity.
- Increase minimum `snDelay` to a reasonable threshold (e.g., 20ms) to prevent extremely tight loops.

## Medium
- Refactor code to use `let` / `const` and modularize: separate UI, game logic and AI code.
- Maintain an internal snake data structure (array of segment coordinates) instead of attaching custom properties to `style` objects (`segX` / `segY`).
- Improve accessibility: add `aria` attributes to dialogs and ensure focus management.
- Add unit tests for AI pathfinding and collision logic where practical.

## Low / Nice-to-have
- Replace browser detection (`navigator.appName == "Netscape"`) with feature detection.
- Use CSS classes for styling rather than inline style properties where feasible.
- Provide configuration options (e.g. speed, board size) and store high score in `localStorage`.
- Add touch controls for mobile compatibility.

---
If you want, I can prepare a follow-up pull request implementing a subset of these (e.g., BFS AI + modern event handling).