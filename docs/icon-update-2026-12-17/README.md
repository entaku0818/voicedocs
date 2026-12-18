# シンプル文字起こし アイコン更新 — 2026-12-17

## 最終採用 — 2026-12-18

ユーザー選択により、以下の顔なしB案を採用。下記の青い波形案は検討履歴であり、現行資産は黄色の紙アイコン。

![採用した顔なしB案](cute/B-no-face.png)

- 採用元: `cute/B-no-face.png`（1254×1254、不透明）。デザイン変更・再生成なし。
- 反映先: `voicedocs/Assets.xcassets/AppIcon.appiconset/icon.png`。sipsで1024×1024へ縮小、不透明（hasAlpha: no）を確認。
- 縮小後も顔がなく、黄色背景・白い紙・太い輪郭・折れた角・上部2本の線・配置と余白が保たれていることを目視確認。
- `Contents.json`のuniversal / iOS / 1024x1024 / icon.png参照、Debug・Releaseの`ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon`を確認。
- fetch後のmainとorigin/main一致を確認して着手。既存の未追跡`alternatives/`、`soft/`、cute内の未採用候補、`docs/ios-idle-lock-2026-12-06.md`を保全し、対象外とした。
- 今回は画像資産のみの変更。前回の111成功・5スキップ・0失敗を参考に、ユーザー指示どおり全面テストは再実行せず、資産確認とSimulatorビルドで検証。
- ビルド結果: iPhone 17 Pro / iOS 26.5 / arm64、`-skipMacroValidation CODE_SIGNING_ALLOWED=NO build`で **BUILD SUCCEEDED**、終了コード0。既存コードの警告は残るが、アイコン資産のエラーなし。ログ: `/tmp/voicedocs-icon-adopted-build.log`。
- `git diff --check`: 成功。
- 実機ホーム画面・OSのダーク/色合い調整・App Store表示は未確認。審査提出・公開なし。

## 初回案（検討履歴）

音声から文字への変換を「波形 → 文字の行」で表現。濃い青と白の高コントラスト、太い丸端の形で、小さい表示でも判別しやすくした。

## 比較

![旧・新アイコンと小サイズ比較](comparison.png)

- 左: [変更前](before.png)、右: [変更後](after.png)
- 下段: 60 / 40 / 32 の表示サイズ比較（プレビューPNGはRetina倍率）。OSの角丸マスク適用前。
- アプリ資産: `voicedocs/Assets.xcassets/AppIcon.appiconset/icon.png`
- 既存のContents.jsonとDebug/ReleaseのAppIcon参照を継続利用。

## 制作

imagegenスキルのbuilt-in `image_gen`で生成。生成物をsipsで1024×1024に縮小。プレビューはAppKitで配置した。

最終生成プロンプト:

```text
Use case: logo-brand
Asset type: final iOS app icon, 1024x1024 square full bleed, opaque.
Primary request: A simple refined icon for a Japanese speech-to-text app. Make conversion from sound to written text legible at tiny sizes.
Subject: one bold white unified mark: a compact waveform of three rounded vertical bars on the left transitions through a small rightward arrow into three rounded horizontal text strokes on the right. Balanced single central composition, generous safe margins, strong silhouette.
Style: pristine flat vector-like geometry, professional minimalist productivity app.
Scene/backdrop: solid deep indigo blue full canvas, subtle tonal depth allowed.
Constraints: no words, no letters, no microphone, no document outline, no extra ornament, no border, no outer rounded square or transparent corners, no mockup, no shadow, no watermark. White symbol must remain clear at 32 pixels.
```

## 検証

- PNG: 1024×1024、アルファなし（sipsで確認）。
- 旧・新と60/40/32表示を目視確認。波形、矢印、文字の行を識別可能。
- mainとorigin/mainはfetch後に一致していることを確認して着手。
- 既存の無関係な未追跡ファイル `docs/ios-idle-lock-2026-12-06.md` は変更・コミット対象から除外。
- 指定のiPhone 17 / iOS 26.1が未インストールのため、既存のiPhone 17 Pro / iOS 26.5を代替対象とした。
- `git diff --check`: 成功。アプリ資産とafter.pngのSHA-256一致。
- `xcodebuild ... build test`: **BUILD SUCCEEDED / TEST SUCCEEDED**、終了コード0。
- [xcresult集計](test-summary.json): 116件中111成功、5スキップ、0失敗。パラメータ展開等を含むデバイス別集計は118成功。iPhone 17 Pro / iOS 26.5 / arm64。
- 既存コードのactor isolation・未使用変数・Optional.none・非推奨API警告、およびXcodeのOSビルド番号・デバッガー診断が出力されたが最終結果は成功。

実行コマンド（最初のarch重複指定エラーを修正した最終形）:

```sh
xcodebuild -workspace voicedocs.xcodeproj/project.xcworkspace \
  -scheme voicedocs -configuration Debug \
  -destination 'platform=iOS Simulator,id=73F587F5-0305-460B-8014-4718944DE336' \
  -skipMacroValidation CODE_SIGNING_ALLOWED=NO build test
```

ローカル詳細ログ: `/tmp/voicedocs-icon-validation.log`。

## 未確認・対象外

実機ホーム画面、OSのダーク/色合い調整表示、App Storeでの表示は未確認。審査提出・公開は実施しない。
