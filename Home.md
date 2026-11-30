
# Frigate Recording Downloader

A Home Assistant custom integration that adds a sidebar panel for browsing and downloading MP4 recordings directly from Frigate.

## Project status

**Early development (0.x) — not yet recommended for production use.**

See the [GitHub releases](https://github.com/TulkasLord/frigate-recording-downloader/releases) for published versions and release notes. Public behavior and configuration may change while the integration matures.

## What it does

- Discovers camera names from Frigate.
- Displays a calendar of dates with recordings for the selected camera.
- Provides **Today** and **Latest recording** shortcuts.
- Lets users choose a start date, start time, and duration.
- Supports preset durations and custom recording durations.
- Checks recording availability before creating the download.
- Downloads available footage when only part of the requested interval exists.
- Downloads MP4 through Frigate's direct clip endpoint, preserving the source recording's speed and audio.
- Streams the MP4 through Home Assistant to the browser.

![Frigate Download panel](https://github.com/user-attachments/assets/efa23ec7-d99d-4bb1-a06f-e5796545f769)

## Requirements

- A working Home Assistant installation.
- A reachable Frigate instance.
- Network connectivity from Home Assistant to both configured Frigate endpoints.
- A Frigate account authorized to access the requested recordings.
- Home Assistant administrator access.

## Documentation

### For Home Assistant users

1. [Installation](Installation)
2. [Configuration and networking](Configuration)
3. [User guide](User-Guide)
4. [Troubleshooting](Troubleshooting)
5. [Security and privacy](Security-and-Privacy)

### For developers and maintainers

- [Architecture](Architecture)
- [Backend API reference](API-Reference)
- [Development guide](Development)
- [Testing and validation](Testing-and-Validation)
- [Translation guide](Translation-Guide)
- [Versioning policy](Versioning)
- [Contributing](Contributing)

## Important limitations

- Only one integration instance is supported.
- The panel requires a Home Assistant administrator.
- The project is not currently listed in the HACS default repository.
- Compatibility outside the environments explicitly tested by maintainers should be treated as unverified.

For current work and known gaps, see the [GitHub issues](https://github.com/TulkasLord/frigate-recording-downloader/issues).
