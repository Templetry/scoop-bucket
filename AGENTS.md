# AGENTS.md

Public Scoop bucket for the Templetry CLI (`templetry`) and MCP server (`templetry-mcp`) on Windows.

## Generated files
- In `bucket/templetry.json`, `version` and each `architecture.*.url` and `.hash` are written by `bin/update.sh` from the latest `Templetry/engine` release. Do not hand-edit them.
- Other manifest fields are edited by hand and kept by the script. Release URL names are also hardcoded in `bin/update.sh` and `autoupdate`: change them together.
- `.github/workflows/autoupdate.yml` runs daily (or on `engine-released`), checks the result and commits to `main`. Pull before editing.

## Check a change
- `./bin/check.sh` (needs bash, `jq`, `curl`, network): valid JSON, matching url/hash counts, URLs on the manifest version and resolving, 64-character hashes.
- It does not verify that a hash matches its file. CI (`check.yml`) runs it on pull requests, pushes to `main`, weekly and by hand.
- After running `bin/update.sh`, always run `bin/check.sh`: a missing asset can leave an empty hash without stopping the update.

## Do not
- Do not type versions or hashes by hand, or compute hashes yourself: they come from the release's `SHA256SUMS`.
- Do not commit or push unless asked. Use the configured git identity, with no `Co-Authored-By` or other trailers.
