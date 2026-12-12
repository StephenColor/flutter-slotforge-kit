**English** | [简体中文](README_ZH.md)

# SlotForge Kit for Flutter

> ### 🎮 [Try the interactive live demo →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> A clickable HTML demo of the kits in this series — streamed markdown chat, a full voice turn and a kanban board — and all ten kits in one place. No install, no signup.

**A booking flow that cannot double-book, with slots that survive the clock change: a wall-clock slot engine, day and week agendas, and a hold → confirm flow — zero third-party dependencies.**

<p align="center">
  <img src="showcase/screens-overview.png" alt="Nine screens: the studio home, day agenda, week strip, booking sheet with a hold countdown, confirmation, dark mode, 320 dp at 3.0x text, the zone picker and a closed day" width="880">
</p>

This repository is the public showcase. The source code is a commercial package, sold on
[Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-slotforge-kit) and
[Codester](https://www.codester.com/items/78179/slotforge-flutter-booking-slots-and-agenda). No `.dart` files live here.

---

## The three bugs this kit designs out

**1. The 09:00 that does not exist.** Slots are usually generated in device time and stored as
instants. On the night the clocks go forward one of those "times" is skipped; on the night they go
back one happens twice. SlotForge builds the grid on the studio's **wall clock** and converts each
start through a zone with real transitions. A slot that lands in the skipped hour moves to the first
real minute and is flagged, so the UI can say so instead of quietly selling the impossible.

**2. The double booking.** Two guests open the same 19:00 slot, 40 ms apart. Check-then-write lets
both through. SlotForge takes the seats **atomically in a hold**, keeps them for a countdown and
re-checks them at confirmation. The second guest gets a typed rejection — `full`, not a crash and
not an overwritten row — while the first guest's countdown keeps running.

**3. The slot that ignores the turnaround.** A 60-minute treatment with a 15-minute clean-down
blocks the room until 10:15, so 10:00 was never really free. Every booking is expanded by its own
service buffer, and the candidate slot is expanded too, so a booking that starts at 10:05 also rules
out 09:00.

<p align="center">
  <img src="showcase/screen-2-day.png" width="270" alt="Day agenda with morning and afternoon groups, seats left and prices">
  <img src="showcase/screen-4-sheet.png" width="270" alt="Booking sheet with a live hold countdown">
  <img src="showcase/screen-6-dark.png" width="270" alt="The agenda in dark mode">
</p>

## What is in the kit

- `WallDate` and `WallTime` civil types for opening hours, holidays and "09:30 every Tuesday"
- `TimeZoneRules`: 2025–2027 transitions for 11 zones, gap and fold resolution, skipped and repeated
  detection, and any custom zone from an offset list
- `OpeningHours` with weekly ranges, lunch breaks, per-date exceptions and validation
- `SlotEngine`: wall-clock grid, per-service turnaround, lead time, advance window, seat capacity,
  "few seats left", DST-safe dedupe, week summaries, next-available search
- `BookingLedger`: atomic holds, confirmations with a second capacity check, cancellations, expiry
  sweep, duplicate-guest guard
- `BookingController`: five-phase flow, live hold countdown, stale-load protection, viewer-zone
  switching
- Widgets: `SlotTile`, `DayAgenda`, `WeekStrip`, `WeekBoard` for tablets, `AgendaHeader`,
  `BookingSheet`, `ZoneSelector`
- `SlotThemeData` theme extension: light and dark from one seed, with a native fallback
- *Kiln & Clay* demo studio: four services, a week of bookings, a 10-minute hold, a zone picker

## How the time zones work

A slot is generated on the studio's wall clock, so 09:00 stays 09:00 when the clocks change; only
the stored instant moves. Duration is wall-clock too: a 90-minute class across the spring change is
90 minutes on the wall and 30 minutes on the timeline, and both are stored. A wall reading that
happens twice resolves to the earlier instant. The viewer's zone only changes labels — it never moves
an appointment.

## Quality

- `flutter analyze` clean, **271 tests**
- 280–430 dp widths at 1.0×, 2.0× and 3.0× text, light and dark, RTL
- The shipped ZIP is re-tested from a clean directory before release
- Flutter 3.35+ (verified on 3.50.0), Dart 3.9+, zero third-party packages

## Where to get it

- [Gumroad — $2.90](https://stephencolor.gumroad.com/l/flutter-slotforge-kit) — instant download, 30-day refund
- [Codester](https://www.codester.com/items/78179/slotforge-flutter-booking-slots-and-agenda) — Regular or Extended licence

The download contains `lib/`, `test/`, screenshots and both READMEs. There is no `android/` or
`ios/` folder: run `flutter create` for your package name, then copy `lib/` and `pubspec.yaml` over
it; the README walks through it.

## Licence

Commercial licence: use the source in unlimited apps, modify it, ship it closed source. Do not
resell or publish the source itself. Full terms in [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).

---

## The Flutter Production Suite

Ten zero-dependency Flutter kits, 1,676 tests between them. This one is part of the series — the
[10-in-1 bundle](https://stephencolor.gumroad.com/l/flutter-production-suite) is all ten for **$14.90**, against $29.00 bought one at a time.

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite">
    <img src="showcase/series-cover-1280x720.png" alt="The ten kits of the Flutter Production Suite" width="880">
  </a>
</p>

| # | Kit | What it does |
|---|-----|--------------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | streaming AI chat plus the subscription paywall behind it |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | full-screen voice assistant: waveform, states and barge-in |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | streamed Markdown chat UI with code blocks and tool-call cards |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | six paywall and trial-funnel layouts on one purchase machine |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | offline-first sync queue and the sync-status UI for it |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | first-run onboarding, permission priming and a spotlight tour |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | multi-step forms: async validation, branching and draft resume |
| 08 | [PaletteKit](https://github.com/StephenColor/flutter-palette-kit) | command palette with fuzzy, ranked, faceted search |
| 09 | **SlotForge Kit** *(this kit)* | booking slots, agenda and time-zone-safe wall-clock time |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | kanban engine: fractional rank keys, WIP limits, batch undo |

The licence in each repository is the same one: use it in unlimited apps, modify it, ship it closed
source. Bundle buyers get the same ten packages, with a bundle README and a manifest listing every
kit's version and test count.
