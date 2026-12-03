# Launch Learning Curve Simulator

Browser-only Wright's Law simulator for launch cost. Vanilla ES modules, no dependencies, no build step. Live at https://emhoffert.github.io/launch-learning-curve/ (Stanford SSL theme: `?theme=ssl`).

## Family
- This is the first of a family of learning simulators: Launch, then Space PV (`../space-pv-learning-curve`), then possibly Laser.
- Launch's Standalone UX is the canonical design system for the family. Space PV copies its `styles.css` byte-for-byte.
- `theme-ssl.css` is a byte-for-byte copy of Space PV's. Change it there first, then copy it here, so the two never diverge.

## Rules
- **Standalone must stay visually unchanged** unless the task is to change it. Verify by pixel-comparing against the live site.
- **The SSL theme lives only in `theme-ssl.css`**, with every rule scoped to `:root[data-theme='ssl']`. The same HTML and JS serve both themes.
- **Math changes are rare and deliberate.** `tests/regression.test.js` pins the default outputs. Don't change a pinned value without saying why.
- **The chart estimates label widths** (about 7 px per character for 12px bold). After any font or label change, check label collisions at 390 px in Linear and Log–log, with When? and How sure? on.

## Commands
- Tests: `npm test` (`node --test`)
- Serve: `python3 -m http.server 8765 --bind 127.0.0.1`, then open `/index.html`. ES modules don't load from `file://`.
- Browser checks: not committed in this repo. Use `../space-pv-learning-curve/tools/cdp.mjs` as the headless-Chrome driver.

## Release
- Feature branch → PR to `main`.
- GitHub Pages builds automatically from `main` (legacy build).
- Releases are annotated tags only, with the message `Version X.Y.Z - <summary>`. Don't create GitHub Releases.
- Head branches delete automatically on merge.
- Use the `release` skill.
