# Brigand: Oaxaca Japanese Translation Mod

[日本語](README.md) · [Releases / Downloads](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/releases) · [Installation guide](INSTALL.en.md) · [Known limitations](KNOWN_ISSUES.md)

**Unofficial Japanese translation mod, v0.1.0-beta.** Covers the base game, story DLCs and included stories: eight sections in total. A legitimate installation of [Brigand: Oaxaca](https://store.steampowered.com/app/652410/Brigand_Oaxaca/) and the DLC required for each section are necessary.

## Compatibility and verification

- Built against **Windows / Steam 18.9B, Build 27019873**. Other builds, storefronts and Linux/Proton are not verified.
- Based on **KISS v5**, with **34,076 translation units across the entire project**. The base-only ZIP contains the base-game subset.
- Primarily local AI translation using **PLaMo 3 Translate**, supported by a terminology dictionary, a Validator and limited Codex repairs. This is not a claim of complete human proofreading.
- Static verification covers all eight sections. **Japanese startup and gameplay have been confirmed. Full-game and all-section runtime testing remain incomplete.**
- No executable modification or additional DLL is required. No game executable, DLL, original images/audio/models, font or save data is included.

## Choose one download

Use the **Assets** under [v0.1.0-beta](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/releases/tag/v0.1.0-beta), not GitHub's automatically generated source archives or “Code → Download ZIP.”

| Archive | Contents |
|---|---|
| `brigand-oaxaca-ja-v0.1.0-beta-base.zip` | Oaxaca base game only |
| `brigand-oaxaca-ja-v0.1.0-beta-all8.zip` | All eight sections, **including the base game** |

**Do not install both archives.** The all-section edition already includes Oaxaca. Install only sections whose original game/DLC assets are present and which you own. Eight sections does not mean eight separate DLCs.

Sections: Oaxaca, Panama, Nightmare, Battles, Fortress, Squirrel, Panzy and Mod Tutor.

## Quick installation

See [INSTALL.en.md](INSTALL.en.md) for the complete folder table and recovery instructions.

1. Close both game and launcher. In Steam, use **Manage → Browse local files**. The correct game root contains `Brigand.exe` and `Settings.ini`.
2. Back up `Settings.ini` and the entire `Saves` folder outside the game. Also back up any existing JA assets/story files.
3. If using the **Balaclava mod, install Balaclava first, then this Japanese mod**. Balaclava is not bundled. This order is a requirement, not a guarantee of compatibility with every mod version.
4. Extract the ZIP to a temporary work folder, such as your Desktop. Merely moving the outer extracted folder into the game root does not install the mod.
5. For each selected section, copy the local game's `Assets/DEFAULT` to a new `Assets/<section> (JA)` folder. Overlay the **contents** of the section's original English assets, then the **contents** of the matching JA folder from this ZIP. Do not overwrite English assets. Copy asset data only; never copy EXE/DLL files.
6. Add the ZIP's `Stories/<section> (JA).gam` to the game's `Stories` folder. Leave the original English `.gam` untouched.
7. While the launcher/game are closed, edit these three existing lines in the game's `Settings.ini`:

Before (example):

```ini
Lang=None
FontType=arial bold
FontType2=arial bold
```

After:

```ini
Lang=japanese
FontType=MS Gothic
FontType2=MS Gothic
```

Use **`japanese`**, not `JA`. Replace existing entries; do not append duplicates. Preserve all other settings. Lowercase `ms gothic` written by the game is equivalent. MS Gothic is a Windows Japanese font and is not redistributed here.

8. Open the official launcher through Steam and check for **Language: Japanese**. The tested launcher did not offer Japanese when cycling languages with 0; direct INI selection was required. **Do not press 0 again once Japanese is selected.** Enter saves settings and launches the game.
9. Choose the ordinary `BRIGAND - OAXACA` story and test a new game first. `(JA)` stories are normally hidden and selected automatically by language.

The extracted archive contains `Assets/`, `Stories/`, bilingual README/install guides, uninstall/limitations/license notices and hashes. It does **not** contain original textures, sound or models: step 5 is essential. Avoid nested `Assets/Assets` folders or renaming JA.gam over the English file.

## Removal, reporting and safety

Follow [UNINSTALL.md](UNINSTALL.md). Remove only the JA asset/story additions and restore your backed-up settings. Do not delete `DEFAULT`, English stories or existing saves.

Report problems via [GitHub Issues](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/issues). Include the mod/game version, story, location, reproduction steps, relevant text and other mods. Do not upload credentials, personal information, absolute user paths, complete saves or internal work logs. See [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for troubleshooting.

A Defender detection occurred during development testing; its cause remains undetermined. It is **not declared a false positive**. Stop if security software flags anything; do not disable protection, add exclusions or force restoration to work around it.

Brigand and original story/script material belong to Brian J. Lancaster / Laughing Coyote Software. This is not an official developer translation. See [LICENSE.md](LICENSE.md) for redistribution conditions.
