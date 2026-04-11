# PrismLauncher Pre-Launch Client Sync

Keep a PrismLauncher IridescentCraft instance in sync with the `main` branch automatically, so every launch picks up the latest configs, KubeJS scripts, datapacks, and mod metadata without needing to run a manual updater.

PrismLauncher supports per-instance pre-launch commands under **Settings → Custom Commands → Pre-launch command**. The command runs before Minecraft starts. Environment variables available:

- `$INST_DIR` — instance root (contains `instance.cfg`, `mmc-pack.json`, `.minecraft`)
- `$INST_MC_DIR` — the `.minecraft` directory
- `$INST_JAVA` — Java path
- `$INST_JAVA_ARGS` — JVM args

## Two modes

### Mode A — Dev / git clone instance

If your PrismLauncher instance is a git clone (e.g., via GitHub Desktop), use:

```
git -C "%INST_DIR%" pull --ff-only
```

Pros: instant, git-native, rollback via git history, no custom scripts.

Cons: requires the instance to be a git clone and `git` on PATH.

### Mode B — Tester / installed instance

For testers using `distribution/client/install.ps1` — their instance is a copy of the packaged client, not a git clone. They use `sync_client.ps1` which:

1. Hits the GitHub API for the latest main commit SHA (10s timeout)
2. Compares against `.icraft_last_sha` in the instance root
3. If they match, prints "Up to date" and exits fast (~200ms total, no download)
4. If they differ, downloads the repo zip (60s timeout), overlays `config/`, `kubejs/`, `global_packs/`, `datapack_sources/`, `defaultconfigs/`, `patchouli_books/`, `resourcepacks/`, `shaderpacks/` onto the instance, mirrors `mods/.index/`, writes the new SHA, and invokes `download_mods.ps1` for any new JARs

`install.ps1` copies both `sync_client.ps1` and `sync_client.bat` into `$INST_MC_DIR` during initial install.

**PrismLauncher pre-launch command (Windows):**

```
powershell -ExecutionPolicy Bypass -File "%INST_MC_DIR%\sync_client.ps1"
```

Or via the bat wrapper:

```
"%INST_MC_DIR%\sync_client.bat"
```

## Failure handling

Both the API call and the zip download have short timeouts (10s / 60s). On any network failure the script prints a yellow warning and exits 0 so Minecraft still launches — "continuing with existing files" is always safer than blocking play.

## What it does NOT sync

Preserved from the instance:

- `world/` — save data
- `logs/`, `crash-reports/` — runtime output
- `backups/` — FastBack history
- `libraries/` — Forge/Minecraft libraries
- `mods/*.jar` — handled separately by `download_mods.ps1` (diff-aware, skips existing by filename)
- `options.txt` — player keybinds and graphics preferences
- `servers.dat` — server list
- `usercache.json`, `whitelist.json`, etc. — server-side only

## Verifying it works

Launch the instance once after setting the pre-launch command. Console output should be one of:

```
[IridescentCraft Sync] Instance: C:\...\IridescentCraft\.minecraft
[IridescentCraft Sync] Up to date (commit abc1234).
```

Or on first sync / new commit:

```
[IridescentCraft Sync] New commit: xyz9876 (was abc1234). Downloading...
[IridescentCraft Sync] Overlaid: config, kubejs, global_packs, mods/.index
[IridescentCraft Sync] Checking for new mod JARs...
[IridescentCraft Sync] Done — launching...
```
