# VibePanda Desktop

Release artifacts for the VibePanda Desktop macOS app (Apple Silicon).

Download the latest version from the [Releases](../../releases) page. Existing installs auto-update on launch.

## Release Channels

| Channel | Version format | GitHub Release type | Update file |
|---------|---------------|-------------------|-------------|
| **Dev** | `v0.2.0-dev.1` | Prerelease | `dev-mac.yml` |
| **Stable** | `v0.2.0` | Release | `latest-mac.yml` |

Dev apps receive dev updates. Stable apps receive stable updates. `electron-updater` routes automatically based on the app's version string.

## Publishing

From the main project repo:

```bash
# Dev release (default) — auto-increments v0.2.0-dev.1, -dev.2, etc.
./scripts/build-electron.sh --publish

# Production release — uses version from electron/package.json
./scripts/build-electron.sh --publish --prod
```

### Full workflow

1. Make changes to `electron/` or `docker/terminal-server/`
2. Bump version in `electron/package.json` if needed
3. Run `./scripts/build-electron.sh --publish` to ship a dev build
4. Test the dev build (existing dev installs auto-update)
5. When ready: `./scripts/build-electron.sh --publish --prod`
6. Commit the updated `src/lib/electron-compat.ts` and push to deploy

### What the build script does

1. Installs dependencies
2. Builds the embedded terminal server
3. Computes SHA-256 hash of terminal server sources
4. Updates `src/lib/electron-compat.ts` with the expected hash
5. Compiles Electron TypeScript
6. Packages with electron-builder (signs + notarizes if Apple credentials are set)
7. Publishes to this repo via `gh release create`

## Auto-Update

The app uses `electron-updater` to check this repo for new releases on startup.

**Hash-based compatibility check:** The web app knows the expected terminal server hash. If the running desktop app has a different hash, an update banner appears prompting the user to update.

| State | UI |
|-------|-----|
| Hash matches | Hidden |
| Mismatch + update downloaded | Blocking modal: "Restart & Update" |
| Mismatch + downloading | Spinner modal |
| Mismatch + no update yet | Dismissible warning banner |

## CI Change Detection

The main repo has a GitHub Actions workflow that posts a PR comment when electron or terminal server files change, reminding to publish a new build after merge.

## Requirements

- macOS (Apple Silicon)
- For signed builds: `APPLE_ID`, `APPLE_ID_PASSWORD`, `APPLE_TEAM_ID` env vars
- `gh` CLI authenticated for publishing
