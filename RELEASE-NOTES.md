# Kinex v1.0.0-beta.2

## Automatic roster sync

Open Kinex before entering the world. The real roster now starts listening automatically, including after a reload. The dashboard still shows connection status.

### Changes since beta.1

- Removed **Start Sync** from the dashboard.
- Added **Pause Sync**, **Resume Sync** and **Restart Sync** under **Settings → Roster Sync**. Pause before switching game accounts. Reopening Kinex starts sync again.
- If the reader stops or fails to start, Kinex retries after 15 seconds. Use **Restart Sync** to retry immediately.

### Updating and troubleshooting

Close Kinex and replace the old executable with the new **Kinex.exe**. Your local roster and settings stay in place. Windows x64, Microsoft Edge and .NET Framework 4.8 are required. This beta is unsigned.

Passive sync requires [Npcap](https://npcap.com/). Manual entry still works without it. If a character is missing, check Npcap and make sure only one roster window is syncing. Enter the world again with Kinex open if it missed the login.

### Still manual

- Enter combat power and weekly Conquest and Transcendence counts yourself.
- If Craft or Buy is unknown, open the corresponding game menu or enter the count manually. Shared Buy below 16/16 still needs manual entry.

**SHA-256 for Kinex.exe**

`5232ec68a6cbad5058b542a81574343cb6f520cc9d30c8549fdb392c51b8a52c`
