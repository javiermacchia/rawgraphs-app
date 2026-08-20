# Task: Show application version in the app footer

## Problem

The Footer component (`src/components/Footer/Footer.js`) has an unresolved `#TODO add commit hash` with a commented-out line sketching the intended approach (`process.env.REACT_APP_VERSION || 'dev'`). One of its columns currently renders an empty `<p className="Xsmall">` and does not display any useful information. Users have no way to tell which build of RAWGraphs they are looking at when reporting problems.

## Scope

Single-file change: `src/components/Footer/Footer.js` only.

## Acceptance Criteria

- [ ] The version string is rendered in the previously-empty column (the `<Col>` whose `<p className="Xsmall">` was empty), styled consistently with the surrounding footer text.
- [ ] The version is sourced from `process.env.REACT_APP_VERSION` with the fallback `'dev'` when the variable is not defined at build time, matching the approach already sketched in the commented-out line.
- [ ] The `#TODO add commit hash` comment is removed.
- [ ] No new dependencies are added and no imports from outside `src/` are introduced.
- [ ] No files other than `src/components/Footer/Footer.js` are modified.
