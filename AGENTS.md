Work in Codex with GitHub as the source of truth. Avoid cloud browser automation.
At session start, fetch the latest branch and fast-forward a clean checkout before editing. If Git transport is unavailable, read the current files and revisions via the GitHub connector. Preserve uncommitted work and inspect any divergence.
Use main as the publishing branch. Commit and push tested website updates to main unless Jack requests a separate draft. Verify GitHub Pages deployment when available.
Test changes, commit and push requested edits, then verify the remote revision. Use the GitHub connector if needed.
The website is static and lives in index.html at the repository root. Keep guest data and secrets out of the repository.
