# 採用案 C

ユーザーがC（音声＋文字の行を収めた緑の吹き出し）を選択。

![採用案](C.png)

- 候補元画像: `C.png`（built-in image_genで生成）
- 反映先: `voicedocs/Assets.xcassets/AppIcon.appiconset/icon.png`
- sipsで1024×1024へ縮小、アルファなしを確認。
- `git diff --check` 成功。
- 実機ホーム画面とダーク/色合い調整表示は未確認。
- コミット・push・審査提出・公開は未実施。
- ビルド: **BUILD SUCCEEDED**（Debug、generic/platform=iOS Simulator、-skipMacroValidation、CODE_SIGNING_ALLOWED=NO）。ログ: `/tmp/voicedocs-icon-c-build.log`。画像変更のみでコミットしないため今回テストは未実行。
