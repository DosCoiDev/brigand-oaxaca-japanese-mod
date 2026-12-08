# Detailed installation guide

[README](README.en.md) · [日本語](INSTALL.md) · [Removal](UNINSTALL.md)

## 1. Check version and archive

The verified target is Windows / Steam **18.9B, Build 27019873**. Check the Release notes after game updates; compatibility with another build is not guaranteed.

Download **one** Release asset: the `base.zip` edition for Oaxaca only, or `all8.zip` for all eight sections **including Oaxaca**. Installing both is unnecessary. Extract to a work folder outside the game, such as your Desktop. Open the outer extracted folder: it contains README files, `Assets/` and `Stories/`.

The ZIP is a translated BSL/GAM patch. Original images, sound and models are not included, so copying your local original assets in step 4 is required.

## 2. Close and back up

Close both the game and launcher. In Steam, right-click Brigand → Manage → Browse local files. Confirm the game root contains `Brigand.exe` and `Settings.ini`.

Copy the following to a dated folder **outside** the game:

- `Settings.ini` and the entire `Saves` folder.
- Any saves in another location or Steam Cloud: keep a local backup as well.
- Any existing `Assets/<section> (JA)` and `Stories/<section> (JA).gam` files.
- Original assets changed by another mod, following that mod's backup instructions.

Do not mix old JA versions into a new installation. Move the backed-up old JA copy somewhere identifiable before creating fresh JA folders. Do not delete unknown files. Existing-save compatibility is unverified: start a new game and use new save slots first.

## 3. Balaclava mod order

If you use the **Balaclava mod, install Balaclava first, then install this Japanese mod**. Follow Balaclava's own installation guide, and use those installed assets as the local sources in the next step. Installing it after the Japanese copy can leave JA resources inconsistent.

Balaclava is not bundled. The specified order does not guarantee compatibility with every version or other mod. Mods changing BSL/GAM may conflict.

## 4. Install Oaxaca

1. **Copy** the game's `Assets/DEFAULT` folder to a new `Assets/BRIGAND - OAXACA (JA)`. Do not move or rename DEFAULT.
2. Copy the **contents** of the game's `Assets/BRIGAND - OAXACA` over the new JA copy. Replace files only inside that JA copy.
3. Copy the **contents** of the extracted ZIP's `Assets/BRIGAND - OAXACA (JA)` over the same JA copy, replacing its BSL files.
4. Add the ZIP's `Stories/BRIGAND - OAXACA (JA).gam` to the game's `Stories` folder. Keep the original `BRIGAND - OAXACA.gam` untouched.

The final structure, relative to the real game root, is:

```text
Brigand/
  Brigand.exe                          (unchanged)
  Settings.ini                        (edit only the three entries below)
  Assets/
    DEFAULT/                          (unchanged)
    BRIGAND - OAXACA/                  (unchanged)
    BRIGAND - OAXACA (JA)/
      Scripts/globals.bsl
      Scripts/chapter0.bsl
      Objects/...
      Images/...                      (from local legitimate assets)
      Sounds/...                      (from local legitimate assets)
  Stories/
    BRIGAND - OAXACA.gam               (unchanged)
    BRIGAND - OAXACA (JA).gam          (new)
  Saves/                              (preserve existing files)
```

Avoid `Assets/Assets/...` or a second `BRIGAND - OAXACA (JA)` nested inside the JA folder. There is no step that replaces an EXE, DLL or font.

## 5. Other sections in all8

Repeat step 4 **only for sections you own and have installed**. Every section uses this priority: DEFAULT → that section's English assets → the ZIP's matching JA assets. Do not use Oaxaca's English assets as the source for every DLC.

| Section | Original assets under `Assets/` | New assets under `Assets/` | New file under `Stories/` |
|---|---|---|---|
| Oaxaca | `BRIGAND - OAXACA` | `BRIGAND - OAXACA (JA)` | `BRIGAND - OAXACA (JA).gam` |
| Panama | `BRIGAND - PANAMA` | `BRIGAND - PANAMA (JA)` | `BRIGAND - PANAMA (JA).gam` |
| Nightmare | `BRIGAND - NIGHTMARE` | `BRIGAND - NIGHTMARE (JA)` | `BRIGAND - NIGHTMARE (JA).gam` |
| Battles | `BRIGAND - BATTLES` | `BRIGAND - BATTLES (JA)` | `BRIGAND - BATTLES (JA).gam` |
| Fortress | `BRIGAND - FORTRESS` | `BRIGAND - FORTRESS (JA)` | `BRIGAND - FORTRESS (JA).gam` |
| Squirrel | `BRIGAND - SQUIRREL` | `BRIGAND - SQUIRREL (JA)` | `BRIGAND - SQUIRREL (JA).gam` |
| Panzy | `BRIGAND - PANZY` | `BRIGAND - PANZY (JA)` | `BRIGAND - PANZY (JA).gam` |
| Mod Tutor | `MOD TUTOR` | `MOD TUTOR (JA)` | `MOD TUTOR (JA).gam` |

Skip a section if its original assets/story are missing. Base-game owners can use the base-only ZIP without any DLC. `manifest.json` lists the translated files; `SHA256SUMS.txt` records their hashes. Locally copied original resources are not listed as ZIP payload.

## 6. Set Japanese and MS Gothic

With game and launcher closed, open the **existing** `Settings.ini` in the game root with Notepad. Do not accidentally create `Settings.ini.txt`. Replace only these three existing entries.

Before (example):

```ini
Lang=None
FontType=arial bold
FontType2=arial bold
```

After (confirmed configuration):

```ini
Lang=japanese
FontType=MS Gothic
FontType2=MS Gothic
```

- Do not duplicate keys. The language value is `japanese`, not `JA`.
- Set **both** font entries. The confirmed setup also used `FontPlug=hud`, `FontSize=mid` and `FontSize2=mid`; leave them alone if already set. Other font/size/resolution combinations are not guaranteed.
- MS Gothic is not included in the mod. If unavailable on your Windows installation, the same display configuration is not verified. Use official Windows font/language features to obtain it; do not use an untrusted font download.
- Preserve unrelated settings such as difficulty, achievements, resolution and input preferences.
- Save and close the file. A running launcher may overwrite your edit.

## 7. Confirm language

Open the official launcher through Steam. It should report `Language: Japanese`. The tested launcher did not expose Japanese in the 0-key language cycle, so the working method is direct INI selection. Do not cycle with 0 again once Japanese is selected. **Enter saves and launches the game.**

Choose the ordinary story, such as `BRIGAND - OAXACA`. The matching JA story is selected automatically by language and is normally hidden from the story list. Test a new game, dialogue and choices before using new save slots.

Stop on errors or security detections and follow [KNOWN_ISSUES.md](KNOWN_ISSUES.md). Do not disable security protection to continue.
