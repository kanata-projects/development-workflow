# development-workflow

個人・チームのソフトウェア／AI／ロボット開発に再利用する**開発手順の共通原則とテンプレート**。v0.2.2（2026-12-10、試験運用版）。参考事例は [回答します](https://github.com/kanata-projects/kaitousimasu) と [MailFV](https://github.com/kanata-projects/message-app) です。プロジェクト固有の運用や技術設定を無条件でコピーしません。

Git運用の標準は **個人開発＝mainのみ（ブランチ作成・PRなし）、複数人開発＝作業ブランチとPR**。既存の保護・公開承認ルールや明示された例外は優先する。詳細は [共通原則](docs/PRINCIPLES.md#git運用の標準)。

## 開発方式を選ぶ

このリポジトリには、目的に応じた**2つの並行する開発方式**があります。

| 方式 | 主な実装担当 | AIの役割 | 適した用途 |
|---|---|---|---|
| [AI実装委任型（既存）](docs/DEVELOPMENT_WORKFLOW.md) | 本人または明示委任されたCodex | 調査・設計相談・実装・検証・レビュー | 効率よく開発を進めたいとき |
| [人間主導・AI補佐型（新規）](docs/HUMAN_LED_WORKFLOW.md) | **本人** | 調査補助・考え方の説明・設計評価・コードレビュー | 自分の実装力を高めながら製品を作りたいとき |

人間主導方式には **第1段階：AI指導型／第2段階：共同思考型／第3段階：自立開発型** があり、本人が実装・検証を続けながら思考・設計の主担当を段階的に移します。詳しくは [人間主導方式](docs/HUMAN_LED_WORKFLOW.md)。採用段階は各プロジェクトで指定し、分野ごとに変更できます。

人間主導方式では **開発／学習／レビューの3つの会話モード**を意図に応じて切り替えられます。学習中に開発位置を見失わないため、進捗は各プロジェクトのIssueを正本とし、復帰時に再確認します。詳しくは [学習・開発・レビューモード](docs/LEARNING_WORKFLOW.md)。

既存方式はそのまま維持します。どちらを採用するかは**各プロジェクトのAGENTS.mdに明記**し、作業ごとに例外的なAI実装委任も可能です。共通リポジトリに方式を追加しただけでは、既存プロジェクトの設定は切り替わりません。安全・承認・品質の共通原則は両方式に適用します。

## 使い方
1. [原則](docs/PRINCIPLES.md) と [標準フロー](docs/DEVELOPMENT_WORKFLOW.md) を読む。
2. [導入ガイド](docs/ADOPTION.md) に従い、自分のリポジトリに [AGENTS テンプレート](templates/AGENTS.md) と [実行手順テンプレート](templates/AI_WORKFLOW.md) をコピーして、**固有部分を編集**する。
3. 必要に応じ、[Issueテンプレート](templates/ISSUE_TEMPLATE.yml) を `.github/ISSUE_TEMPLATE/task.yml` として配置する。Issue・実装・検証・配備・実績の記録をプロジェクト内で運用する。
4. 改善が生じたら [継続改善ルール](docs/IMPROVEMENT.md) に従って共通化を検討する。

## 役割別の正本
| 目的 | 正本 |
|---|---|
| プロジェクト共通の考え方 | [PRINCIPLES](docs/PRINCIPLES.md) |
| 開発計画・技術選定・具体的な流れ | [DEVELOPMENT_WORKFLOW](docs/DEVELOPMENT_WORKFLOW.md) |
| AI分担・次作業の説明・外部連携 | [AI_COLLABORATION](docs/AI_COLLABORATION.md) |
| Issue管理 | [ISSUE_MANAGEMENT](docs/ISSUE_MANAGEMENT.md) |
| 人間主導の学習・開発・レビュー切替 | [LEARNING_WORKFLOW](docs/LEARNING_WORKFLOW.md) |
| 検証 | [TESTING](docs/TESTING.md) |
| 配備・公開・復旧 | [RELEASE](docs/RELEASE.md) |
| 安全 | [SECURITY](docs/SECURITY.md) |
| テンプレート導入 | [ADOPTION](docs/ADOPTION.md) |
| 変更提案と取り込み | [IMPROVEMENT](docs/IMPROVEMENT.md) |

**必須の不変原則**（秘密・データ保護、承認境界、虚偽報告の禁止）と、**各プロジェクトで選ぶ運用手段**（Issue、CI、PR、検証環境、AI利用）の区別は [原則](docs/PRINCIPLES.md) に記す。

このリポジトリは**テンプレート・原則の正本**。各プロジェクトの最新仕様・承認・実施結果・環境状態の正本ではない。各プロジェクト内の `AGENTS.md` と `docs/AI_WORKFLOW.md` は、そのプロジェクトの実行ルールとして独立して維持する。

## 初期事例と移行
- [回答しますから抽出した判断](examples/kaitousimasu.md)
- 次の検証対象：岡大AIStudio `circle-website`（実際のリポジトリ存在・内容は導入前に確認）。
- **現時点で本リポジトリの作成だけでは、他のリポジトリの手順は変更されない。**

履歴：[CHANGELOG](CHANGELOG.md)。ライセンス未設定のため、第三者向け再配布・利用条件は別途決定する。
