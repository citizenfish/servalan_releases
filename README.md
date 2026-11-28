# Servalan

Servalan is a desktop app for planning bikepacking and walking routes. You draw a multi-day route on a map, and the line follows real roads, tracks and paths, worked out on your own computer. While you draw, you see the route's heights, climbs, route points and the things worth checking. You can also open your own GPX files.

This repository holds **Servalan's releases and user guides**, and it is where you can **report a problem or suggest something**. The app's source code is not here.

> **Early feedback builds.** Servalan is in early testing with a small group of feedback users. Expect rough edges, and please tell us about them.

## Get Servalan

Download the latest installer from **[Releases](../../releases/latest)**:

- **macOS** (Apple silicon, macOS 15 Sequoia or later): `Servalan-<version>-macos-arm64.dmg`
- **Windows** (64-bit Windows 10 or 11): `Servalan-<version>-windows-x64.exe`

The feedback builds are not signed yet, so macOS and Windows will warn you the first time you open Servalan. [Installing Servalan](docs/install.md) shows how to get past the warning.

## The current release: 0.1.10

**New in 0.1.10:**

- **Select a stretch on any route,** including a file you haven't made your own version of, the sample, or a route you're only viewing. See its figures, zoom to it, copy it, or save it as a section.
- **Download with Servalan's heights.** When a route from a file had missing heights, you can include the ones Servalan added. Your file's own heights are never changed.
- **Main roads named in Roads only.** Things to check lists each main road the route uses, with its length.
- **A read-only library opens every route view-only,** and says so plainly.

Each release's full notes are on the **[Releases](../../releases)** page.

## What Servalan does

- **Draw a route that follows paths.** Click to add points, and the line follows real roads, tracks and paths. Choose how you travel: **Roads only**, **Touring**, **Gravel**, **Mountain bike** or **Walking**, or draw a straight line. The routing runs on your computer, so your routes never leave it. The map data for an area downloads when you first draw there, or all of the UK in one go.
- **Every straight stretch says why,** and **Things to check** lists what the map data doesn't say or warns about: unknown surfaces, trunk and main roads, fords and gates.
- **Find a place.** Type a town, village, hill or loch in Great Britain, a grid reference, or a latitude and longitude, and the map goes there.
- **Heights and climb** from Copernicus GLO-30 for routes you draw, and for files with missing heights. Where trees may make the climb read high, Servalan says so.
- **Open a GPX route** and explore it on the map and its height chart, with distance markers, climb, gradient colours and a time estimate.
- **Edit with care.** Select, cut, copy, paste and replace stretches, with a preview before anything changes. Undo any step, and save and restore named versions.
- **Route points and waypoints.** Name the places on your route, and keep places off the line too: cafés, water, bothies, campsites and more.
- **Show other routes alongside** while you edit, and copy stretches from them.
- **Your library on your computer,** with folders, search by name, by place or by notes, and saved sections. Download routes as GPX with their route points and waypoints.
- **Ordnance Survey maps** of England, Scotland and Wales with your own free OS key.

## What's not in it yet, but planned

These are planned, roughly in this order. There are no dates yet.

- **More maps.** A cycle map, satellite and terrain views, overlays such as hill shading and rights of way, and maps you can save for use offline.
- **Places, times and days.** Cafés, shops, water and campsites along your route from the map data. Arrival times at your own pace, and a trip split into days.
- **Checking a route.** More of what's worth a look before you ride, such as steep climbs and long gaps without water. Routes compared side by side.
- **Your rides.** Bring in rides you've recorded, see where you've been on a heatmap, and add notes and photos.
- **Getting it out.** Send a route to your GPS device, add it to Garmin Connect, or print it.
- **An assistant,** off unless you turn it on. It suggests changes for you to preview and accept, and never sends anything anywhere.

## Guides

- [Installing Servalan](docs/install.md)
- [How to get a free OS key](docs/os-key.md), for Ordnance Survey maps of England, Scotland and Wales
- [Reporting a problem](docs/reporting.md)

## Tell us what you think

[Open an issue](../../issues/new/choose) to report a problem or suggest an idea. Please search the existing issues first, in case someone has already raised it.

**No GitHub account?** Use the [feedback form](https://forms.gle/n2zXrZZaZMspB5qz6) instead: you don't need to sign in to GitHub.

## Licences

Servalan includes open-source software and open data. See [Third-party notices](THIRD-PARTY-NOTICES.md).
