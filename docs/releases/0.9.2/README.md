# 0.9.2 — アプリアイコン更新

ユーザー承認: 0.9.2、リリース内容「アプリアイコンを更新しました」、審査承認後に自動公開。

App Store Connectで0.9.1がREADY_FOR_SALEであることを確認し、0.9.2へ更新。

- 採用アイコン: `docs/icon-update-2026-12-17/transcription/C.png`
- アプリ資産: `voicedocs/Assets.xcassets/AppIcon.appiconset/icon.png`（1024×1024、アルファなし）
- 日本語・英語のリリースノートを更新。
- テスト: TEST SUCCEEDED、111成功、5スキップ、0失敗。[集計](test-summary.json)
- `git diff --check` 成功。
- 未採用案と無関係な `docs/ios-idle-lock-2026-12-06.md` は保全し、コミットに含めない。
- 実機ホーム画面とダーク/色合い調整表示は未確認。

## 提出状況

- ARCHIVE SUCCEEDED / EXPORT SUCCEEDED。署名済み0.9.2 (1)。
- App Store Connectへのアップロード成功。ビルド処理も完了。
- 実装コミット: `58ed76e`（origin/mainへpush済み）。
- アーカイブ: `/tmp/voicedocs-0.9.2.xcarchive`、IPA: `/tmp/voicedocs-0.9.2-export/voicedocs.ipa`。

- 審査提出成功。API再確認: **WAITING_FOR_REVIEW**、**AFTER_APPROVAL**。[状態](app-store-state.json)
- 公開はまだ。審査承認後に自動公開される設定。
- 提出時、年齢区分の新しい必須項目 `socialMedia` 未設定で拒否されたため、SNS機能がないことをコードで確認し `false` を設定して再提出。その他の年齢区分は変更していない。
- Apple仕様: https://developer.apple.com/documentation/appstoreconnectapi/ageratingdeclarationupdaterequest/data-data.dictionary/attributes-data.dictionary
- ローカルログ: `/tmp/voicedocs-0.9.2-archive.log`、`/tmp/voicedocs-0.9.2-export.log`、`/tmp/voicedocs-0.9.2-upload.log`、`/tmp/voicedocs-0.9.2-submit-retry.log`。
