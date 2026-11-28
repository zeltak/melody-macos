# Mac integration patches

Built against upstream `main` at `e9142238` (2026-11-21); with 0003, protocol level 37.
`scripts/build-upstream.sh` applies only `*.patch` directly in this folder.

| Active patch | Purpose |
| --- | --- |
| `0001-macos-keep-the-bundle-icon-in-the-dock.patch` | Preserve the app bundle’s Dock icon. |
| `0002-macos-integration.patch` | Locate-file plugin and playing context; scans beside another writer; saved side-panel order/front; optional pause on close; Opus 128 preset; damaged-packet recovery with per-frame audio format handling; SMB-safe temporary names. |
| `0003-output-names-and-hiding.patch` | Outputs named, hidden, ordered and given icons by the user (ADR-0361, protocol level 37): Settings › Engines › Outputs of the chosen engine lists its outputs -- its own audio, agents, UPnP speakers -- dragged or moved into order, each with Show, a name to edit and an icon to pick (Lucide icons built into the app); the engine keeps all of it, gives every client the names, order and icon names, and leaves hidden outputs out unless one plays. The playback menu shows the icons. Upstream: carnager/melody-music#16. |

The integration patch consolidates the former patches 0002–0008 because they
overlap files refactored upstream. Their originals are retained in
`archive-20261118/`. It keeps upstream’s protocol level 36, rather than applying
the old patch’s level 33. The damaged-packet real-file regression test and its
mono-frame fixture remain part of the patch.

The local lyrics appearance patch 0009 is archived: upstream ADR-0353 now
provides Page, Stage, Sleeve and Reading looks with per-look font and colors.
Its implementation supersedes the former Aa dialog. Existing settings are
preserved in the user’s preferences; the upstream looks use their own keys.

The upstream schema 57→58 upgrade is used unchanged. Back up databases before
installation; the engine and GUI also create versioned backups on upgrade.
