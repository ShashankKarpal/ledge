<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"  srcset="design/github/readme-banner-dark-1400x400.png">
    <source media="(prefers-color-scheme: light)" srcset="design/github/readme-banner-light-1400x400.png">
    <img alt="Ledge" src="design/github/readme-banner-dark-1400x400.png" width="680">
  </picture>
</p>

<h1 align="center">Ledge</h1>

<p align="center"><b>An ADHD-first sidebar notepad for Mac, iPhone, iPad, and Apple Watch. Free, open source, local only.</b></p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%C2%B7%20iOS%20%C2%B7%20watchOS-99612F?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-v0.5.2-99612F?style=flat-square">
  <img alt="Local only" src="https://img.shields.io/badge/local-only-99612F?style=flat-square">
  <img alt="Stack" src="https://img.shields.io/badge/built%20with-Swift-1A1917?style=flat-square">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-1A1917?style=flat-square"></a>
</p>

<!-- TOUR: the 30-second GIF goes here. Record per docs/TOUR-STORYBOARD.md,
     run ./scripts/make-tour-gif.sh, then replace this comment with:
<p align="center">
  <img alt="Thirty seconds of Ledge: summon, type, Esc, Open Loops, capture from the phone, search" src="design/tour/ledge-tour.gif" width="900">
</p>
-->

## What it does

- Slides in from the edge of the screen on one hotkey, cursor already blinking on a fresh timestamped entry.
- Saves every thought as plain Markdown in a folder you own.
- Syncs across Mac, iPhone, and iPad through iCloud Drive, with no account. The Apple Watch captures and hands each thought to the iPhone.
- Captures from Siri, Shortcuts, and the Watch, so a thought lands even when the app is not open.
- Resurfaces unchecked items instead of letting them disappear.
- Asks for no filing decisions: no titles, no folders, no tags, no streaks.

## Screenshots

Every image is marked SAMPLE VIEW: real screenshots with the entries, times and device details replaced by made-up ones.

<table>
<tr>
<td width="33%" align="center">
<img alt="Ledge sidebar on macOS" src="design/screenshots/mac-inbox.png" width="220"><br>
<sub><b>The sidebar.</b> Option+Space, and the cursor is already sitting on a fresh timestamped entry. Every capture carries the device it came from.</sub>
</td>
<td width="33%" align="center">
<img alt="Open Loops on macOS" src="design/screenshots/mac-open-loops.png" width="220"><br>
<sub><b>Open Loops, Cmd+L.</b> Every unchecked box you ever wrote, grouped by age, so nothing quietly disappears.</sub>
</td>
<td width="33%" align="center">
<img alt="Search on macOS" src="design/screenshots/mac-search.png" width="220"><br>
<sub><b>Search, Cmd+K.</b> Fuzzy and recency weighted, across every day and every device. No folders to remember.</sub>
</td>
</tr>
</table>

<table>
<tr>
<td width="33%" align="center">
<img alt="Ledge on iPhone" src="design/screenshots/iphone-inbox.png" width="220"><br>
<sub><b>iPhone.</b> The same inbox, the same file. Entries from the Mac and the Watch are already sitting there.</sub>
</td>
<td width="33%" align="center">
<img alt="Ledge Home Screen widget" src="design/screenshots/iphone-widget-home.png" width="220"><br>
<sub><b>Home Screen widget.</b> One tap from the Home Screen straight into a capture field.</sub>
</td>
<td width="33%" align="center">
<img alt="Capturing with Back Tap" src="design/screenshots/iphone-back-tap.png" width="220"><br>
<sub><b>Back Tap.</b> Double tap the back of the phone, type, done. The app never has to open.</sub>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center">
<img alt="The Capture to Ledge complication on an Apple Watch face" src="design/screenshots/watch-complication.png" width="240"><br>
<sub><b>Apple Watch.</b> The Capture to Ledge complication: on the wrist, where most thoughts actually arrive.</sub>
</td>
<td width="50%" align="center">
<img alt="Capturing a thought on Apple Watch" src="design/screenshots/watch-capture.png" width="240"><br>
<sub><b>Watch capture.</b> Dictate it, and it relays through the phone into the same inbox.</sub>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center">
<img alt="The Ledge menu bar menu" src="design/screenshots/mac-menu.png" width="300"><br>
<sub><b>Menu bar.</b> Right-click the glyph: the panel, Quick Capture, the notes folder, Settings and Recovery.</sub>
</td>
</tr>
</table>

## Features

### Capture

- **Option+Space anywhere.** Non-activating panel, so the app you were in keeps focus.
- **Dictate with whatever you already use.** Ledge has no speech code of its own, on purpose. Option+Space, then your system dictation key (Option+D with Spokenly, for example) puts the final text straight into the entry. Nothing to grant, nothing to record.
- **Timestamped by default.** Day heading and time heading written automatically, newest first.
- **Esc tucks away.** Autosaves, and removes an untouched empty entry.
- **Siri capture.** "Capture my thought in Ledge", "Capture to Ledge", or "Add to Ledge". Invoking without text prompts "What's the thought".
- **One capture action.** Back Tap, a Lock Screen Shortcuts widget and the share sheet run the Capture to Ledge App Intent through a one-action wrapper shortcut (see `shortcuts/`). Ledge's own widgets and Control Center control open the app straight into a capture field. A zero-app fallback recipe still appends to `capture/drop.md` even with nothing installed or signed.
- **Watch dictation.** Captures from the wrist and relays through the phone. Failed relays re-queue automatically, and every payload carries a delivery id, so a capture never silently vanishes and never lands twice.
- **Siri on the wrist.** The same capture phrases work on the Watch; queued delivery means the iPhone can be out of reach, and delivery only counts on confirmed receipt.
- **Spool writer.** Out-of-app captures are queued and folded into the inbox automatically.
- **Device attribution.** Every entry records the device it came from (for now, Siri and Shortcuts captures on an iPad are labelled iPhone).
- **Paste as Markdown.** Rich text pasted into the Mac sidebar lands as clean Markdown: links, bold, italic, and lists survive, and pasted images are filed into `assets/` and referenced. Plain text stays plain.
- **Quick Capture.** Click the menu bar glyph for a small capture field into the same inbox. Return saves, Esc closes.
- **Shake to capture.** Start dragging text or a link anywhere, jiggle the cursor, and drop it on the pill that appears. No permissions needed.

### Find and follow up

- **Fuzzy search, recency weighted.** Cmd+K.
- **Open Loops.** Cmd+L lists every unchecked box, grouped by age.
- **The Morning Ledge.** On the first summon of each day, a calm digest of where you left off: yesterday's open loops, then everything still open. One click or Esc and you are writing. No badges, no counts on icons, no red.
- **Notes list.** Cmd+P.
- **Named notes.** Cmd+N when an entry deserves its own file.
- **Attic aging.** Older entries move aside without being deleted.
- **Checkbox toggling.** Click to complete, in place.

### Surfaces

- **Menu bar item** with a custom template glyph.
- **Settings window.** Hotkey, panel width, Attic timing, start at login. No more editing settings.json by hand.
- **Home Screen and Lock Screen widgets** carrying the Step mark, and a **Control Center control**.
- **Watch face complications** (circular, corner, rectangular, inline), one tap into capture.
- **Live heartbeat.** Watches the spool and pending queue so out-of-app captures appear without a refresh.

### File format

- **Plain Markdown.** Days newest first, entries newest first, timestamps automatic.
- **No lock-in.** Any Markdown editor reads and writes these files.
- **Machine state, not notes.** `.ledge/` holds settings, each device's heartbeat, the sync incident log and the list of captures already filed. None of it is your writing. Delete it and the apps recreate it, but settings and incident history start over.
- **Self-healing.** Inbox writes happen under file coordination, and every load detects and repairs corruption automatically.
- **Three safety nets under every capture, plus a window to see them.** A per-device write-ahead capture log and the Mac editor's recovery journal live outside iCloud; the Mac also keeps dated, verified, bounded backups of `inbox.md` there. Right-click the menu bar glyph and choose Recovery to see folder state, every device's heartbeat, what is waiting in the spool, anything unaccounted for, the last 30 days of sync incidents, and the backups. Its diagnostic report never contains your text.

## Stack

- Core: Swift package (`LedgeCore`), Foundation and CryptoKit only, 93 unit tests
- Mac: AppKit, Carbon hotkey, non-activating panel
- iOS and iPadOS: SwiftUI, generated with XcodeGen
- watchOS: SwiftUI capture relay
- Sync: iCloud Drive documents, no server

## Requirements

Apple platforms only, by design. Ledge is Swift and SwiftUI end to end, and it syncs through iCloud Drive rather than a server, so there is no Android or Windows build and no plan for one.

| Platform | Minimum |
|---|---|
| macOS | 13 |
| iOS and iPadOS | 16 |
| watchOS | 10 |
| Widgets and the Control Center control | iOS 18 |
| Watch face complications | watchOS 10 |

## Install

### Mac, no tools needed

Download `Ledge-v0.5.2-macOS.zip` from [Releases](https://github.com/ShashankKarpal/ledge/releases/latest), unzip, and move `Ledge.app` to `/Applications`. Signed with an Apple Developer ID and notarized by Apple, so it opens without Gatekeeper warnings. Requires macOS 13 or later.

Verify it yourself:

    ditto -x -k Ledge-v0.5.2-macOS.zip .
    xcrun stapler validate Ledge.app
    spctl -a -vvv Ledge.app

Expect `source=Notarized Developer ID`. The release notes carry the zip's
SHA-256; `shasum -a 256` on your download should print the same value.

Or with Homebrew, which checks that same SHA-256 for you:

    brew install --cask shashankkarpal/tap/ledge

The release is built by `./scripts/notarize.sh` from a clean checkout, so
anyone with a Developer ID can reproduce it. To uninstall, see
[docs/UNINSTALL.md](docs/UNINSTALL.md); your notes are never touched.

### Mac, build from source

Requires the Xcode Command Line Tools (`xcode-select --install`).

```bash
git clone https://github.com/ShashankKarpal/ledge.git
cd ledge
./scripts/build-mac.sh
open build/Ledge.app
```

First launch creates the notes folder at `~/Library/Mobile Documents/com~apple~CloudDocs/Ledge`, or `~/Documents/Ledge` if iCloud Drive is unavailable.

For iPhone, iPad, and Watch: `brew install xcodegen`, then `cd apps/ios && xcodegen generate`, open the project in Xcode, select your team, and run. Or copy `.env.example` to `.env`, set `LEDGE_DEVELOPMENT_TEAM` to your Apple Team ID, and use `./scripts/deploy.sh` to build and install on the Mac, one iOS device (the first it finds, normally your iPhone) and an Apple Watch in one run. Install on a second iOS device, such as an iPad, from Xcode.

## Usage

| Key | Action |
|---|---|
| Option+Space | Summon or dismiss the sidebar |
| Esc | Tuck away |
| Cmd+K | Search |
| Cmd+L | Open Loops |
| Cmd+P | Notes list |
| Cmd+N | New named note |

```bash
./scripts/deploy.sh          # all: Mac, iPhone, and Watch, then a sync check
./scripts/deploy.sh mac      # Mac only
./scripts/deploy.sh phone    # iPhone only
./scripts/deploy.sh watch    # Watch only
./scripts/deploy.sh ios      # iPhone and Watch
./scripts/deploy.sh verify   # prove sync between devices without installing anything
```

Do not reinstall the Watch app from the iPhone Watch app toggle. That path is for App Store builds; on a development build it fails, and switching it off uninstalls the app. Use `./scripts/deploy.sh watch`.

## Project structure

```
core/           LedgeCore: file format, inbox, spool, search, Attic, Open Loops
apps/mac/       Mac sidebar app
apps/ios/       iPhone and iPad app, the watchOS relay, and the widgets
shortcuts/      capture trigger setup (intent-first) and the zero-app fallback recipe
design/         brand assets, tokens, screenshots, BRAND.md
docs/           architecture spec, file-format contract, sync reliability brief, incident ledger, roadmap red-team review, a 2026-08-17 status note, uninstall guide, tour storyboard
scripts/        build, deploy, notarize, the CI version and platform checks, the deploy probe writer, the README tour converter, and the seven-day gate with its test
```

## Roadmap

| Version | Goal | Status |
|---|---|---|
| v0.2 | Sync hardening, device attribution, live heartbeats | Shipped |
| v0.3 | Capture everywhere: Siri, Shortcuts, Watch, and Send to Reminders on iPhone | Shipped (tagged; first download in v0.3.2) |
| v0.3.1 | Widgets and the Step identity across every surface | Shipped (tagged; first download in v0.3.2) |
| v0.3.2 | Notarized download matching the source, Edit menu so paste and copy work on the Mac | Shipped |
| v0.4 | Paste as Markdown, the Morning Ledge daily digest, a Settings window | Shipped |
| v0.4.x | Capture trust: the watch relay never loses or duplicates a capture, the inbox self-heals, single-source version stamping in CI, the seven-day gate | Shipped, released in v0.5.2 |
| v0.5.x | Capture durability: write-ahead capture log, editor recovery journal, incident log, deploy verification, Recovery window, local backups outside iCloud, merge-as-edit, save on SIGTERM | Shipped, released in v0.5.2 |
| After the gate | Reminders handoff on the Mac; a Recovery window on iPhone | Gated |
| Next Mac release | Say so in the menu and in Recovery when the summon hotkey fails to register (a bug fix, not gated) | Parked |
| Conditional | CloudKit private database as the store, with a one-way Markdown export, only once docs/INCIDENT-LEDGER.md holds two to four weeks of evidence under real use | Waiting on evidence |
| Cut | Local AI adapter, end-of-day sweep, the rich editor layer (inline images, KaTeX, mermaid, PDF export, focus mode, floating windows), TestFlight beta, the iOS Share Sheet extension (the Capture to Ledge Shortcut covers the share sheet): cut in the 2026-08-17 roadmap review (`docs/ROADMAP-REDTEAM-2026-08-17.md`), which names the condition for bringing local AI back; TestFlight is killed outright (CLAUDE.md) | Cut |
| Later | App Store release | Deferred |

New feature work is gated: a version marked **Gated** starts only after the
maintainer has captured into Ledge for seven consecutive days, verified by
`scripts/seven-day-gate.sh`. The script is pull-only and run by hand: no CI,
no badges, no nags. Bug fixes, capture reliability, and docs are always
exempt. This is a dogfooding discipline for the builder, not a streak
mechanic for you; the app itself still has no streaks and never will.

## Privacy

- Plain Markdown files in a folder you own. Nothing else.
- No accounts, no analytics, no telemetry.
- No network calls beyond iCloud's own file sync, performed by the OS.
- Enable Advanced Data Protection for stronger cloud encryption. For zero cloud presence: on iPhone and iPad, pick a folder outside iCloud Drive; the Mac uses `~/Documents/Ledge` only when iCloud Drive is turned off.

## License

MIT for the source code; see [LICENSE](LICENSE). The name, logos, icons and other brand assets are not covered; see [TRADEMARKS.md](TRADEMARKS.md).

## Author

Built by Shashank Karpal.

> Designed and built by Claude (Anthropic), from the research and architecture spec through every line of code. The product direction and the daily use are Shashank Karpal's; the architecture and the code are Claude's. If you fork this, keep the attribution line in the About screen honest about what wrote it.
