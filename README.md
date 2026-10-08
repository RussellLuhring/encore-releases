# Encore — releases

Signed Windows installers for **Encore**, the financial modelling application from Ferox, LLC.

- **Download:** the latest `EncoreNew_Setup_v<version>.exe` is under [Releases](https://github.com/RussellLuhring/encore-releases/releases/latest). Every installer is signed with Ferox's EV code-signing certificate; Windows shows *Ferox, LLC* as the publisher.
- **Trial:** a fresh install runs a 30-day evaluation with every feature enabled, then continues as the Viewer edition. A licence file unlocks it — see the Licensing guide in Encore's Help menu.
- **Updating:** Encore checks this repository for new versions when you turn on *Check for a new version when it starts* (Settings ▸ Preferences) or choose **Help ▸ Check for Updates**. It reads `latest.json` from the newest release and, only when you ask, downloads the installer, verifies its SHA-256 and signature, and runs it.

`latest.json` (published beside each installer) is the machine-readable manifest:

```json
{
  "version": "1.2.3",
  "url": "https://github.com/RussellLuhring/encore-releases/releases/download/v1.2.3/EncoreNew_Setup_v1.2.3.exe",
  "sha256": "…",
  "size": 12345678,
  "notes": "What changed",
  "notesUrl": "https://github.com/RussellLuhring/encore-releases/releases/tag/v1.2.3",
  "published": "2026-10-08"
}
```

Source code is not published here. Support: see the contact details in Encore's Help ▸ About.
