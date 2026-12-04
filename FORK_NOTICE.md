# Modified fork notice

This copy is based on [Millida Launcher](https://github.com/millida/launcher).

- Fork changes by **GamerHE**. This is the fork author's nickname; Millida's original authorship and notices are preserved.
- Change date: **December 4, 2026**.
- License: **GNU GPL-3.0-only**; the full text is in [LICENSE](LICENSE).

## Changes in this copy

- Added a separate Microsoft sign-in for launching licensed Minecraft Java Edition without requiring a Millida sign-in.
- The sign-in screen now shows both Millida and Microsoft options. Millida services still require a separate Millida session.
- Updated the README with the sign-in options and source availability guidance for distributed builds.

Original author and license notices were not replaced. This fork is not an official Millida Launcher release.

This repository currently contains source code only; it has no installer for this fork. Before publishing a build, follow [TRADEMARK.md](TRADEMARK.md): change the product name and artwork, register your own Microsoft client ID, and configure your own services. Microsoft sign-in is enabled only after configuring your own public Client ID; Millida's fallback client ID has been removed.

When distributing a built copy, place a clear link to the corresponding source next to the download and keep that source available. GNU GPLv3 sections 5 and 6 describe the conditions for conveying modified source and object code.
