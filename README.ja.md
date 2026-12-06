# agent-capabilities

[English](README.md) | [日本語](README.ja.md)

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/yuru-sha/agent-capabilities)

AI コーディングエージェント向けに、再利用可能な Skills、専門セレクタ、Profiles、ワークフロー機能を提供します。

このリポジトリの Skills、セレクタ、Profiles は、AI コーディングエージェント向けに再利用可能な機能を提供し、必要に応じて個別に選択・合成できます。一部の機能は OMP や pstack との任意の連携を説明します。その場合の pstack は [negoro26/pstack-omp](https://github.com/negoro26/pstack-omp/) を指します。

## 内容

- 言語、データベース、OpenAPI、アーキテクチャ、横断機能、インフラ、フロントエンド、外部サービス統合向けのエンジニアリング Skills 43 個
- GitHub 操作 Skills 14 個。PR の作成・独立レビュー、Issue の要件整理・分割・作成、Copilot review、レビュースレッドへの返信、GitHub release、security alert、ブランチ保護、マージ後の cleanup、Orca Automation のロック復旧を扱います。
- Issue を ORCA から OMP に自動で引き渡す Automation と、PR stack の Babysit → Shipping を手動実行する Automation Prompt 2 個
- 薄い専門セレクタ 2 個: `database-reviewer`、`infrastructure-reviewer`
- 言語、データベース、アーキテクチャ、Terraform、フロントエンド、外部サービス統合、外部 Skills / platform、横断機能、GitHub ワークフロー向けの組み合わせ可能な Profiles 41 個
- `.agents/skills/verify-agent-capabilities/` 配下のローカル検証 Skill 1 個

機能は [`software-engineering` pack](packs/README.md) と `operations/github` pack に分類されています。各プロジェクトでは Profiles を使って pack の機能を組み合わせます。

## Profiles の構成

Profiles で Skills と専門セレクタを選択できます。言語やデータベースごとの統合 Skill を作らずに、必要な機能を組み合わせられます。

```yaml
profiles:
  - go
  - sqlite
```

resolver は選択された Skills を統合し、エージェントは ID ごとに重複を取り除きます。`review-mode` は OMP の reviewer role と関連する専門 Skills、caller が指定する policy、任意の GitHub 投稿を組み合わせます。adversarial multi-model panel は、caller が明示的に求めた場合だけ pstack の `interrogate` で実行します。

Rust と SQLite を使い、リポジトリ運用ワークフローもすべて必要な場合は、次のように指定します。

```yaml
profiles:
  - rust
  - sqlite
  - workflows
```

[Profiles](profiles/README.md) と [software-engineering カタログ](docs/software-engineering.md) を参照してください。Skills が使うコマンド群と外部 CLI は[コマンドリファレンス](docs/commands.md)に記載しています。

Terraform 作業では `terraform` Profile を選択します。Terraform 固有の知識は
HashiCorp 公式 `hashicorp/agent-skills` の `terraform` bundle に委譲し、
このリポジトリでは `infrastructure-reviewer` のみを保持します。

Terraform 固有の知識と AWS / Google Cloud / Azure 固有の知識は、このリポジトリでは配布しません。

- Terraform は HashiCorp 公式の [Agent Skills](https://github.com/hashicorp/agent-skills) の `terraform` product bundle を利用します。
- AWS は公式の [Agent Toolkit for AWS](https://github.com/aws/agent-toolkit-for-aws) を利用します。Codex / Claude / Cursor 向け plugin、AWS公式 Agent Skills、AWS MCP Server が提供されています。
- Google Cloud は Google 公式の [Agent Skills](https://github.com/google/skills) を利用します。BigQuery、Cloud Storage、GKE、IAM、Cloud Run、observability などの Skills が提供されています。
- Azure は MicrosoftDocs 公式の [Azure Agent Skills](https://github.com/MicrosoftDocs/agent-skills) を利用します。Microsoft Learn を元にした 193+ Skills があり、Codex / Claude Code / Copilot / Cursor などに対応しています。

Cloud Skills は各 vendor の upstream repository から直接導入し、仕様変更や
公式評価に追従させます。このリポジトリは provider 非依存の開発知識、
プロジェクト固有 workflow、公式提供と重複しない integrations に集中します。

Convex も同じ方針です。`convex` Profile を project scope で導入すると、
Convex 公式 `get-convex/agent-skills` から Skill 一式をインストールします。

自然な日本語への推敲には `yomiyasu` Profile を選択します。`nanaism/yomiyasu` の upstream Skill を直接導入し、実装は複製しません。技術文書の構成・執筆には `tanteki`、必要に応じた最終推敲には `yomiyasu` を別工程として使い分けます。

日本語の業務・技術文書の執筆・推敲には `tanteki` Profile を選択します。
独自実装は持たず、`iwasa-kosui/tanteki` の upstream Skill を導入します。

Vercel が管理する Agent Skills には `vercel-agent-skills` Profile を使います。
`vercel-labs/agent-skills` から React / Next.js、Web Design、Writing、Deploy、
Vercel 最適化などの Skill を導入します。schema/design、auth、migration、
testing、review、optimization、operations などを公式側が継続的に保守しているため、
このリポジトリでは重複する Convex Skill を vendoring しません。

`cross-cutting` Profile には `web-security-review` が含まれます。WebアプリケーションとHTTP APIを対象に、攻撃面の棚卸し、データ・主体/権限・状態の境界追跡、根拠に基づくFinding、修正後のセキュリティ系/正常系回帰テストを言語非依存で支援します。より広いcross-engine trust boundaryは `security-review` と組み合わせます。

note.com の非公式Web APIを使うプロジェクトでは `note-com` Profile を選択します。note.com 固有のAPI調査・安全境界を導入します。実装や認可の範囲は、利用するプロジェクト側の契約に従います。

一般の X API を扱うプロジェクトでは `x-api` Profile を選択します。project scope で X の [公式 Agent Skill](https://docs.x.com/tools/skill-md) を `https://docs.x.com` から直接導入し、複製はしません。広告向けの `x-ads` とは独立しており、必要に応じて両方を合成できます。

X Ads API を扱うプロジェクトでは OAuth 2.0 のユーザー認証を使用し、`x-ads` Profile を選択します。現行仕様の freshness 確認を前提に、広告タイプからのリソース依存解決、メディア処理、ライフサイクル診断、分析・レポート取得を言語非依存で支援します。

Dropbox API を扱うプロジェクトでは `dropbox` Profile を選択します。OAuth、ファイル/フォルダー、ストリーミングと upload session、cursor ベースの差分追跡、共有、namespace/team space、retry と並列 write 制御を現行仕様の確認付きで言語非依存に支援します。

YouTube API を扱うプロジェクトでは `youtube` Profile を選択します。Data API v3、動画アップロード、Analytics、Reporting、Live Streaming、認証/チャンネル識別、quota、バッチ処理、retry/error handling を現行仕様の確認付きで言語非依存に支援します。

Meta 広告を扱うプロジェクトでは `meta-marketing` Profile を選択します。Graph / Marketing API のバージョン確認、Ad Account / Campaign / Ad Set / Ad、クリエイティブとメディア、Audience / conversion / catalog、Ads Insights、batch、rate limit、曖昧な write の再照合を現行仕様の確認付きで言語非依存に支援します。

TikTok API for Business を扱うプロジェクトでは `tiktok-business` Profile を選択します。Marketing API、Business Center、Accounts API、Events API、Manual / Upgraded Smart+、クリエイティブ/Spark Ads、Audience / catalog、webhook、同期/非同期レポートを現行仕様の確認付きで言語非依存に支援します。

Google Ads API を扱うプロジェクトでは `google-ads` Profile を選択します。OAuth / developer token とアカウント階層、GAQL の検索・レポート、resource mutation、partial failure、BatchJobService、quota、構造化エラー、曖昧な write の再照合を現行仕様の確認付きで言語非依存に支援します。

LINEヤフー広告の入稿・レポート運用を扱うプロジェクトでは `line-yahoo-ads` Profile を選択します。検索広告、ディスプレイ広告（運用型）、ディスプレイ広告（予約型）の商品境界、審査・配信開始前チェック、バルク操作、再現可能なパフォーマンスレポート取得を現行仕様の確認付きで支援します。

組み込み C/C++ は `embedded-cpp`、ESP-IDF 開発では `embedded-cpp` と `esp-idf` を組み合わせます。toolchain、FreeRTOS、partition、OTA、検証と実機安全性を公式ドキュメントに基づいて扱います。

Dart アプリには `dart`、Flutter モバイルアプリには `dart` と `flutter` を組み合わせます。言語の型・非同期・テストと、Widget・ネイティブ連携・アクセシビリティ・リリースを分離しています。

IoT 通信は必要に応じて `ble`、`esp-now`、`device-websocket` Profile を組み合わせます。各 Skill が状態遷移・認証・再接続・障害試験を通信方式別に扱います。

組み込み UI・周辺機器・駆動系には必要に応じて `lvgl`、`embedded-peripherals`、`embedded-motion` Profile を組み合わせます。LVGLの描画/スレッド、HALとバス、サーボの安全制御をそれぞれ独立させています。

組み込み音声 AI には `voice-ai` Profile を使用します。録音・VAD・音声認識・LLM・音声合成・割り込み・プライバシー・性能検証を扱い、XiaoZhi 固有仕様はバージョン確認を前提に必要時だけ参照します。

## Profile のインストール

このリポジトリの checkout にあるインストーラーを実行します。

```sh
/path/to/agent-capabilities/scripts/install-profile rust sqlite workflows \
  --agent codex --scope project
```

`--agent` は `gh skill install` に渡すホスト名です。`omp` を指定した場合は、同コマンドが `omp` を受け付けないため `universal` に読み替えます。`--scope` は `project` または `user` を指定します。OMP Agent 定義は Skill とは別に、project scope では `.omp/agents/`、user scope では `~/.omp/agent/agents/` にコピーされます。

デフォルトでは Skill を `yuru-sha/agent-capabilities` からインストールします。開発中の checkout からインストールする場合は `--from-local` を追加します。Profile metadata はどちらの場合もこの checkout から読み込みます。

別の場所から project scope で実行する場合は `--target /path/to/project` を指定します。既存の OMP Agent 定義と内容が同じなら変更しません。内容が異なるファイルがある場合は上書きせずエラーにします。従来の link/copy 方式が作成したファイルや manifest は変更しません。手動で削除する場合は、先に内容を確認してください。


## ローカル検証 Skill

`.agents/skills/verify-agent-capabilities/SKILL.md` はこのインストーラー向けのローカル検証 Skill です。Profile 経由では配布しないため、利用プロジェクトのワークフローから参照しないでください。

## GitHub運用

Issue Form と既定の Pull Request テンプレートは `yuru-sha/.github` の共通設定を利用します。`orca:*` を含む共通ラベルは `yuru-sha/project-template` から同期します。

エージェントによる GitHub Release 操作は `packs/operations/github/skills/github-release/SKILL.md` を唯一の実行手順とし、Release Notes のカテゴリは `.github/release.yml` で管理します。
