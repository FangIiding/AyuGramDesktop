---
name: ayugram-spoiler-maint
description: >-
  Maintain, modify, build, and release the FangIiding/AyuGramDesktop Windows
  desktop Telegram client fork (AyuGramDesktop v7.2.9 + blocked-user
  auto-spoiler mosaic for all group message types). Use this skill whenever
  modifying blocked-user spoiler behavior, building AyuGram.exe on Windows,
  syncing upstream AyuGram/AyuGramDesktop, preparing clean upstream PRs, or
  publishing GitHub Releases.
---

# AyuGramDesktop Spoiler Maintenance & Build Runbook

## Repository Overview

| Item | Value |
| --- | --- |
| **Repository** | `https://github.com/FangIiding/AyuGramDesktop` (Official Public Fork of `AyuGram/AyuGramDesktop`, branch `dev`) |
| **Upstream Remote** | `https://github.com/AyuGram/AyuGramDesktop.git` |
| **Base Version** | `AyuGramDesktop` `v7.2.9` (upstream `dev` @ `0f2a31b`) |
| **Build Toolchain (Win64)** | Visual Studio 2026 (`18`) with MSVC `14.44` (`v144.4`) + C++ ATL/MFC `14.44` + Windows 11 SDK `10.0.26100.0`, Ninja, Git, Python 3 |
| **Portable Mode** | Windows builds use the executable directory (`tdata/` next to `Telegram.exe` / `AyuGram.exe`) with auto-update disabled when `DESKTOP_APP_SPECIAL_TARGET` is empty |

For the full file-level architecture, commit map, and pitfall catalog, read [architecture.md](./references/architecture.md).

---

## Core Engineering Rules

1. **Maintain Minimal Upstream Diff:**
   - Keep fork changes cleanly separated by concern:
     1. Blocked-user auto-spoiler mosaic (`feat: automatically apply official spoiler mosaic to blocked users in groups`) — touches only the 16 feature files under `Telegram/SourceFiles/` and `Telegram/Resources/langs/lang.strings`.
     2. Workspace maintenance skill (`docs: add workspace agent skill for maintenance and builds`) — isolated under `.agents/skills/`.
   - **Never commit** local machine-specific build workarounds (`Telegram/build/prepare/prepare.py`, `cmake/` submodule tweaks) into feature commits.
2. **Use Official Native Telegram Spoiler Primitives:**
   - Text, captions, chat list previews, and notifications use `EntityType::Spoiler` (strip pre-existing `EntityType::Spoiler` before inserting `[0, text.size())` at `entities.begin()` to avoid nested-flag cancellation in `Ui::Text::BlockParser`).
   - Photos, videos, GIFs, albums, and round video messages use native `Data::MediaPhoto::hasSpoiler()` / `Data::MediaFile::hasSpoiler()` + `Ui::PreloadImageSpoiler()`.
   - All remaining media (stickers, dice, voice, audio, files, webpage previews, polls, locations, contacts, etc.) use `Ui::FillSpoilerRect(..., Ui::DefaultImageSpoiler().frame(...))` with click-to-reveal `revealAnimation`, `base::weak_ptr` callbacks, and proper `hasHeavyPart()` / `unloadHeavyPart()` / `hideSpoilers()` / `revealSpoilers()` integration.
3. **Windows Build Hygiene (VS 2026 + Ninja + UTF-8):**
   - Initialize the shell with `vcvars64.bat -vcvars_ver=14.44`.
   - Always set `CL=/utf-8` so non-UTF-8 system locales (e.g. CP936) do not fail third-party targets (`cmark-gfm`) on `warning C4819` under `/WX`.
   - When configuring with `-G "Ninja Multi-Config"`, do **not** pass the bare `x64` argument (`cmake/run_cmake.py` rejects `x64` for non-VS generators).

---

## Standard Workflows

### 1. Configuring & Building Release x64 (Windows)
1. Prepare third-party libraries once (from `<BuildPath>`):
   ```cmd
   call "C:\Program Files\Microsoft Visual Studio\18\Community\VC\Auxiliary\Build\vcvars64.bat" -vcvars_ver=14.44
   tdesktop\Telegram\build\prepare\win.bat
   ```
2. Configure CMake (only needed once or when adding/removing source files):
   ```cmd
   cd tdesktop\Telegram
   configure.bat -G "Ninja Multi-Config" -D TDESKTOP_API_ID=2040 -D TDESKTOP_API_HASH=b18441a1ff607e10a989891a5462e627
   ```
3. Build or incrementally rebuild `AyuGram.exe`:
   ```cmd
   set "CL=/utf-8"
   cmake --build <BuildPath>\tdesktop\out --config Release --target Telegram -- -j 10
   ```
   - Output binary: `out\Release\AyuGram.exe` (+ `out\Release\modules\x64\d3d\d3dcompiler_47.dll`).
   - Incremental rebuilds after editing C++ source files typically take 1–3 minutes.

### 2. Packaging & Publishing a GitHub Release
1. Verify `git diff HEAD -- Telegram/SourceFiles Telegram/Resources` is clean and all modified source files precede the compiled binary timestamp.
2. Package `AyuGram.exe` (optionally named `Telegram.exe` for drop-in Telegram Portable replacement) + `modules\x64\d3d\d3dcompiler_47.dll` + `README.md` into a zip archive.
3. Tag the feature commit (e.g. `v7.2.9-spoiler-blocked`), push `dev` and the tag, and publish the GitHub Release with SHA-256 verification.

### 3. Syncing Upstream `AyuGram/AyuGramDesktop` Updates
1. Fetch upstream: `git fetch upstream dev` (or `origin dev` depending on remote naming).
2. Stash any local build-script adjustments (`prepare.py`), rebase fork commits cleanly onto upstream `dev`, and run `git submodule update --init --recursive`.
3. Re-run `win.bat` only if upstream updated third-party library versions, then rebuild Release and verify blocked-user spoiler behavior across text, media, and stickers.
4. Push with `--force-with-lease` and publish a new Release.

### 4. Preparing Clean Upstream PRs
- **Never open an upstream PR directly from `dev`** (it sets `_spoilerFromBlocked = true` by default for out-of-the-box personal use and includes the workspace skill commit).
- Branch cleanly off upstream `dev` (e.g. `feat/spoiler-from-blocked`), cherry-pick the feature commit, and apply upstream PR hygiene:
  1. Change `_spoilerFromBlocked` default from `true` → `false` and unify Hide vs. Spoiler into a mutually exclusive mode (`Off` / `Spoiler` / `Hide`) honoring `filtersEnabled()`.
  2. Factor the generic media spoiler overlay helper out of `history_view_message.cpp` into `Telegram/SourceFiles/ayu/features/filters/` to minimize merge conflicts against upstream `tdesktop`.
  3. Scope `PeerUpdate::Flag::IsBlocked` view refreshes to items matching affected peers rather than refreshing every loaded item in the chat.
