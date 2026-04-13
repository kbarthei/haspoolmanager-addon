# HASpoolManager Home Assistant Addon

[![Add repository on my Home Assistant][repository-badge]][repository-url]

3D Printing Filament Lifecycle Manager for Bambu Lab printers — tracks every spool from purchase to print.

## Installation

1. Click the button above, or manually add this repository URL in your Home Assistant Add-on Store:
   ```
   https://github.com/kbarthei/haspoolmanager-addon
   ```
2. Find **HASpoolManager** in the store and click **Install**
3. Start the addon — it auto-discovers your Bambu Lab printer, no configuration needed

## Features

- Zero-config sync via HA websocket (no YAML editing needed)
- RFID exact match + fuzzy matching for spool identification
- Per-print cost tracking and analytics
- AI-powered order parsing (paste order emails)
- Mobile-first PWA (installable on iOS home screen)
- AMS drying status monitoring

## Links

- [Source Code](https://github.com/kbarthei/HASpoolManager)
- [Documentation](https://github.com/kbarthei/HASpoolManager/blob/main/ha-addon/haspoolmanager/DOCS.md)
- [Releases](https://github.com/kbarthei/HASpoolManager/releases)

[repository-badge]: https://img.shields.io/badge/Add%20repository%20to%20my-Home%20Assistant-41BDF5?logo=home-assistant&style=for-the-badge
[repository-url]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fkbarthei%2Fhaspoolmanager-addon
