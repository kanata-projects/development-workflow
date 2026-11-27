# 事例：回答しますからの抽出（2026-11-22）

参照元：非公開リポジトリ [kanata-projects/kaitousimasu](https://github.com/kanata-projects/kaitousimasu)。本事例はその時点の文書から抽出した設計上の教訓で、最新の運用実績を保証しない。

| 回答しますでの実践 | 汎用化した原則 | 固有として移植しないもの |
|---|---|---|
| AGENTS.md = 短いAI開始ルール、docs/AI_WORKFLOW.md = 詳細手順 | 指示の正本を絞る | 特定リポジトリのパス・ユーザー設定 |
| Issueをゴール単位で管理し、実績を現行欄に反映 | 作業・判断・完了の一元化 | 多軸ラベルや番号体系の完全コピー |
| 本人/ChatGPT/Codexを区別 | 責任者・補助AI・実装担当の境界 | 特定のAIサービスの利用強制 |
| PASS/FAIL/NOT RUN、CI/Alpha/Productionを区別 | 検証した事実だけを記録 | CIのテスト数や環境の古い値 |
| 本番Promote、DB変更・削除は別承認 | 重要変更の承認と復旧を明文化 | Vercel/Supabase固有の操作 |
| mainのみ／PRなし | 個人開発はmainのみを標準化（v0.1.4） | チーム開発へのmain直更新の強制 |
| 既存の各種テストとGitHub Actions | 変更に応じた品質ゲート | Next.js・Supabase専用テスト |

主要参照：`AGENTS.md`、`docs/AI_WORKFLOW.md`、`docs/CODEX_PROMPT_TEMPLATE.md`、`docs/DOCS_INDEX.md`、`.github/ISSUE_TEMPLATE/task.yml`、`docs/PRODUCTION.md`。

初回移行の注意：本共通リポジトリの新設は、回答します側の既存承認や本番設定の更新を意味しない。

## 2026-11-27の振り返りからの追加教訓
[開発総括・反省](https://github.com/kanata-projects/kaitousimasu/blob/main/docs/research/2026-11-27-project-retrospective.md)（参照権限が必要）。需要確認前の機能拡張、重複管理、細分化した承認を反省。現行手順の一括実行・保留判定・正本管理を維持し、最小限の製品を安全に検証する計画と目的起点の優先順位を汎用の推奨事項として追加。特定サービスの設定、評価点、過去の実績は共通ルールにしない。
