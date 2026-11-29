# AyuGramDesktop Spoiler Architecture & Pitfall Reference

## Modular Change Map (Relative to Upstream `AyuGram/AyuGramDesktop`)

### 1. Blocked-User Auto-Spoiler Mosaic (`d7559f5`)
Automatically applies Telegram's official spoiler mosaic effect to all group/channel messages from blocked users, AyuGram shadow-banned users, blocked inline bots, and messages forwarded from blocked users (click to reveal; real-time block/unblock sync; private 1-on-1 DMs unaffected; default `true`):

- **Settings, Localization & Filter Controller:**
  - `Telegram/SourceFiles/ayu/ayu_settings.h` & `.cpp`: adds `rpl::variable<bool> _spoilerFromBlocked = true` with getter/setter/RPL producers and JSON persistence (`"spoilerFromBlocked"`).
  - `Telegram/Resources/langs/lang.strings`: adds `"ayu_FiltersSpoilerFromBlocked" = "Spoiler from Blocked Users"`.
  - `Telegram/SourceFiles/ayu/ui/settings/settings_filters.cpp`: adds the `ayu/spoilerFromBlocked` toggle right below `ayu/hideFromBlocked`, triggering `FiltersCacheController::rebuildCache()` and `FiltersCacheController::fireUpdate()`.
  - `Telegram/SourceFiles/ayu/features/filters/filters_controller.h` & `.cpp`:
    - `shouldSpoiler(item)`: returns `true` when `spoilerFromBlocked()` is enabled, `!item->out()`, `!item->isService()`, and sender (`!= chatPeer->id`), `viaBot()`, or forwarded `originalSender` (`!= chatPeer->id`) is blocked (`asUser()->isBlocked()`) or shadow-banned (`settings.isShadowBanned(...)`).
    - `applyBlockedSpoiler(item, text)`: removes any pre-existing `EntityType::Spoiler` entities (preventing nested-flag cancellation in `Ui::Text::BlockParser`) and inserts `EntityInText(EntityType::Spoiler, 0, int(text.text.size()))` at `entities.begin()`.
    - `filterBlocked(item)`: short-circuits to `false` when `spoilerFromBlocked()` is `true` so messages stay in the chat timeline with spoiler mosaics instead of being hidden.
  - Startup block-list sync reuses upstream `InitializeBlockedPeers(this)` in `Telegram/SourceFiles/main/main_session.cpp` (paginates `MTPcontacts_GetBlocked` and sets `peer->setIsBlocked(true)`).

- **Text, Captions, Emoji-Only, Chat List Previews & Notifications:**
  - `Telegram/SourceFiles/history/view/history_view_element.cpp` (`Element::validateText()`): wraps `_textItem->translatedTextWithLocalEntities()` with `FiltersController::applyBlockedSpoiler(...)`. Because `_text.hasSpoilers()` becomes `true`, `toIsolatedEmoji()` and `toOnlyCustomEmoji()` automatically suppress unspoilered large emoji stickers.
  - `Telegram/SourceFiles/history/view/media/history_view_media.cpp` (`Media::createCaption()`): wraps `item->translatedTextWithLocalEntities()` with `FiltersController::applyBlockedSpoiler(...)`.
  - `Telegram/SourceFiles/history/history_item.cpp`: wraps `notificationText()` and `toPreview()` with `FiltersController::applyBlockedSpoiler(...)`.

- **Photos, Videos, GIFs, Albums & Round Video Messages (Native Media Spoiler):**
  - `Telegram/SourceFiles/data/data_media_types.cpp`:
    - `MediaPhoto::hasSpoiler()` returns `_spoiler || FiltersController::shouldSpoiler(parent())`; `MediaPhoto::createView()` passes `hasSpoiler()` and calls `Ui::PreloadImageSpoiler()`.
    - `MediaFile::hasSpoiler()` returns `_spoiler || (FiltersController::shouldSpoiler(parent()) && (_document->isAnimation() || _document->isVideoFile() || _document->isVideoMessage()))`; `MediaFile::createView()` passes `hasSpoiler()` and calls `Ui::PreloadImageSpoiler()`.
    - Photo/video albums (`GroupedMedia`) delegate per-item view creation to `media->createView(...)` and inherit native spoilers automatically.
  - `Telegram/SourceFiles/history/view/media/history_view_gif.cpp`: removes the `!isRound &&` guard in `Gif::revealedProgress()` so round video messages also render circular native spoiler mosaics.

- **Universal Spoiler Overlay for All Other Media (Stickers, Voice, Files, WebPages, Polls, etc.):**
  - `Telegram/SourceFiles/history/view/history_view_element.h`: makes `hideSpoilers()` and `revealSpoilers()` `virtual`.
  - `Telegram/SourceFiles/history/view/history_view_message.h` & `.cpp`:
    - Adds `mutable std::unique_ptr<MediaSpoiler> _blockedMediaSpoiler`, active whenever `FiltersController::shouldSpoiler(data())` is `true` and `!(data()->media() && data()->media()->hasSpoiler())`.
    - Covers stickers, animated stickers, dice, voice messages, audio, documents/files, webpage link previews, polls, locations, contacts, todo lists, etc.
    - Paints a rounded `context.st->msgServiceBg()` backdrop clipped with official `Ui::FillSpoilerRect(..., Ui::DefaultImageSpoiler().frame(...))` particles; skips underlying `media->draw(...)` while `revealed == 0.`; intercepts left-click in `Message::textState()` to smoothly fade out via `revealAnimation` and restore normal media interaction.
    - Properly wired into `hasHeavyPart()`, `unloadHeavyPart()`, `hideSpoilers()`, `revealSpoilers()`, and `base::weak_ptr` callbacks.

- **Live View Refresh:**
  - `Telegram/SourceFiles/history/history_widget.cpp`: adds `_history->owner().requestItemTextRefresh(msg->data())` alongside `requestItemViewRefresh(msg->data())` on `PeerUpdate::Flag::IsBlocked` and `FiltersCacheController::updates()`.
  - `Telegram/SourceFiles/history/view/history_view_list_widget.cpp`: adds `view->itemTextUpdated()` and `_session->data().requestItemViewRefresh(view->data())` in the same handler.

---

## Known Windows Build Pitfalls & Verified Fixes

1. **MSYS2 dropped `mingw-w64-x86_64-diffutils`:**
   - In `Telegram/build/prepare/prepare.py` (`msys64` stage), use `diffutils` (from the `msys` repo) instead of `mingw-w64-x86_64-diffutils`.
2. **`libvpx` build fails with NASM 3.02:**
   - Pin NASM to `3.01-1` in MSYS2 (`pacman -U --noconfirm https://repo.msys2.org/mingw/mingw64/mingw-w64-x86_64-nasm-3.01-1-any.pkg.tar.zst`).
3. **Visual Studio 2026 (`18`) lacks `v143` MSBuild PlatformToolset props (`error MSB8020`):**
   - When `14.44` compiler + ATL/MFC `14.44` are installed without legacy `v143` MSBuild props, pass `/property:PlatformToolset=v145 /property:VCToolsVersion=14.44.35207` for MSBuild-based dependency stages (`lzma`, `breakpad`), patch `libvpx`'s `build/make/gen_msvs_vcxproj.sh` to emit `PlatformToolset=v145` + `VCToolsVersion=14.44.35207`, and build the main `Telegram` target with `-G "Ninja Multi-Config"` inside `vcvars64.bat -vcvars_ver=14.44`.
4. **MSVC PDB locking & non-UTF-8 system codepage (`C4819` under `/WX`):**
   - Apply AyuGram's `docs/building-win.md` PDB fix (`/FS` in `cmake/options_win.cmake`, `Embedded` debug info for `Release` in `cmake/variables.cmake`).
   - Set `CL=/utf-8` in the build environment so `cmark-gfm` and other third-party C targets compile cleanly on non-UTF-8 Windows locales.
5. **Portable Working Directory on Windows:**
   - `Telegram/SourceFiles/logs.cpp` selects `cExeDir()` before `%APPDATA%` on Windows, so placing the compiled `AyuGram.exe` (or renaming it to `Telegram.exe`) next to an existing `tdata/` folder runs in portable mode without altering system AppData.
