# Teams Recording Downloader

A Chromium Manifest V3 extension (`v1.0.5`) that saves Microsoft Teams meeting recordings you can play in SharePoint or OneDrive (`sharepoint.com`, `sharepoint.us`, `svc.ms`) as local MP4 files. *(Independent tool; not affiliated with Microsoft.)*

## Install

- **Chrome Web Store:** [Recording Downloader for Teams](https://chromewebstore.google.com/detail/cdakijmbkeonaooppnbmehedbgeapbef)
- **Firefox Add-ons (AMO):** [Teams Recording Downloader](https://addons.mozilla.org/en-US/firefox/addon/teams-recording-downloader/)
- **Product Page & Docs:** [apps.serp.co/teams-recording-downloader](https://apps.serp.co/teams-recording-downloader)
- **Unpacked Chromium Release:** Download `teams-recording-downloader-v1.0.5.zip` from [GitHub Releases](https://github.com/GanjaFarmer/teams-recording-downloader/releases).

## How Teams Recording Capture Works

Microsoft Teams stores cloud meeting recordings on OneDrive for Business and SharePoint (`*.sharepoint.com`, `*.sharepoint.us`) and streams playback through Microsoft Stream / `*.svc.ms` media endpoints. This extension runs strictly on SharePoint and `svc.ms` domains—never on unrelated sites. `inject.js` and `site-adapter.js` observe the authenticated playback stream loaded in your tab, and the MV3 offscreen document downloads and transmuxes the recording into a local MP4 file directly inside your browser.

### Key Capabilities

- **Strictly scoped to SharePoint / OneDrive:** Host permissions are limited to `sharepoint.com`, `sharepoint.us`, `svc.ms`, and `auth.serp.co`.
- **In-player download button:** `player-button.js` places a one-click download button right on the Stream/SharePoint recording player.
- **Full unpacked release vs. store build:** Store builds respect owner-blocked download settings per store policy; this unpacked full build lets you save recordings you can play in your authenticated browser session.
- **Local browser-only assembly:** Segments are fetched and muxed to MP4 locally—no third-party upload or cloud conversion.

## Repository Layout

```text
.
├── extension/
│   ├── manifest.json                 # MV3 manifest (v1.0.5)
│   ├── background-enhanced.js        # Service worker: download queue, context menu, notifications
│   ├── background-bridge.js          # Message bridge between SharePoint tab, popup, and offscreen
│   ├── content.js / content-bridge.js# SharePoint / Stream playback page content scripts
│   ├── site-adapter.js               # Teams recording title and stream discovery
│   ├── inject.js / player-button.js  # Page-context media observer and player download button
│   ├── offscreen.html / offscreen.js # Offscreen stream download and MP4 muxer
│   ├── popup.html / popup.js         # Toolbar popup and activation UI
│   ├── auth/                         # SERP email-code activation modules
│   └── modules/                      # Stream engine and shared utilities
├── scripts/package-extension.mjs     # Manifest validator and ZIP release packager
├── CHANGELOG.md
└── LICENSE
```

## Loading Unpacked Locally

Works in Chrome, Brave, Edge, Arc, Opera, and Vivaldi:

1. Download `teams-recording-downloader-v1.0.5.zip` from [GitHub Releases](https://github.com/GanjaFarmer/teams-recording-downloader/releases), or build it locally:
   ```bash
   node scripts/package-extension.mjs
   ```
2. Extract the archive to a permanent folder (or load `extension/` directly).
3. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and choose that folder.
4. Open any Microsoft Teams recording in SharePoint or OneDrive and click the player download button or toolbar popup.

## Permissions Explained

- `activeTab` / `tabs` / `scripting` / `webRequest`: Detects Teams meeting recording streams on `sharepoint.com`, `sharepoint.us`, and `svc.ms` only.
- `offscreen`: Downloads stream segments and muxes them into MP4 locally in MV3.
- `declarativeNetRequest`: Supplies temporary SharePoint origin/referer headers during active downloads.
- `downloads` / `storage` / `contextMenus` / `notifications`: Writes the MP4 to Downloads, stores preferences, and provides context-menu and completion notifications.
