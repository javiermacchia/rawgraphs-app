# Plan: Show application version in the app footer

All edits target a single file: `src/components/Footer/Footer.js`.

1. **Remove the TODO comment and commented-out variable** (lines 7-8).

   Delete these two lines:
   ```
   // #TODO add commit hash
   // const commitHash = process.env.REACT_APP_VERSION || 'dev'
   ```

2. **Add the version variable inside the component body** (after line 10, before the `return`).

   Insert:
   ```js
   const version = process.env.REACT_APP_VERSION || 'dev'
   ```

3. **Render the version in the empty column** (line 49).

   Replace the empty `<p className="Xsmall"></p>` with:
   ```jsx
   <p className="Xsmall">
     <span title={version}>Version {version}</span>
   </p>
   ```

No other files are touched. No new imports or dependencies are needed.
