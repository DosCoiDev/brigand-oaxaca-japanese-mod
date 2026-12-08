# 詳細インストール手順

[README](README.md) · [English](INSTALL.en.md) · [アンインストール](UNINSTALL.md)

## 1. 対応版とZIPを確認

対象はWindowsのSteam版18.9B / Build 27019873です。Steamの更新で版が変わった場合は、Releaseの対応表を確認してください。他ビルドでも動くとは保証しません。

ReleaseのAssetsから、本編専用`base.zip`または本編を含む全区分`all8.zip`の**一方だけ**を選びます。全区分版に本編も収録されているため、本編版を重ねる必要はありません。

ZIPをゲーム外（デスクトップ等）へ展開します。展開した外側フォルダを開き、`README.md`、`Assets`、`Stories`が並んでいることを確認します。ZIPは翻訳BSL/GAMの差分で、正規ゲームの画像・音声・モデルは含みません。

## 2. バックアップ

ゲームと公式ランチャーを終了します。Steamでゲームを右クリック→管理→ローカルファイルを閲覧。開いた**ゲーム直下**に`Settings.ini`があることを確認してください。

次をゲーム外の日時付きフォルダにコピーしてください。

- `Settings.ini`
- `Saves`フォルダ全体。別保存先やSteam Cloudにセーブを置いている場合は、そのデータも手元に退避する。
- 既存の`Assets/<区分名> (JA)`と`Stories/<区分名> (JA).gam`がある場合は、その全体。
- ほかのMODで原本アセットを変更する場合は、そのMODの指示に従って変更前のアセットも退避する。

既存JA版に異なる版を継ぎ足すと、古いファイルが残る場合があります。今回の版と区別できる場所へ既存JA版を移してから、新規JAフォルダを作成してください。由来が不明なファイルを削除しないでください。既存セーブの互換性は未保証です。まずニューゲーム・新規セーブ枠で試してください。

## 3. バラクラバMODを併用する場合

**先にバラクラバMOD、その後に日本語化MOD**の順です。バラクラバ側の正式手順でゲームへ導入し、その状態のアセットを次のローカルコピー元にします。日本語化後にバラクラバを重ねると、JAデータや必要なアセットが一致しなくなる可能性があります。

バラクラバMODは本ZIPに含まれません。ここで指定した順序以外、別バージョンや他MOD全般の互換性を保証しません。BSL/GAMを変更するMODとは競合する場合があります。

## 4. 本編を導入

1. ゲームの`Assets/DEFAULT`を**コピー**し、コピー先を新しい`Assets/BRIGAND - OAXACA (JA)`にします。原本を移動・改名しないでください。
2. ゲームの`Assets/BRIGAND - OAXACA`の**中身**を、そのJAフォルダへコピーします。置換の確認が出たら、新しく作ったJAコピー内だけを置換します。
3. 展開ZIPの`Assets/BRIGAND - OAXACA (JA)`の**中身**を、同じJAフォルダへコピーし、JAコピー内のBSLを置換します。
4. ZIPの`Stories/BRIGAND - OAXACA (JA).gam`を、ゲームの`Stories`へ追加します。原本`BRIGAND - OAXACA.gam`は残します。

最終的に、ゲーム直下から見て次の配置になります。

```text
Brigand/
  Brigand.exe                         ← 元のまま
  Settings.ini                       ← 後述の3項目だけ変更
  Assets/
    DEFAULT/                         ← 元のまま
    BRIGAND - OAXACA/                 ← 元のまま
    BRIGAND - OAXACA (JA)/            ← 新規のJAコピー
      Scripts/globals.bsl
      Scripts/chapter0.bsl
      Objects/...
      Images/...                     ← ローカルの正規アセットから
      Sounds/...                     ← ローカルの正規アセットから
  Stories/
    BRIGAND - OAXACA.gam              ← 元のまま
    BRIGAND - OAXACA (JA).gam         ← ZIPから追加
  Saves/                             ← 既存分を保全
```

`Assets/BRIGAND - OAXACA (JA)/BRIGAND - OAXACA (JA)/...`や`Assets/Assets/...`という二重配置にしないでください。EXE/DLL・フォント・ゲーム直下のファイルをZIPから上書きする工程はありません。

## 5. 全区分版の追加分

必要なDLCと対象の英語フォルダ・GAMがインストール済みの区分だけ、手順4を繰り返します。各JAフォルダは**DEFAULT→その区分の英語アセット→ZIPの同名JAアセット**の優先順です。本編の英語アセットを全DLCのコピー元に使わないでください。

| 区分 | 英語アセットのコピー元 | 新規JAアセット | ZIPから追加するGAM |
|---|---|---|---|
| Oaxaca | `Assets/BRIGAND - OAXACA` | `Assets/BRIGAND - OAXACA (JA)` | `Stories/BRIGAND - OAXACA (JA).gam` |
| Panama | `Assets/BRIGAND - PANAMA` | `Assets/BRIGAND - PANAMA (JA)` | `Stories/BRIGAND - PANAMA (JA).gam` |
| Nightmare | `Assets/BRIGAND - NIGHTMARE` | `Assets/BRIGAND - NIGHTMARE (JA)` | `Stories/BRIGAND - NIGHTMARE (JA).gam` |
| Battles | `Assets/BRIGAND - BATTLES` | `Assets/BRIGAND - BATTLES (JA)` | `Stories/BRIGAND - BATTLES (JA).gam` |
| Fortress | `Assets/BRIGAND - FORTRESS` | `Assets/BRIGAND - FORTRESS (JA)` | `Stories/BRIGAND - FORTRESS (JA).gam` |
| Squirrel | `Assets/BRIGAND - SQUIRREL` | `Assets/BRIGAND - SQUIRREL (JA)` | `Stories/BRIGAND - SQUIRREL (JA).gam` |
| Panzy | `Assets/BRIGAND - PANZY` | `Assets/BRIGAND - PANZY (JA)` | `Stories/BRIGAND - PANZY (JA).gam` |
| Mod Tutor | `Assets/MOD TUTOR` | `Assets/MOD TUTOR (JA)` | `Stories/MOD TUTOR (JA).gam` |

元の対象ファイルがない場合は、その区分を導入しないでください。本編だけの方は本編専用ZIPで完結します。追加データの正確な一覧はZIPの`manifest.json`、ハッシュ一覧は`SHA256SUMS.txt`です。元の正規アセットをコピーした分はZIP一覧には載りません。

## 6. 日本語とフォントを指定

ゲームとランチャーを終了した状態で、ゲーム直下の**既存**`Settings.ini`をメモ帳で開きます。`Settings.ini.txt`という別ファイルを作らないでください。該当する3行の値だけを変更します。

変更前の例：

```ini
Lang=None
FontType=arial bold
FontType2=arial bold
```

変更後（動作確認した値）：

```ini
Lang=japanese
FontType=MS Gothic
FontType2=MS Gothic
```

- 同じキーを2回書かないでください。`Lang=JA`にはしません。
- `FontType`と`FontType2`の**両方**が必要です。確認済み構成では`FontPlug=hud`、`FontSize=mid`、`FontSize2=mid`を使用しました。これらが既に同じなら変更しません。ほかの解像度・フォント・サイズの組合せは未保証です。
- MS GothicをMODから入れる手順はありません。Windows側にそのフォントがない場合は、同じ構成での表示は確認できません。フォントの用意はWindowsの公式機能に従い、出所不明なフォントを同梱・導入しないでください。
- 画面や操作感・実績・難易度など、ほかのINI値は変更しないでください。
- 保存して閉じます。ランチャーを開いたまま編集すると、設定が上書きされる場合があります。

## 7. 日本語起動を確認

Steamから通常の公式ランチャーを開き、`Language: Japanese`を確認します。今回の構成では0キーの言語循環にJapaneseが出ず、INIの直接指定で認識されました。日本語表示を確認したら0キーは押さず、そのままにします。**Enterは保存とゲーム起動**です。

通常の英語名のストーリー（例：`BRIGAND - OAXACA`）を選びます。言語設定に応じて対応JAデータが自動的に選ばれ、JAストーリー自体は通常一覧から隠れます。まずニューゲームで文字・会話・選択肢を確認し、新規スロットにだけ保存してください。

不具合・セキュリティ検出時は中止し、[KNOWN_ISSUES.md](KNOWN_ISSUES.md)の報告項目を記録します。セキュリティ機能を切って続行しないでください。
