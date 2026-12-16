# Software Engineering Capability Pack

Go、TypeScript、Python 3、Rust、Dart、Embedded C/C++、PostgreSQL、MySQL、SQLite、Redis、BullMQ、OpenAPI、フロントエンド、外部サービス統合向けの専門 Skills を配布します。Terraform / AWS / Google Cloud / Azure 固有知識は各 vendor の公式 Agent Skills を利用します。

このリポジトリは、言語・データベース・API・インフラなどの専門知識と、GitHub 操作の Skills を提供します。各 Skill は必要に応じて個別に選択・合成でき、特定の実行環境や汎用開発ワークフローを前提としません。OMP／pstack-omp との連携は、対応する機能を使う場合に限ります。

## 構成

| 分類 | 内訳 | 数 |
|---|---|---:|
| Language | Go、TypeScript、Python 3、Rust、Dart、Embedded C/C++ | 6 |
| Database | PostgreSQL、MySQL、SQLite | 3 |
| Architecture | Multi-tenant SaaS | 1 |
| OpenAPI | 契約設計、lint、生成、互換性、テスト | 1 |
| Cross-cutting | security-review、web-security-review、operational-quality、zero-downtime-migration、technical-authoring | 5 |
| Infrastructure | — | 0 |
| Embedded | ESP-IDF、LVGL、Peripheral HAL、Motion、Voice AI | 5 |
| IoT protocols | BLE、ESP-NOW、Device WebSocket | 3 |
| Frontend | Web品質、ブラウザーテスト、フォーム、各フレームワーク、Flutter | 8 |
| Data systems | Redis | 1 |
| Messaging | BullMQ | 1 |
| Integrations | note.com 非公式API、X Ads API、Dropbox API、YouTube API、Meta Marketing API、SmartNews Marketing API、TikTok API for Business、LINE Yahoo Ads、Google Ads API | 9 |
| **合計** | **専門 Skill** | **43** |

このほか GitHub 操作 Skill が13個あります。Draft/Ready PR、独立 PR review、Issue の要件整理・分割・作成、Copilot review、レビュースレッドへの返信、GitHub release、security alert、マージ後の cleanup、Orca Automation lock recovery を扱います。

### Dart and Flutter

`dart` owns sound null safety, language/async/isolate semantics, serialization, dependencies, and pure Dart testing. `frontend-flutter` owns widgets, lifecycle, accessible rendering, native platform integration/permissions, app test layers, and Android/iOS signing and CI. Select both `dart` and `flutter` Profiles for mobile Flutter projects. Keep native plugin/platform-specific requirements verified against current official documentation; do not apply browser DOM rules to Flutter.

### Embedded development

`embedded-cpp` covers target-aware C/C++ language/ABI, ISR-safe ownership, bounded resources, hardware safety and layered tests. `esp-idf` owns Espressif toolchain/CMake/Kconfig/components, FreeRTOS specifics, NVS/partition/OTA and flashing diagnostics. Compose both for ESP-IDF firmware, with the repository-pinned version and board revision. Embedded UI, peripheral buses and motion safety are covered by opt-in dedicated Skills.

### Embedded UI, hardware and motion

`lvgl` owns LVGL-specific task/lock lifecycle, display/touch and DMA rendering. `embedded-peripherals` owns language-independent bus/HAL, sensors, camera and audio integration. `embedded-motion` owns calibrated actuator limits, command validation, safe-stop behavior and HIL. Compose with `esp-idf` and `embedded-cpp` for actual SoC/toolchain APIs; none repeats web frontend guidance.

### Embedded voice AI

`voice-ai` owns device-side conversational audio pipeline design (capture/VAD/wake-word/ASR/LLM/TTS/playback), barge-in/session lifecycle, bounded audio queues, privacy/consent, real-time testing and observability. XiaoZhi details are in a conditional reference and must be revalidated against an exact upstream revision/license and target server. Compose with `embedded-peripherals`, `esp-idf` and `device-websocket` for hardware and transport-specific implementation.

### IoT protocols

`ble` handles BLE discovery, GATT, permissions, MTU, pairing versus app-level trust and lifecycle. `esp-now` handles peer/channel coexistence, bounded framing, ACK/dedup and secure device control. `device-websocket` handles authenticated sessions, per-device ACLs, heartbeat, backpressure, reconnect reconciliation and cross-layer fault injection. Compose with language/platform Skills; do not duplicate generic networking or OpenAPI.

### Generic data and messaging

`redis` owns provider-neutral Redis data structures, atomicity, memory,
persistence, availability, observability, and security.

`bullmq` owns BullMQ queue/worker semantics. Compose it with `redis` when
Redis topology or persistence is also in scope.

### Multi-tenant SaaS architecture

`multi-tenant-saas` owns provider-neutral tenant semantics, resource-by-resource
isolation decisions, trusted context propagation into asynchronous work,
PostgreSQL RLS design considerations, cache isolation, lifecycle, and automated
cross-tenant testing. Its decision workflow is based on
[`magnus919/agent-skills`](https://github.com/magnus919/agent-skills/tree/main/multi-tenant-saas-architecture)
and uses the [AWS Well-Architected SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/)
as design rationale, not as an AWS implementation requirement. Compose it with
the project's database, language, Redis, and messaging Profiles for concrete
implementation details.


### External cloud skills

AWS, Google Cloud, and Azure service knowledge is intentionally delegated to official
vendor-maintained Agent Skills:

- AWS: https://github.com/aws/agent-toolkit-for-aws
- Google Cloud: https://github.com/google/skills
- Azure: https://github.com/MicrosoftDocs/agent-skills

Do not reimplement provider service guidance in this pack unless a project has a
genuinely repository-specific workflow that is not owned by the official
upstream Skills. Terraform guidance is delegated to HashiCorp's official Agent Skills; the local `terraform` Profile keeps only the infrastructure reviewer selector and external dependency metadata.

### External Skills and platforms

PostgreSQL schema design and migration guidance is also available from the
upstream `davila7/claude-code-templates` `database-architect` Skill. The
`postgresql` Profile installs it as an external Skill alongside the local
engine-specific guidance; its broad database-architecture coverage complements
the repository's PostgreSQL-specific review contracts.

Convex-specific coding guidance is delegated to the official
`get-convex/agent-skills` repository. The `convex` Profile declares that external
dependency without increasing the bundled Skill count. Project-scope Profile
installation installs the upstream collection in the consumer project so Convex schema/design, auth, migrations,
testing, review, optimization, deployment safety, and operational guidance stay
vendor-maintained.

Japanese business and technical writing guidance is delegated to
`iwasa-kosui/tanteki`. The `tanteki` Profile installs the upstream Skill and
does not increase the bundled Skill count.

Vercel-maintained coding guidance is delegated to `vercel-labs/agent-skills`.
The `vercel-agent-skills` Profile installs those upstream Skills and does not
increase the bundled Skill count.

External Skill installation uses the `skills` CLI maintained in
`vercel-labs/skills` for structured project-scope dependencies.

### Integrations

`note-com-unofficial-api` records observed note.com REST v1/v2/v3 and GraphQL
behavior, including authentication, article/search/creator/archive/hashtag
reads, and write-safety caveats. Its endpoint catalog is based on the linked
third-party survey and must be revalidated before implementation. Consider
note's official API or note pro MCP when they support the intended use. This
Skill does not add runtime code or authorize an integrating project's API operations.

The `x-api` Profile installs X-maintained general API guidance from
`https://docs.x.com` as an external Skill, without increasing the bundled Skill
count. It is independent of the advertising Profile.

`x-ads-api` uses the current official X Ads API documentation as the primary
source and applies a 30-day freshness gate. It resolves resource dependencies
from advertising type instead of a fixed hierarchy, prefers reusable assets and
minimum-scope mutations, and covers streaming/chunked media behavior plus
synchronous/asynchronous reporting without depending on a programming language.

`dropbox-api` uses the current official Dropbox HTTP API and developer guides
as primary sources with a 30-day freshness gate. It covers OAuth/PKCE and scopes,
file identity and CRUD, bounded-memory transfer and upload sessions,
cursor-based change tracking, sharing, namespace/team-space resolution, and
rate-limit/retry behavior including per-namespace write concurrency.

`youtube-api` uses current official Google/YouTube documentation as the primary
source with a 30-day freshness gate. It covers Data API v3 resources and
uploads, Analytics queries, bulk Reporting jobs/downloads, Live Streaming,
channel-aware OAuth, quota-aware collection access, multi-channel batching,
local-file/video mapping, and retry/error handling without depending on a
programming language.

`meta-marketing-api` uses current official Meta Graph API / Marketing API
reference pages, changelogs, and access documentation as primary sources with a
30-day freshness gate. It covers Business/Ad Account context, Campaign/Ad Set/Ad
resource planning, creative/media reuse and upload, targeting/placements,
Custom Audiences and conversion/catalog dependencies, Ads Insights sync/async
reporting, cursor pagination/batching, rate-limit headers, structured errors,
and ambiguous-write reconciliation without depending on a programming language.

`smartnews-marketing-api` uses current official SmartNews Marketing API docs and
OpenAPI definitions with a 30-day freshness gate. It covers OAuth client
credentials, Ad Account/Campaign/AdGroup/Ad planning, media upload, targeting,
Custom Audiences, pixels, catalogs/ProductSets, Insights JSON/CSV pagination,
micro-currency handling, rate limits, retry/error behavior, and parent/child
mutation serialization without depending on a programming language.

`tiktok-api-for-business` uses current official TikTok API for Business
documentation with a 30-day freshness gate and explicit v1.3/v2.0 migration
checks. It covers Marketing API, Business Center, Accounts API, Events API,
Manual and Upgraded Smart+ delivery, creatives/Spark Ads, audiences/catalogs,
webhooks, sync/async reporting, data latency, pagination, and resilient writes
without depending on a programming language.

`google-ads-api` uses current official Google Ads API release notes, versioned
reference pages, field metadata, and guides with a 30-day freshness gate. It
covers OAuth/developer-token and manager-account context, GAQL Search/SearchStream
reporting, resource-specific and mixed mutations, update masks, validation,
partial failure, BatchJobService, quotas, structured errors, concurrency, and
ambiguous-write reconciliation without depending on a programming language.

`line-yahoo-ads` uses current official LINEヤフー for Business product pages,
manuals, notices, media sheets, and submission/reporting guidance with a 30-day
freshness gate. It covers Search Ads, Display Ads (Auction), Display Ads
(Guaranteed), safe trafficking/review/activation, bulk-operation safeguards, and
reproducible performance reporting while preserving legacy Yahoo!広告 / LINE広告
naming needed for historical interpretation.

ORCA から OMP への Issue 引き渡しと、`orca:pr-open` Issue を手動実行で Babysit → Shipping する契約は、それぞれ `packs/operations/github/automations/issue-omp-handoff.md` と `packs/operations/github/automations/issue-pr-lifecycle.md` にある。専門セレクタは `database-reviewer` と `infrastructure-reviewer` の2個である。

## ローカル検証 Skill

`.agents/skills/verify-agent-capabilities/SKILL.md` はこのリポジトリ自身のインストーラーを検証するためのローカル Skill で、Profile や pack の配布物ではなく、リポジトリ保守時の検証手順として配置します。Profile 経由ではインストールしません。

## 所有境界

- OMP が Task 実行、モデル選択、セッション、runtime lifecycle と、独立レビュー担当を提供します。
- pstack-omp は一般的な開発 Playbook を提供し、caller が明示的に起動した場合に `interrogate` で adversarial multi-model review を行います。
- `review-mode` はPR文脈、専門家選択、caller指定のseverity・投稿ポリシーを構成します。汎用レビューや `interrogate` のレビュー調整は再実装しません。
- ORCA は Issue の選択、実行 state、worktree 準備、OMP の起動を所有します。
- `issue-omp-handoff` は ORCA の coarse Issue state と OMP への最小 handoff を定義します。`issue-pr-lifecycle` は手動実行で PR stack の Babysit と Shipping を進めます。いずれも Orca Automation であり、Skill ではなく、Profile からインストールしません。
- このPackは言語、データベース、OpenAPI、フロントエンド、インフラの専門知識と、technical-authoring の技術文書設計知識を所有します。
- `technical-authoring` は文書種別に応じた構成、技術的根拠、実行可能な例、検証、安全性を扱います。一般的な文章作成 workflow はプロジェクトで選択された workflow に委ねます。
- `database-reviewer` と `infrastructure-reviewer` は適切な専門 Skill を選択します。レビューの進行方法は定義しません。
- `security-review` は既存の言語・データベース・インフラの専門知識で扱えない横断的な trust boundary を補います。WebアプリケーションとHTTP APIのレビュー方法、認証・セッション・認可、ブラウザ境界、状態遷移、診断証跡、Findingと回帰テストは `web-security-review` が担当します。

## Cloud ownership

Terraform, cloud-provider-specific, and Convex-specific Skills are not distributed from this repository. Use the official HashiCorp, AWS, Google, Azure, and Convex upstream Agent Skills directly.

## ディレクトリ

```text
agent-capabilities/
├── packs/
│   ├── software-engineering/
│   │   ├── skills/{languages,embedded,iot,databases,architecture,openapi,cross-cutting,infrastructure,frontend,data-systems,messaging,integrations}/...
│   │   └── agents/{database-reviewer,infrastructure-reviewer}.md
│   └── operations/github/
│       ├── skills/{create-pr,create-draft-pr,mark-pr-ready,review-mode,
│       │           request-copilot-review,reply-to-review-thread,github-release,
│       │           create-issue,clarify-issue,decompose-issue,security-alerts,
│       │           post-merge-cleanup}/SKILL.md
│       ├── automations/{issue-omp-handoff,issue-pr-lifecycle}.md
├── profiles/{go,typescript,python3,rust,dart,flutter,embedded-cpp,esp-idf,lvgl,embedded-peripherals,embedded-motion,voice-ai,ble,esp-now,device-websocket,postgresql,mysql,sqlite,openapi,
│             cross-cutting,terraform,frontend,redis,bullmq,convex,tanteki,vercel-agent-skills,note-com,x-api,x-ads,dropbox,youtube,meta-marketing,smartnews-marketing,tiktok-business,line-yahoo-ads,google-ads,workflows,github}.yaml
├── scripts/install-profile
└── docs/
```

## 専門Skillの合成

選択したProfileから必要な専門Skillを組み合わせます。例:

```text
- Project-selected TDD workflow (optionally use pstack-omp `interrogate` when explicitly requested)
  + go (concurrency / data-race / goroutine references)
  + postgresql (transactions / locking references)
  + openapi (contract-testing reference)
  + web-security-review (Webアプリ/APIのレビュー)
  + security-review (追加の横断的なtrust boundaryがある場合)
```

Language Skillsは言語固有の型・並行処理・エラー処理・toolchainを扱います。Database Skillsはprovider非依存のPostgreSQL、MySQL、SQLiteを扱います。Data systemsはRedis、MessagingはBullMQを扱います。Terraform / AWS / Google Cloud / Azure固有仕様と Convex 固有仕様は vendor 公式 Agent Skills へ委譲し、OpenAPI、Cross-cutting、Frontend、Integrationsはこのリポジトリで各専門境界を所有します。

## GitHub操作

13個のGitHub Skillは明示的な操作境界を持ちます。外部状態を変更する操作は、対象と権限を確認し、結果を再取得して検証します。Orca Automation Prompt はIssue handoffと、手動実行のPRライフサイクル管理を定め、Profile経由ではなくOrca Automationとして設定します。

## 検証

変更した Skill directory ごとに `quick_validate.py` を実行します。Skill 名の一意性、Profile selector、installer 出力、参照先を確認し、関連するリポジトリのテストも実行します。
