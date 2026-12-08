# Revision planner: notes for future changes

- The planner is one file, `index.html`, served by GitHub Pages at https://sirlegend123.github.io/Revision-support-/
- **Every time `index.html` changes, increase `<meta name="app-version" content="...">`** (format YYYY-MM-DD.N). The page compares this with the live copy and shows Sophie a "New version ready, Refresh" banner.
- Sophie's data lives in her browser under the localStorage key `revplanner.v1`. Keep that key and every existing field, or convert old data, so nothing she has saved is lost.
- Shared materials live in `materials.json` (see MATERIALS.md). Changing that file does not need a version bump, because the page loads it fresh each time.
