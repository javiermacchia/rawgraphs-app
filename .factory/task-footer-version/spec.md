# Task: Show application version in the app footer

## Problem

The footer component (`src/components/Footer/Footer.js`) has an unresolved `#TODO add commit hash` comment and a commented-out line sketching the intended approach (`process.env.REACT_APP_VERSION || 'dev'`). One of its columns renders an empty `<p className="Xsmall">`, wasting space where the version string should appear. Users currently have no way to identify which build they are running when reporting issues.

## Scope

Single-file change: `src/components/Footer/Footer.js`. No new dependencies, no imports from outside `src/`.

## Acceptance Criteria

- [ ] The version string is rendered in the previously empty `<p className="Xsmall">` column (line 49).
- [ ] The version is obtained via `process.env.REACT_APP_VERSION || 'dev'`, matching the approach already sketched in the commented-out line.
- [ ] The `#TODO add commit hash` comment (line 7) and the commented-out variable declaration (line 8) are removed.
- [ ] No other files are modified.
- [ ] No new dependencies are added.
- [ ] No imports from outside `src/` are introduced.
- [ ] The footer layout and surrounding elements remain unchanged.
