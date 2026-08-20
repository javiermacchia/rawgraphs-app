# Plan: Show application version in the app footer

**File:** `src/components/Footer/Footer.js`

1. **Remove the TODO comment** – Delete line 7 (`// #TODO add commit hash`).

2. **Uncomment the version variable** – Change line 8 from a comment (`// const commitHash = process.env.REACT_APP_VERSION || 'dev'`) to an active declaration inside the `Footer` component body (just after the opening of the function on line 10), so it is evaluated at render time:
   ```js
   const commitHash = process.env.REACT_APP_VERSION || 'dev'
   ```

3. **Populate the empty column** – Replace the empty `<p className="Xsmall"></p>` on line 49 with:
   ```jsx
   <p className="Xsmall">Version: {commitHash}</p>
   ```
   This renders the version inline in the existing column, reusing the same `Xsmall` CSS class already used by the adjacent column so the text is styled consistently.
