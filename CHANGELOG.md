# Changelog

All notable changes to MAPLEAD. Format follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Added
- **Windows 10/11 x64 build for 1.4.2** - `MAPLEAD-1.4.2-windows-x64.exe`
  is attached to the v1.4.2 release: the same desktop app and terminal wizard
  as the source tree, with **QtWebEngine** bundled, so **Bulk send** and
  **Turbo mode** run WhatsApp Web inside the app on Windows just like on Linux.
- The Windows build script now checks QtWebEngine in the frozen `.exe`
  (import plus a real page render), so a build without the WhatsApp engine can
  no longer ship.

## [1.4.2] — 2026-11-16

### Added
- **Resume reminder** for **Turbo mode** and **Bulk send**. When a run stops,
  the next setup window shows where it stopped: the city and business type being
  searched (and how many searches are left) or the last lead handled and who
  comes next. **Continue** / **Show unreached** picks the run up from there;
  **Dismiss** forgets the reminder. The checkpoint is saved as the run goes, so
  it also survives closing the app.

## [1.4.1] — 2026-11-12

### Fixed
- **Bulk send** and **Turbo mode** no longer wait for you to click the popup
  WhatsApp shows for a number that has no account. More wordings of that popup
  are recognised, any other popup that keeps the chat from opening is treated
  the same way after a few seconds, and the popup is closed automatically. The
  lead is marked *Not on WhatsApp* and the run goes on to the next one.

## [1.4.0] — 2026-11-12

Linux (AppImage) only — the Windows build and the terminal wizard are unchanged
in this release.

### Added
- **Turbo mode** — a new **Turbo mode** button under *Run search* (`Ctrl+T`)
  walks a list of cities and, in each one, a list of business types: it runs the
  search, keeps the leads that pass the filter you chose (*No website* by
  default), sends them your saved WhatsApp message through the bulk sender, then
  moves to the next business type and, after the last one, to the next city —
  until the lists end or you press **Stop**.
  - Tick the cities and business types (or add your own), pick the filter, the
    leads per search and the same safety pauses as **Bulk send**.
  - Leads already messaged are never messaged twice, and finished searches are
    remembered (`~/.local/share/maplead/turbo-progress.json`), so starting turbo
    mode again continues where it stopped.
  - Not available with the Demo provider: its phone numbers are made up.

## [1.3.1] — 2026-11-09

### Fixed
- The *No website* filter now includes leads whose website is only a social
  profile or link-in-bio page (Instagram, Facebook, Linktree and similar), and
  *Has website* leaves them out. Those cards drop the *Website* chip and label
  their link button *Social*. *Only leads with a website*, `--require-website`
  and the *with website* count follow the same rule.
- **Bulk send** no longer crashes the AppImage on newer distros (e.g. Debian 13).
  The image shipped the build machine's older `libstdc++`, which stopped the
  system GPU driver from loading, so WhatsApp Web had no OpenGL. The C++ runtime
  and the GL/EGL/DRM/GBM libraries now come from the host system.

## [1.3.0] — 2026-11-07

Linux (AppImage) only for now — the Windows build and the terminal wizard are
unchanged in this release.

### Added
- **Bulk WhatsApp sender** — a new **Bulk send** button in the leads panel sends
  your saved WhatsApp message to every lead of the current filter (for example
  *No website*) one by one, with no clicks per lead.
  1. A checklist shows the leads that have a WhatsApp number. Untick anyone you
     want to leave out and click a row to preview its message.
  2. **Start sending** opens WhatsApp Web inside MAPLEAD. Scan the QR code once;
     the session is saved for next time.
  3. Each chat is opened with the message filled in and sent. Numbers that are
     not on WhatsApp are detected and skipped. **Pause**, **Skip lead** and
     **Stop** work at any time, and an activity log shows every step.
- **Safety pauses** against WhatsApp blocks, all editable before each run:
  random 45–120 s pause between messages, a 10 min rest every 10 messages, a
  *"WhatsApp may block the number after this many messages — continue? (Yes/No)"*
  prompt every 25 messages, and a 50-a-day limit that asks before going over.
- **Contact history** — every number messaged is saved with its date and result
  (sent / not on WhatsApp / failed / skipped) in
  `~/.local/share/maplead/whatsapp-history.json`. Leads already contacted come
  unticked, show a **Contacted** chip on their card, and the new
  **Not contacted** filter hides them.
- `tools/bulk_test.py` — try the sender on your own numbers without a search
  (`--forget` removes them from the history afterwards).

### Fixed
- A WhatsApp number taken from the provider's `whatsapp` field (used when the
  main phone is a landline) no longer gets the country code with a stray `+`,
  which produced numbers like `++351…`.

### Changed
- The AppImage now bundles QtWebEngine (the browser engine that runs WhatsApp
  Web inside the app), so the file is bigger. `build-appimage.sh` installs the
  full `PySide6` package instead of `PySide6-Essentials`.

## [1.2.0] — 2026-10-22

### Added
- **Leads panel** — a card view of the results, opened from the results header,
  the right-click menu or `Ctrl+P`. It renders every selected field (not just
  the table columns), opens websites, Google Maps, e-mail and social profiles
  with one click, and shows `—` for fields the provider did not return.
- **WhatsApp outreach** — a button next to every phone number opens `wa.me` with
  a first message pre-filled from a template you write once. Placeholders such
  as `{nome}`, `{cidade}`, `{site}` and `{saudacao}` are filled from the search
  result itself, so the greeting uses the scraped business name even when the
  WhatsApp profile has none. The template is stored in the app settings and has
  a live preview with the real lead.
- Panel filters (*Has WhatsApp*, *Has phone*, *Has website*, *No website*,
  *Has e-mail*), a debounced search across all selected fields, sorting by
  rating / reviews / name, pagination, per-card TSV copy, and *Send WhatsApp
  message* / *Open in leads panel* in the grid's right-click menu.
- The panel refreshes after each run and keeps its position, filters and saved
  WhatsApp message while the next search is running.

### Changed
- **Exports are now explicit.** Finishing a search no longer writes a file
  automatically; the results stay in the window until the user presses
  **Export** (or `Ctrl+S`). The export section still selects the format
  and suggested path, but no file is created without that action.
- The suggested export name now follows the **latest search** (business + city)
  instead of sticking to the first one; accents are transliterated so
  `São Paulo` becomes `sao-paulo`.
- Both release builds — Linux AppImage and Windows portable `.exe` — bundle the
  new leads panel and contact helpers; the Windows and Linux CI jobs run the
  same headless self-test before publishing.

### Fixed
- Toggling to the light theme and back to dark works again; the second toggle
  no longer talks to the discarded window.
- The **Export** button now writes the file reliably (Qt's `clicked(bool)`
  argument is no longer mistaken for a path).

## [1.1.3] — 2026-10-21

### Added
- **Skip-landline filter** — the *Skip landline phones* checkbox in the GUI and
  `--skip-landlines` in the wizard keep mobile numbers and drop the ones that look
  like landlines. Numbers are classified per country by their prefixes
  (BR, PT, ES, GB, DE, FR, IT, NL, IE, AU, CO, PE, CL); where mobile and landline share
  the same format (US, Canada…) nothing is dropped instead of guessing.
- The offline demo provider now generates plausible mobile **and** landline numbers for
  those countries, so the new filter can be tried without an API key.

## [1.1.2] — 2026-10-20

### Changed
- **Windows now ships one `.exe`, not a ZIP** — `MAPLEAD-<version>-windows-x64.exe`.
  It is the desktop app and the terminal wizard in a single portable file:
  double-click for the window, `MAPLEAD.exe --cli --demo` (or any wizard flag) for
  the terminal. Nothing to unpack, nothing to install, no `_internal/` folder.
- One binary, two interfaces on both platforms: the Windows `.exe` now routes to the
  wizard exactly like the AppImage already did with `--cli`.
- The `.exe` uses the console subsystem on purpose — cmd only waits for, and only
  hands stdin to, console programs (a windowed build would fight cmd for the
  keyboard). The desktop path hides that console window again, unless a shell owns it.

### Removed
- `maplead-cli.exe`, `maplead.cmd`, `install.ps1` and `uninstall.ps1`: a single
  portable file has no folder to install or put on PATH.

## [1.1.1] — 2026-10-20

### Added
- The AppImage runs the terminal wizard with `--cli` (`MAPLEAD-*.AppImage --cli --demo`).
  The release assets now carry a working CLI on both platforms — `maplead-cli.exe` in
  the Windows ZIP, the same AppImage on Linux — without installing Python.

## [1.1.0] — 2026-10-20

### Added
- **Windows 10/11 x64 build** — `build-windows.ps1` produces
  `%USERPROFILE%\Apps\MAPLEAD-<version>-win64.zip`: one portable folder with
  `MAPLEAD.exe` (windowed Qt app), `maplead-cli.exe` (terminal wizard, no Qt) and
  a `maplead.cmd` shim, sharing a single `_internal/` runtime, plus a version
  resource and a multi-resolution `maplead.ico`.
- **Windows installer** — `install.ps1` / `uninstall.ps1`: Start Menu shortcut,
  user PATH (`maplead`), *Apps & features* entry, no admin rights.
- `maplead/host.py` — platform glue: Windows console UTF-8 + virtual-terminal
  mode with an ASCII fallback, `sys.stdout is None` guards for windowed builds,
  `os.startfile`, and the taskbar AppUserModelID.
- `--doctor` — prints version, console mode, encoding, whether colour/Unicode are
  live, and every resolved folder; the first thing to attach to a bug report.
- CI builds and smoke-tests the Windows bundle; releases attach the Windows ZIP
  next to the AppImage.

### Changed
- On Windows the config, state and export folders follow the platform
  (`%APPDATA%\maplead`, `%LOCALAPPDATA%\maplead`, and the OneDrive-aware
  Documents folder) instead of XDG paths.
- Colour no longer requires `TERM` to be set, so Windows terminals get ANSI
  colours and Unicode box drawing out of the box.
- The export summary box now degrades to ASCII together with the rest of the art
  when output is plain, instead of mixing `#` pixels with `╔═╗` frames.

## [1.0.0] — 2026-10-17

### Added
- **Qt6 desktop app** (`maplead/gui/`) — the nine wizard answers as one form,
  live stat tiles, a sortable/filterable results grid, a colour-coded activity log,
  a searchable 35-field picker that locks fields the chosen provider cannot return,
  and dark/light themes.
- **API key manager window** — paste a key, verify it with a real API call, save it to
  `~/.config/maplead/.env` (mode 600), or remove it. Per-provider status everywhere.
- **AppImage build** — `./build-appimage.sh [--install]` produces a single
  `~/Apps/MAPLEAD-<version>-x86_64.AppImage`, bundles the small X11 libraries desktops
  often lack, and smoke-tests the result.
- **No-FUSE launcher** — `~/Apps/maplead` unpacks the image once into
  `~/.maplead-runtime/` and runs it from there when `libfuse.so.2` is missing.
- `--gui` on the CLI launcher; `maplead-gui.py`; `--selftest` for a headless check.
- `maplead/paths.py` — XDG-aware config/data locations shared by both front-ends.
- User guide, development notes, contributing guide and CI.

### Changed
- API keys are read from a new XDG location when no `.env` sits next to the tool;
  an existing local `.env` keeps working exactly as before.
- Real environment variables still take precedence over the config file.
- The left-hand form now scrolls and pins the **Run/Stop** button, so the primary
  action is never scrolled out of reach on a small screen.
- Restored window geometry is clamped to the screen it is opened on.

### Fixed
- GUI labels no longer paint a background slab over their card.
- Columns are sized to their content, headers are short, and empty/unmatched states
  have their own message.
- Long lists in the terminal wizard keep their multi-column layout.

### Notes
- Linux x86_64 is the only packaged platform for now; the terminal wizard still runs
  anywhere Python 3.9+ does.

[Unreleased]: https://github.com/DariusDev16/maplead/compare/v1.2.0...main
[1.2.0]: https://github.com/DariusDev16/maplead/releases/tag/v1.2.0
[1.1.3]: https://github.com/DariusDev16/maplead/releases/tag/v1.1.3
[1.1.2]: https://github.com/DariusDev16/maplead/releases/tag/v1.1.2
[1.1.1]: https://github.com/DariusDev16/maplead/releases/tag/v1.1.1
[1.1.0]: https://github.com/DariusDev16/maplead/releases/tag/v1.1.0
[1.0.0]: https://github.com/DariusDev16/maplead/releases/tag/v1.0.0
