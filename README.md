# PokeCollection — JP Edition

A retro-styled collection tracker for the original Japanese Pokémon TCG sets. Track which cards you own across every set, with Gen 1 Game Boy sprites and a dark pixel-art interface.

> Currently covers the first four Japanese sets only: **Base Set, Jungle, Fossil, and Rocket**. More sets may be added in the future.

## Features

- 4 official Japanese sets with verified card lists (263 cards total)
- Gen 1 Game Boy sprites for all Pokémon cards
- Cards appear as silhouettes until marked as owned
- Holo Rare cards have an animated shimmer effect
- Filter by All / Owned / Missing
- Multilingual support: FR / EN / JP
- Search across all three languages simultaneously
- Progress bar and completion stats per set and globally
- Export / Import collection as JSON
- Works offline — single HTML file, no dependencies
- Ready for GitHub Pages

## Usage

Open `index.html` in any browser, or deploy to GitHub Pages. Click a card to toggle it as owned. Your collection is saved automatically in your browser's localStorage.

## Sets

| Set | Japanese name | Year | Cards |
|-----|--------------|------|-------|
| Base Set | 拡張パック | 1996 | 102 |
| Jungle | ポケモンジャングル | 1997 | 48 |
| Fossil | 化石の秘密 | 1997 | 48 |
| Rocket | ロケット団 | 1997 | 65 |

## Files

| File | Description |
|------|-------------|
| `index.html` | The app — self-contained, no dependencies |
| `icon.png` | Home screen icon (192×192) |
| `manifest.json` | Web app manifest for Android shortcut |


## Android APK signing (one-time setup)

Release APKs are signed with a persistent upload key so Android accepts future updates over an installed release. **Never commit the keystore or its passwords to this repository.** Keep a secure backup of the keystore: if it is lost, future APKs cannot update installs signed with that key.

1. On a trusted computer with a JDK installed, create the keystore (choose and securely store the passwords when prompted):

   `keytool -genkeypair -v -keystore pokecollection-release.jks -alias pokecollection -keyalg RSA -keysize 2048 -validity 10000`

2. Convert the keystore to Base64.

   **Windows PowerShell:**
   `[Convert]::ToBase64String([IO.File]::ReadAllBytes(".\\pokecollection-release.jks")) | Set-Clipboard`

   **macOS / Linux:**
   `base64 < pokecollection-release.jks | tr -d '\\n'`

3. In GitHub, open **Settings → Secrets and variables → Actions → New repository secret** and create these four secrets:

   | Secret name | Value |
   |---|---|
   | `ANDROID_KEYSTORE_BASE64` | The Base64 output from step 2 |
   | `ANDROID_KEYSTORE_PASSWORD` | The keystore password |
   | `ANDROID_KEY_ALIAS` | `pokecollection` |
   | `ANDROID_KEY_PASSWORD` | The key password (often the same as the keystore password) |

4. Run **Actions → Build Android APK → Run workflow** on `main`. Download the `PokeCollection-release-apk` artifact.

Pull requests build a debug-signed APK for CI validation only; its debug certificate is not stable and it must not be used for distribution. APKs intended for installation and updates must come from a successful release build and use the persistent signing key above.

---

© 2026 Steamfor — License CC BY-NC-SA 4.0. Personal use only.
Not affiliated with Nintendo / Game Freak / The Pokemon Company.
Pokemon is a trademark of Nintendo / Game Freak / The Pokemon Company.
Sprites provided by PokeAPI (github.com/PokeAPI/sprites).
