# MAPLEAD — User guide

Everything the app can do, in the order you will meet it.
New here? Read this once, then the [README](../README.md) is just a reminder.

- [1 · Get the app](#1--get-the-app)
- [2 · The first launch](#2--the-first-launch)
- [3 · API keys](#3--api-keys)
- [4 · The search form, field by field](#4--the-search-form-field-by-field)
- [5 · Running a search](#5--running-a-search)
- [6 · Reading the results](#6--reading-the-results)
- [7 · The export file](#7--the-export-file)
- [8 · Terminal wizard](#8--terminal-wizard)
- [9 · Where files live](#9--where-files-live)
- [10 · Troubleshooting](#10--troubleshooting)

---

## 1 · Get the app

### Linux x86_64

Download `MAPLEAD-1.4.2-x86_64.AppImage`, then:

```bash
chmod +x MAPLEAD-1.4.2-x86_64.AppImage     # first time only
./MAPLEAD-1.4.2-x86_64.AppImage
```

After `./build-appimage.sh --install` you can also just type `maplead`, and the app
appears in your application menu as **MAPLEAD**.

The AppImage bundles Qt and the ~18 small X11 libraries desktops often lack. The
only things it expects from the system are a display and the usual C library.

The same file runs the terminal wizard too — no Python needed:

```bash
./MAPLEAD-1.4.2-x86_64.AppImage --cli --demo
```

**No FUSE?** Older AppImages mount themselves through `libfuse.so.2`. If your system
only ships FUSE 3 (or none at all), the `maplead` launcher notices and unpacks the
image once into `~/.maplead-runtime/`, then runs it from there. Nothing else changes,
and the cache refreshes itself when the AppImage is rebuilt.

### Windows 10/11 x64

Download `MAPLEAD-1.4.2-windows-x64.exe` and double-click it. That is the whole
app: one portable file, nothing to unpack, nothing to install, no admin rights.

The same file is the terminal wizard — run it from PowerShell or cmd:

```powershell
.\MAPLEAD-1.4.2-windows-x64.exe --cli             # guided wizard
.\MAPLEAD-1.4.2-windows-x64.exe --cli --demo      # no key, no network
.\MAPLEAD-1.4.2-windows-x64.exe --doctor          # host diagnostics
```

Any flag the window does not know (`--demo`, `--doctor`, `-k`, …) goes straight to
the wizard, so `--cli` is optional there. Keep the `.exe` wherever you like — a
folder, a USB stick, the Desktop.

Everything the Linux app does works here too: the leads panel, **Bulk send**
and **Turbo mode** open WhatsApp Web inside the window (QtWebEngine is bundled
in the `.exe`), so there is no reduced Windows build.

> **SmartScreen:** the build is not code-signed, so the first launch may say
> "Windows protected your PC". Choose **More info → Run anyway**.

## 2 · The first launch

![first run](screenshots/first-run.png)

The app opens in **Demo** mode when no API key is configured: synthetic leads, no
network, no cost. Use it to learn the interface, and switch providers later without
losing anything — the form, the window size and the theme are remembered between runs.

## 3 · API keys

![api keys](screenshots/api-keys.png)

**API keys…** in the top-right corner opens the key manager. One row per provider:

| what | why |
|---|---|
| **Get a key** | opens that provider's dashboard in your browser |
| the masked field | paste the key (or the login *and* password, for DataForSEO) |
| **Save & verify** | saves, then makes a **real API call** to prove the key works |
| **Save only** | saves without spending a credit |
| **Remove** | clears the key from the config file |
| **Check all saved keys** | re-tests everything that is configured |

Keys are written to `~/.config/maplead/.env` (`%APPDATA%\maplead\.env` on Windows)
with mode `600`, and are only ever sent to the provider you pasted them for. Real
environment variables always win over that file, so exporting
`SERPAPI_API_KEY=…` in your shell works too.

## 4 · The search form, field by field

| step | control | notes |
|---|---|---|
| 1 | **Data provider** | auto-selects a configured one; shows the key state, the per-query cap and the provider homepage |
| 2-4 | **Where** | country (65, type to filter) → region (with completion) → city (1044 catalogued, type anything) |
| 5 | **What business** | 68 verticals with the phrases they are actually searched as, or free text |
| 6 | **Fields** | 35 fields, grouped and searchable, with `rec` / `basic` / `sales` / `all` presets |
| 7 | **How many + filters** | target volume, min rating, min reviews, phone/website required, skip landlines, skip closed, enrichment |
| 8 | **Export** | csv · xlsx · json · txt · tsv · html, plus the destination path |

Three things worth knowing:

- **Pick the region and the city list narrows to it.** Leave the region empty to
  search the whole country.
- **Fields your provider cannot return are locked**, with the reason shown
  (`· Outscraper`, `· Google Places`…). E-mail and social profiles need Outscraper.
- **Skip landline phones** keeps mobile numbers only: Brazilian 9-digit mobiles,
  Portuguese/Spanish/French/Italian/Dutch/Irish numbers, German 015/016/017, UK and
  Australian mobiles, and Colombian/Peruvian/Chilean mobiles are recognised by their
  prefixes. Where mobile and landline share the same format (US, Canada…) nothing is
  dropped, because the number alone cannot tell them apart.

## 5 · Running a search

Press **Run search** or `Ctrl+R`. While it runs:

- the progress bar and the activity log show every query, how many raw results came
  back and how many survived the filters;
- the form is locked so a run cannot be corrupted by a stray click;
- **Stop** (`Ctrl+R` again, or the button) finishes the current query and keeps what
  it already collected. Nothing is written to disk until you press **Export**.

Because a text query returns at most 60 places from Google (and a few hundred from
the other providers), MAPLEAD widens the net with query variants — synonyms from the
vertical catalogue, `near <location>`, per-district phrasing — until your target is
reached or the variants run out.

## 6 · Reading the results

- **Stat tiles** — leads found vs. target, share with a phone, share with a website,
  average rating, total reviews, elapsed time.
- **Grid** — click any column header to sort; the **filter rows…** box searches every
  visible column at once.
- **Double-click** a row to open that business in Google Maps.
- **Right-click** a row: copy cell, copy row, copy row as TSV (paste straight into
  Sheets/Excel), copy selection as spreadsheet text, open in Maps, open website,
  search the phone number online, open it in WhatsApp or in the leads panel.
- **Copy selection** copies the highlighted rows (all columns) to the clipboard.

### The leads panel

**Leads panel** (top right of the results card, or `Ctrl+P`) shows the same run as
cards instead of a grid — the fields you selected, all of them, laid out for
reading rather than for a spreadsheet:

- **Every link opens with one click**: website, Google Maps, e-mail, Facebook,
  Instagram, LinkedIn and the address. Empty fields stay visible as `—` so you
  can tell "not returned" from "not selected".
- **WhatsApp next to every phone number** opens `wa.me` with the number already
  filled in. The first message is pre-filled from a template you write once:
  **WhatsApp message** in the panel header. Placeholders are taken from the
  search result, never from the number's WhatsApp profile:

  | placeholder | value |
  |---|---|
  | `{nome}` | business name returned by the search |
  | `{categoria}` | business category |
  | `{cidade}` / `{estado}` / `{endereco}` | location fields |
  | `{telefone}` / `{site}` / `{email}` | contact fields |
  | `{nota}` / `{avaliacoes}` | rating and review count |
  | `{saudacao}` | Bom dia / Boa tarde / Boa noite |

  Example: `Olá {nome}! Tudo bem?` becomes `Olá Padaria São João! Tudo bem?`.
  Unknown placeholders are highlighted in the preview instead of silently
  disappearing. The template is remembered between launches.
- **Chips filter the list**: *Has WhatsApp*, *Has phone*, *Has website*,
  *No website*, *Has e-mail*, *Not contacted*. The search box matches every visible field, and
  the sort menu orders by rating, reviews or name. A lead whose website is only a
  social profile or link-in-bio page (Instagram, Facebook, Linktree...) counts as
  *No website*. The *Only leads with a website* search option and the *with website*
  tile use the same rule.
- **Copy** on a card puts the whole row (TSV) on the clipboard.
- **Right-click a grid row** also has *Send WhatsApp message* and *Open in leads
  panel*. The panel stays open while you work and refreshes after the next run.

### Bulk WhatsApp

**Bulk send** in the panel header sends the saved message to every lead of the
current filter and search (for example *No website*) that has a WhatsApp number.

![Bulk send in the leads panel](screenshots/bulk-panel.png)

1. A checklist opens: untick anyone you want to leave out (leads already
   messaged come unticked), click a row to preview its message, and check the
   **Safety** settings.
2. **Start sending** opens WhatsApp Web inside MAPLEAD. The first time, scan the
   QR code (phone → WhatsApp → *Linked devices*); the session is kept for later.
3. Each lead is opened with the message filled in and sent; numbers without
   WhatsApp are marked and skipped. **Pause**, **Skip lead** and **Stop** work at
   any time. Keep the window open (minimising is fine).

![pick the leads, preview the message, safety settings](screenshots/bulk-picker.png)

<p align="center">
  <img src="screenshots/bulk-sender.png" width="300" alt="progress and activity log">
  <img src="screenshots/bulk-confirm.png" width="400" alt="continue? question after 25 messages">
</p>

| Safety setting | default | what it does |
|---|---|---|
| Pause from / up to | 45 – 120 s | random wait between two messages |
| Rest every / for | 10 msgs / 10 min | longer break after each burst |
| Ask after | 25 msgs | stops and asks *"WhatsApp may block the number — continue?"* |
| Daily limit | 50 msgs | asks before going over today's total |

Every number is saved with date and status in `whatsapp-history.json` in the
data folder (`~/.local/share/maplead/` on Linux, `%LOCALAPPDATA%\maplead\` on
Windows); contacted leads show a *Contacted* chip and are skipped by default.

> Automated messaging goes against WhatsApp's terms of service. The pauses lower
> the risk of the number being restricted; they do not remove it. Use a number
> dedicated to prospecting.

### Turbo mode

**Turbo mode** (under *Run search*, or `Ctrl+T`) runs the search and the bulk
send by itself for a list of cities and a list of business types. It uses the
provider, country, region and fields of the search form, and the WhatsApp
message saved in the leads panel. It needs a provider with an API key: the Demo
provider returns made-up phone numbers, so turbo mode refuses it.

1. Tick the **cities** and the **business types** to go through, in the order
   listed. *Add* puts your own entry at the top of a list.
2. Choose **who gets the message**: the *Lead filter* (*No website*, *Has
   website*, *Has e-mail* or *Every lead with WhatsApp*) and the *Leads per
   search*. The **Safety** settings are the ones Bulk WhatsApp uses.
3. **Start turbo** opens WhatsApp Web inside MAPLEAD, then repeats: search one
   business type in one city, keep the leads that pass the filter, send them the
   message with the safety pauses, go to the next business type — and, after the
   last one, to the next city. Each search also shows up in the results grid.
4. It ends after the last business type of the last city, or when you press
   **Stop**. **Pause** and **Skip lead** work as in Bulk WhatsApp.

The footer of the setup window shows how many searches the lists add up to.
Every search uses provider credits, so start with a few cities and business
types.

Leads already messaged are never messaged again. Finished searches are
remembered in `turbo-progress.json` in the data folder, so starting turbo mode
again continues where it stopped; *Forget* in the setup window clears that
memory. With the default safety settings the run stops and asks every 25
messages and at 50 messages a day — set *Ask after* and *Daily limit* to 0 to
let it run unattended, at a higher risk of WhatsApp restricting the number.
After three failed searches in a row (for example a rejected API key) the run
stops by itself.

## 7 · The export file

A search **never writes a file by itself**. Results stay in the grid and in the
leads panel until you press **Export** at the top of the results card (or
`Ctrl+S`). The
`8 · export options` section only chooses the format, name and folder used when
you do. This also means you can inspect, filter, message or copy leads first, run
another search, and only save the ones you actually want.

| format | what you get |
|---|---|
| **xlsx** | real Excel workbook: frozen header, auto-filter, sized columns, numbers as numbers, plus a `Meta` sheet with every search parameter |
| **csv** / **tsv** | UTF-8 with BOM, so Excel and Sheets keep accents and tabs |
| **json** | `{meta, columns, count, leads[]}` with types preserved |
| **txt** | one readable block per lead |
| **html** | dark report with links and star ratings — open it in any browser |

Exactly the fields you selected become columns (unless you picked "everything").

## 8 · Terminal wizard

The original interface, still fully supported and dependency-free:

```bash
./maplead.py --api     # set + verify a key
./maplead.py           # guided
./maplead.py --demo    # no key needed
./maplead.py --gui     # open the desktop app
./maplead.py --doctor  # environment diagnostics for bug reports
```

Without Python, the packaged builds carry the same wizard:

```bash
./MAPLEAD-1.4.2-x86_64.AppImage --cli --demo          # Linux: the AppImage is both
.\MAPLEAD-1.4.2-windows-x64.exe --cli --demo          # Windows: same trick, one .exe
```

Guided mode shows long lists side by side, sized to your terminal, so the 65
countries and 68 verticals fit on one screen; every list is filterable by typing,
and the field picker understands `1,3-5` ranges and `all` / `none` / `rec`.

Environment switches: `MAPLEAD_NO_COLOR=1`, `MAPLEAD_ASCII=1` (plain output),
`MAPLEAD_FORCE_COLOR=1` (keep colours when piping), `MAPLEAD_DEBUG=1` (full
tracebacks). Output is deliberately plain when stdout is not a real console -
piping into a file or another program drops the colour and the box drawing, and
`--doctor` reports which mode you are in.

## 9 · Where files live

| what | Linux | Windows |
|---|---|---|
| keys | `~/.config/maplead/.env` (mode 600) | `%APPDATA%\maplead\.env` |
| exports | `~/Documents/maplead/` | `%USERPROFILE%\Documents\maplead\` (follows OneDrive redirection) |
| window state / theme / last form | `~/.local/share/maplead/` | `%LOCALAPPDATA%\maplead\` |
| unpacked AppImage (no-FUSE systems) | `~/.maplead-runtime/` | – |
| installed app | `~/Apps/MAPLEAD-*.AppImage` | – (portable `.exe`, no install) |

Nothing is written inside the project folder or the AppImage.

## 10 · Troubleshooting

| symptom | cause / fix |
|---|---|
| `dlopen(): error loading libfuse.so.2` | your system has no FUSE 2 — run the `maplead` launcher (not the `.AppImage` directly), or `APPIMAGE_EXTRACT_AND_RUN=1 ./MAPLEAD-….AppImage` |
| blank window / wrong colours | force a theme: `maplead --theme dark` or `--theme light` |
| "no API keys — demo mode available" | expected until you add one in **API keys…** |
| `API key not valid` | the key is wrong for that API — paste the right one (Google's key must have **Places API (New)** enabled and billing on the project) |
| `403` | key rejected: check plan/quota on the provider dashboard |
| `429` | rate limited: wait a minute and run again |
| "got 60 of the 150 you asked for" | Google caps a text query at 60 results; ask for a bigger limit (more query variants run) or a wider city/region |
| nothing matched | relax the filters first: drop `--min-rating`, un-tick "only with phone", then try another city spelling |
| window opens bigger than the screen | it self-corrects now; if it persists, delete `~/.local/share/maplead/` (`%LOCALAPPDATA%\maplead\` on Windows) and restart |
| nothing happens on double-click | your file manager may not allow executing it — run it from a terminal once, or use the menu entry |
| **Windows:** "Windows protected your PC" | the build is unsigned — **More info → Run anyway**, or build it yourself |
| **Windows:** `maplead` is not recognized | there is no installer and no PATH entry — run `MAPLEAD-*-windows-x64.exe` from the folder you saved it in, or add that folder to your PATH yourself |
| **Windows:** colours look like `←[36m` | you are on an old console that cannot do ANSI — use Windows Terminal, or set `MAPLEAD_NO_COLOR=1` |
| **Windows:** output is plain / ASCII only | expected when stdout is redirected (a pipe, `> file`, or a non-console shell) — run it in the window directly; `MAPLEAD.exe --cli --doctor` shows `console=tty` and `colour=on` when it is live |
| **Windows:** app is quarantined by antivirus | PyInstaller bootloaders are a common false positive — whitelist the folder or run from source (`python maplead.py --demo`) |

Still stuck? Open an issue with the output of `maplead --doctor` and
`maplead --check-keys`.