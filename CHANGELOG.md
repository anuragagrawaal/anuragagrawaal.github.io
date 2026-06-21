# Changelog — anuragagrawaal.github.io

Branch: `claude/code-explanation-4xg849`
Date: 2026-06-21

## Summary of Changes

### 1. Code quality & bug fixes (commit 4fd4e03)
- Stopped the confetti animation loop once all pieces fall off screen (was running forever, wasting CPU).
- Fixed the "NO" button so it stays within the card boundaries, accounting for padding.
- Added a canvas resize handler and `devicePixelRatio` support for sharp rendering on HiDPI/retina screens.
- Added a fade-in / scale animation for the "YES" message.
- Confetti pieces now alternate between hearts and circles, with a gentle sideways drift.
- Switched to a passive touch listener for better mobile scroll performance.
- Removed duplicate files `valentine.html` and `anuragagrawaal.github.io.html` — `index.html` is now the single source of truth.

### 2. Valentine quiz decision tree (commit ff439fc)
- Added a branching question flow before the proposal: mood → date style → treat → ready.
- The mood answer branches to two different date-style questions, then paths converge — a real decision tree.
- Added a heart-based progress indicator showing quiz advancement.
- The proposal section stays hidden until the quiz completes, then fades in.

### 3. Personalized ending (commit 5e16159)
- Each choice is captured as the user moves through the tree.
- A recap line appears on the proposal reveal (chosen date + treat).
- The post-YES celebration message is tailored to mention the chosen date idea.
- Falls back gracefully to generic text if an answer is missing.

## Commit Log
| Commit | Date | Description |
|--------|------|-------------|
| 5e16159 | 2026-06-21 | Personalize quiz ending from the user's answers |
| ff439fc | 2026-06-21 | Add Valentine quiz decision tree before the proposal |
| 4fd4e03 | 2026-06-21 | Improve Valentine page: fix bugs, remove duplicates, polish UX |
