# Brigand: Oaxaca — Japanese Translation Mod / 日本語化MOD

[English](README.en.md) · [ダウンロード / Releases](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/releases) · [詳細な導入・撤去手順](INSTALL.md) · [既知の制約](KNOWN_ISSUES.md)

## English overview

An unofficial Japanese localization mod for **Brigand: Oaxaca**, covering the base game, all story DLCs and included stories (eight sections in total). The project contains **34,076 translation units**, produced primarily with a local AI translation pipeline using PLaMo 3 Translate, terminology dictionaries, automated validation and limited Codex repairs.

- **v0.1.0-beta**, built against Windows / Steam 18.9B (Build 27019873).
- All eight sections have undergone static verification. Japanese startup and gameplay have been confirmed; full-game and all-section runtime testing is not complete.
- No executable modifications or additional DLLs are required.
- Choose either the base-only or all-eight-sections ZIP from Releases. The latter already includes the base game; install only the sections you own and have installed.
- Installation requires local asset copying and editing three existing entries in `Settings.ini` (language and fonts).

**[Download the mod](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/releases/tag/v0.1.0-beta)** · **[English README](README.en.md)** · **[English installation guide](INSTALL.en.md)** · [Known limitations and safety notes](KNOWN_ISSUES.md)

If you also use the [Two-Hole Balaclava Mods](https://github.com/DosCoiDev/brigand-balaclava-mods), install them before the Japanese translation mod.

---

**非公式の日本語化MOD、v0.1.0-betaです。** 本編・全DLC・付属ストーリーを含む合計8区分に対応します。正規ゲームと、利用する区分に必要なDLCを別途所有・インストールしてください。

[Brigand: Oaxaca Steamストア（原作）](https://store.steampowered.com/app/652410/Brigand_Oaxaca/)

## 対応バージョンと確認範囲

- Windows / Steam版 **18.9B、Build 27019873** を基準に作成。別ビルド・他ストア版・Linux/Protonは動作保証しません。
- **KISS v5**を基礎とし、プロジェクト全体の翻訳対象は**34,076件**です。本編専用ZIPにはその本編用部分だけを収録します。
- **PLaMo 3 Translateを主体としたローカルAI翻訳**に、用語辞書・Validator・限定的なCodex修復を使用しました。全件の手動校正済みという意味ではありません。
- 全8区分の静的検証済み。**日本語での起動・プレイ確認済み**ですが、**全編・全8区分の実機検証は未完了**です。
- EXE改変・DLL追加は不要です。ゲーム本体、画像・音声・モデル、フォント、セーブは配布しません。

## ダウンロードはどちらか1つ

[Releaseページ](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/releases/tag/v0.1.0-beta)の**Assets**から選びます。GitHubの「Code → Download ZIP」や自動生成される「Source code」はMOD本体ではありません。

| ZIP | 内容 | 選ぶ目安 |
|---|---|---|
| `brigand-oaxaca-ja-v0.1.0-beta-base.zip` | Oaxaca本編のみ | まず本編だけを導入したい方 |
| `brigand-oaxaca-ja-v0.1.0-beta-all8.zip` | 本編を含む合計8区分 | DLC・付属ストーリーにも導入したい方 |

**全区分版には本編が含まれます。両方を導入する必要はありません。** 全区分版を選んでも、未所有・未インストールのDLCは利用できません。対応する区分だけを導入してください。「全8区分」は「8個のDLC」という意味ではありません。

収録区分：Oaxaca、Panama、Nightmare、Battles、Fortress、Squirrel、Panzy、Mod Tutor。

## はじめての導入

詳しい手順は[INSTALL.md](INSTALL.md)。英語手順は[INSTALL.en.md](INSTALL.en.md)です。

1. ゲームとランチャーを終了します。Steamで「管理 → ローカルファイルを閲覧」から、`Brigand.exe`と`Settings.ini`があるフォルダを開きます。
2. `Settings.ini`と`Saves`全体をゲーム外へバックアップします。既存の`(JA)`フォルダ・JA.gamがあれば、その全体も退避してください。
3. **バラクラバMODを併用する場合は、先にバラクラバMOD、その後に日本語化MODを導入します。** バラクラバMODは同梱していません。すべてのバージョン・改造との互換性を保証するものではありません。
4. ダウンロードしたZIPを、まずデスクトップ等の作業フォルダへ展開します。展開フォルダ自体をゲームの中へ入れるだけでは導入になりません。
5. 対象ごとに、ゲームの`Assets/DEFAULT`を新しい`Assets/<区分名> (JA)`へコピーし、対象の英語アセットの**中身**、ZIP側の同名JAアセットの**中身**の順で重ねます。コピーするのはアセットデータだけです。英語原本へ上書きしません。
6. ZIP側`Stories/<区分名> (JA).gam`をゲームの`Stories`へ追加します。原本の英語.gamを置換しません。
7. ゲーム終了中に、ゲーム直下の`Settings.ini`をメモ帳で開き、次の**3項目だけ**を書き換えます。

変更前の例：

```ini
Lang=None
FontType=arial bold
FontType2=arial bold
```

変更後：

```ini
Lang=japanese
FontType=MS Gothic
FontType2=MS Gothic
```

`Lang`の値は`JA`ではなく**`japanese`**です。既存の行を変更し、同じキーを追加・重複させないでください。その他の設定は維持します。`ms gothic`と小文字で保存されても同じ設定です。MS GothicはWindowsの日本語フォントで、MODには同梱しません。

8. 保存後にSteamから公式ランチャーを開き、`Language: Japanese`を確認します。今回の環境では0キーの循環候補から日本語を選べなかったため、INIを直接指定して動作確認しました。**Japaneseと表示されたら0キーで切り替え直さないでください。** Enterは保存とゲーム起動を行います。
9. 通常の`BRIGAND - OAXACA`を選び、まずニューゲームで確認してください。`(JA)`ストーリーは通常一覧から隠れ、言語設定に応じて自動的に読み込まれます。

## 展開後の構成（例）

```text
brigand-oaxaca-ja-v0.1.0-beta-base/
  README.md
  README.en.md
  INSTALL.md
  INSTALL.en.md
  UNINSTALL.md
  KNOWN_ISSUES.md
  LICENSE.md
  manifest.json
  SHA256SUMS.txt
  Assets/
    BRIGAND - OAXACA (JA)/
      Scripts/
      Objects/
  Stories/
    BRIGAND - OAXACA (JA).gam
```

画像・音声・モデルは入っていないため、上の手順5のローカルコピーが必要です。Steamのインストール先は環境ごとに違います。ゲーム直下が二重に入れ子にならないようにしてください。

## アンインストールと不具合

[UNINSTALL.md](UNINSTALL.md)に従い、このMOD用に追加したJAアセットとJA.gamだけを撤去し、バックアップした設定を戻します。`DEFAULT`、英語ストーリー、既存セーブを削除しないでください。

不具合は[GitHub Issues](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/issues)へ、MOD版・ゲーム版・対象区分・場面・再現手順・原文/表示文・併用MODを記載してください。APIキー、個人情報、ユーザー名を含む絶対パス、セーブ全体、内部作業ログは投稿しないでください。詳しくは[既知の制約・対処](KNOWN_ISSUES.md)を参照してください。

過去の開発中にDefender検出が発生しており、原因は未確定です。誤検知とは断定していません。セキュリティ警告が出た場合は中止して記録し、**無効化・除外追加・強制復元による回避はしないでください。**

原作の権利はBrian J. Lancaster / Laughing Coyote Softwareに帰属します。このプロジェクトは原作者による公式翻訳ではありません。配布条件は[LICENSE.md](LICENSE.md)を確認してください。


## DosCoiDev ASCII Logo
```
                                      ###################
                                  ######                #####
                                ####       #########        ####
                              ###      ##################      ###
                            ###      ######################      ###
                           ##      #########################      ###
                          ##       ##########################       ##
                         ##       # ####    #######     ######       ##
                        ##        ####   ##    ##   #     ## #       ###
                        ##        # ##        ####       #####        ##
                        #####      ##########################      #####
                         #####     ##########################     #####
                       ###       ##   ####################   #        ##
                        ##     ####   ####################  #####     ##
                        ###  ######## ## ############## ## ########  ##
                         ## # #########  ##############  ## ######## ##
                          ## #########   #           ##  #############
                          # ##########  ################ ############
                          ########   ###    ##    ##    ###  ########
                          # ######  ####  # ##  # ## ## ##   ########
                           #######   ###    ##    ##    ##   ########
                                  ######    ##    ##    ######
                                  ###########################
                                   ######################## #
                                   ###########    ###########

            #########                  ########          #  ########
            ##     ### ######  ###### ###       #######  #  ##     ## ###### #    #
            ##     ##  ##   ## ###### ###       ##   ## ##  ##     ## ###### ##  ##
            #########  ##   ##  #####  #######  ##   ## ##  ## ###### #####   ####
             #######    #####  #####    #######  #####   #  #######    #####   ##

                                     ######## ###  ########

```
