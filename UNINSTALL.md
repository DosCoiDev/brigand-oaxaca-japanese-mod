# アンインストール / Uninstall

[日本語README](README.md) · [English README](README.en.md)

## 日本語

1. ゲームとランチャーを終了してください。試験で作ったセーブや必要な画像は、まずゲーム外へ保存してください。
2. このMOD用に追加した`Assets/<区分名> (JA)`フォルダと`Stories/<区分名> (JA).gam`だけを撤去します。本編なら`Assets/BRIGAND - OAXACA (JA)`と`Stories/BRIGAND - OAXACA (JA).gam`です。区分名は[導入表](INSTALL.md#5-全区分版の追加分)で確認してください。
3. 導入前に別のJA版を退避していた場合は、必要に応じてその版の一式を戻します。異なる版を混在させないでください。
4. 導入前の`Settings.ini`をバックアップから戻します。ほかの設定を後で変更している場合は、`Lang`・`FontType`・`FontType2`だけを記録した元値へ戻す方法もあります。元値は利用者ごとに異なります。例の`Lang=None`を無条件に当てはめないでください。
5. 既存セーブが変わっていないか確認します。復元が必要な場合だけ、ゲームとSteamの同期状態を確認してバックアップから戻してください。`Saves`全体を無条件で消さないでください。

**DEFAULT、英語版・他言語版のアセット/GAM、EXE・DLL、既存セーブは削除しません。** 不明なフォルダを「MOD用」と決め付けて削除しないでください。Steamの整合性確認が追加MODファイルを自動削除する前提にもしていません。

バラクラバMODも撤去したい場合は、そのMODの説明とバックアップに従って別途行います。本MODの撤去は、ほかのMODが原本へ加えた変更を元に戻すものではありません。

Defender等に隔離されたファイルを復元・再コピーする手順は含みません。検出された場合は起動を中止し、通常のセキュリティ処置に従ってください。

## English

1. Close the game and launcher. Preserve any test saves or screenshots you want to keep outside the game first.
2. Remove **only** the JA asset folder and JA story added for this mod: `Assets/<section> (JA)` and `Stories/<section> (JA).gam`. For Oaxaca, these are `Assets/BRIGAND - OAXACA (JA)` and `Stories/BRIGAND - OAXACA (JA).gam`. See the [installation table](INSTALL.en.md#5-other-sections-in-all8).
3. Restore a previously backed-up JA edition as a complete set if needed; do not mix versions.
4. Restore your original `Settings.ini`. If you have changed unrelated preferences since installation, restore just `Lang`, `FontType` and `FontType2` to **your recorded original values**. Do not assume the example values match your prior settings.
5. Check existing saves. Restore from backup only if necessary, with the game closed and Steam Cloud synchronization understood. Never indiscriminately delete the `Saves` folder.

**Do not remove DEFAULT, English/other-language assets or stories, EXE/DLL files, or existing saves.** Do not assume Steam verification removes extra mod files. If a folder's origin is unclear, stop before deleting it.

Uninstall Balaclava or another mod separately using its own guide/backups. Removing this Japanese mod does not undo changes another mod made to original files. Do not force restoration or recopy files quarantined by security software; stop and follow normal security remediation.
