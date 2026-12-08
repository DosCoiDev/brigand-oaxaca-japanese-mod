# 既知の制約・トラブルシューティング / Known limitations

## 確認済みの範囲 / Verified scope

- 全8区分のBSL/GAMについて静的検証済み。日本語での起動・プレイは導入者により確認済み。
- **全編の実機検証、すべての分岐・DLC・長時間安定性・既存セーブ互換性は未確認。** 静的検証と実際のゲームプレイ確認を同一視しません。
- ローカルAI翻訳を主体にしたbeta版。意味・口調・用語・表記に誤りや揺れが残る可能性があります。市門/城門などの既存の表記差もあります。全件の手動校正済みではありません。
- 18.9B / Steam Build 27019873以外、Linux/Proton、MS Gothic以外のフォント、任意のフォントサイズ・解像度、他MOD全般との互換性は保証しません。

Static checks cover all eight sections, and Japanese startup/gameplay have been reported working. This is **not** complete playthrough testing of every branch/DLC, a long-term stability guarantee, or a guarantee of existing-save compatibility. AI translation may still contain meaning/style/terminology errors. Other game builds, storefronts, operating systems and arbitrary display/mod configurations are unverified.

## 日本語が選べない / Japanese is missing from the launcher

今回のランチャーでは0キーの循環にJapaneseが出ませんでした。ゲームとランチャーを閉じ、ゲーム直下の`Settings.ini`で既存の`Lang`行を`Lang=japanese`にしてください。`Lang=JA`ではありません。起動し直して`Language: Japanese`を確認し、0キーで切り替え直さないでください。

Close launcher/game and set `Lang=japanese` directly in the real game-root `Settings.ini`. Do not use `Lang=JA`, duplicate the key, or edit a different installation's file. Check for `Language: Japanese` on reopening and do not cycle with 0 again.

## 英語のまま / Still English

JAフォルダ・JA.gamが**実際のSteamインストール先**にあるか、二重フォルダになっていないかを確認します。JA名の空白と`(JA)`を維持してください。通常のストーリー名を選ぶとJAデータが自動ロードされます。過去の別版・別フォルダの設定を編集していないかも確認してください。エンジンやランチャー本体の一部表示は英語のままの場合があります。

Check the actual Steam game root, correct `(JA)` names and absence of nested folders. Choose the ordinary story name; the JA version is selected by language. Some launcher/engine text may remain English; this mod does not patch the executable.

## 文字化け・豆腐・見切れ / Garbled or clipped text

`FontType=MS Gothic`と`FontType2=MS Gothic`の両方を確認します。ゲームは`ms gothic`と小文字で保存する場合があります。確認済み構成の`FontPlug=hud`、`FontSize=mid`、`FontSize2=mid`も参照してください。MS Gothic自体は同梱していません。BSL/GAMをメモ帳等でUTF-8へ一括変換しないでください。配布データはゲーム用CP932です。

画面切れがあれば、区分・場面・フォント/サイズ・解像度と関連文章を報告してください。改行・ページ制限は静的検証済みですが、全表示環境で実機確認したわけではありません。

Check both MS Gothic font entries and the documented HUD/mid-size setup. Preserve the supplied CP932 encoding; do not bulk-convert scripts/story files to UTF-8. Report the section, scene, font settings, resolution and text if clipping remains. Static layout validation does not cover every runtime/display configuration.

## 画像や音がない・ロードに失敗 / Missing resources or load failure

ZIPには正規ゲームの画像・音声・モデルがありません。導入手順のDEFAULT→対象英語アセット→翻訳データの順でJAコピーを作成したか確認します。別のDLCのアセットを流用しないでください。未所有・未インストールの区分は利用できません。

The ZIP is data-only. Recheck that the JA asset copy was constructed from local DEFAULT, the matching installed English section and then the translation overlay. Do not substitute a different DLC's assets or attempt to use content you do not own/have installed.

## 他MODとの併用 / Other mods

バラクラバMOD→日本語化MODの順です。日本語化後に原本アセットを変えても、作成済みJAコピーへ自動反映されません。再構成する場合はJA版とセーブを退避し、対応する導入手順をやり直してください。BSL/GAMを変更する他MODとは、順序だけで解消しない競合があり得ます。

Install Balaclava before this translation. Later changes to original assets are not automatically reflected in an existing JA copy. Rebuild a backed-up JA copy using the installation guide if needed. Load order alone does not guarantee compatibility with script/story mods.

## クラッシュ・セキュリティ検出 / Crashes and security detections

開発中の実機試験でWindows Defenderの`Behavior:Win32/SuspLummaInj.A`検出がありました。原因は未確定であり、**誤検知とは断定していません**。公開パッケージにEXE/DLLがないことも、安全性を無条件で保証する根拠にはしません。

異常や新規検出があればプレイを中止し、発生時刻・操作・対象ファイル名・検出名を記録してください。セキュリティ機能の無効化・除外追加・強制復元・別EXEへの切替で回避する案内はしません。再起動と同じ試験を無限に繰り返さないでください。

A `Behavior:Win32/SuspLummaInj.A` Defender detection occurred during development runtime testing. **The cause remains undetermined; it is not declared a false positive.** Data-only packaging is not an unconditional security guarantee. Stop on a detection/crash, preserve the time, steps, filename and detection name, and follow normal security remediation. Do not disable protection, add exclusions, force restoration or switch executables to bypass a detection. Do not repeatedly relaunch indefinitely.

## 報告 / Reporting

[GitHub Issues](https://github.com/DosCoiDev/brigand-oaxaca-japanese-mod/issues)に、次を記載してください。

1. MODの版・ZIP種別、ゲーム版/Steam build。
2. ストーリー区分、場所、話者または表示項目、再現手順。
3. 問題の原文・日本語表示、期待した意味/挙動。
4. フォント・文字サイズ・解像度、併用MODと導入順。
5. 発生時刻、クラッシュ/検出があればその名称。必要な画面は個人情報を隠して添付。

**APIキー、トークン、個人情報、絶対ユーザーパス、セーブ全体、内部作業ログは公開しないでください。**

Report the mod/ZIP version, game build, story/location, reproduction steps, relevant text, display settings and other mods/load order. Include sanitized screenshots and detection names when relevant. Never post keys/tokens, personal information, absolute user paths, complete saves or private work logs.
