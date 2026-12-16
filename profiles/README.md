# Profiles

Profiles are composable distribution metadata. They select Skills and
specialist selectors; they are not additional `SKILL.md` files and are not
loaded as instructions.

For a Go project using SQLite, the consumer selects:

```yaml
profiles:
  - go
  - sqlite
```

The resolver takes the union of the selected Skill paths and de-duplicates
agents by ID. `go+sqlite` is a generated bundle name, not a source Profile.

The `workflows` Profile contains every Skill in the
`packs/operations/github` pack: ready and draft pull requests, Copilot
review requests, releases, security alerts, branch protection, issue creation, clarification,
decomposition, post-merge cleanup, and Orca Automation lock recovery.

The `review-mode` Skill is included in both `github` and `workflows`. It uses the OMP `reviewer` role for an independent session and composes relevant specialists. Invoke pstack-omp `interrogate` only when the caller explicitly requests an adversarial panel. Report-only is the default; explicit caller policy is required for GitHub comments. Review never fixes the PR.

The `github` and `workflows` Profiles do not install an Issue implementation
Skill. The two Orca Automation prompts are
`packs/operations/github/automations/issue-omp-handoff.md` and
`issue-pr-lifecycle.md`. Configure them in Orca for the target repository and
provider. Schedule the Issue handoff Automation. Keep the PR lifecycle
Automation disabled; start it only from the Orca UI so Babysit and Shipping
require a manual run.
Use `scripts/sync-issue-automations --repo <repo-path> --enable-handoff` to
enable the scheduled handoff and keep lifecycle manual. Use
`--disable-automations` to disable both.

The `github` Profile selects the GitHub operation Skills without the removed
generic commit/push Skill. It includes both read and mutation workflows such as
creating PRs and issues, publishing releases, security-alert operations, and branch protection.

The engineering Profiles select content from
`packs/software-engineering/skills/` and their agent IDs resolve from
`packs/software-engineering/agents/`. Most profiles select no generic agent;
specialist selectors (`database-reviewer`, `infrastructure-reviewer`) are
added only when the profile's domain touches those concerns.

The `multi-tenant-saas` Profile installs provider-neutral architecture guidance
for tenant semantics, per-resource isolation, trusted request and asynchronous
context propagation, PostgreSQL RLS, cache boundaries, lifecycle, and
cross-tenant tests. Compose it with the relevant language, database, `redis`,
and `bullmq` Profiles for implementation-specific mechanics. It uses the
AWS SaaS Lens as design rationale, not as an AWS service requirement.


The `redis` Profile installs the `redis` Skill for projects using Redis as
a cache, data structure server, coordination primitive, stream, or ephemeral
state store. It is language-independent. Compose it with the target language
Profile and with `bullmq` when BullMQ is also used:

```yaml
profiles:
  - typescript
  - redis
  - bullmq
```

The `bullmq` Profile installs the `bullmq` Skill for Redis-backed background
jobs. It owns BullMQ queue/worker semantics and does not duplicate general Redis
operations. Select `redis` separately when topology, persistence, memory, or
Redis security are in scope.

The `terraform` Profile keeps the local `infrastructure-reviewer` selector and selects HashiCorp's official Terraform Skills by their repository paths. It installs only Skills under `plugins/terraform/skills/`; it does not install Packer Skills.

Previously bundled Terraform infrastructure and policy-testing Skills were removed to avoid duplicating HashiCorp-maintained guidance.

Cloud-provider Skills are installed directly from the official upstream
repositories documented below.

The `cross-cutting` Profile includes `technical-authoring` for document-type
structure, technical evidence, executable examples, verification, and
operational safety. Compose it with a language, database, OpenAPI, or `terraform` Profile when both document design and domain-specific behavior are in scope. Install official cloud-provider Skills separately when needed. Language-specific documentation Skills remain focused on their
language's docstrings, examples, CLI help, and toolchain support.

The `note-com` Profile installs the `note-com-unofficial-api` Skill for
projects that interact with note.com's undocumented web APIs. Consider note's
official API or note pro MCP when they support the intended use. Select this
Profile only for note.com integrations; it does not add runtime code or
authorize API operations. The consuming project retains its own API and write boundaries.
Compose it with the project's language or database Profile as needed:

```yaml
profiles:
  - typescript
  - note-com
```

The `x-api` Profile installs the [official X Agent Skill](https://docs.x.com/tools/skill-md)
from `https://docs.x.com` using the existing external Skill installer for
project scope. User scope reports the dependency without installing it.
It is independent of `x-ads`; select both only when both API domains are needed.
No local copy or wrapper Skill is distributed. Reinstall or update the upstream
Skill using its supported CLI when needed.

The `x-ads` Profile installs the `x-ads-api` Skill for projects that create,
manage, or report on X advertising. It is language-independent and requires
fresh official API verification before relying on endpoint, enum, metric, or
media behavior. Compose it with the target language Profile as needed:

```yaml
profiles:
  - go
  - x-ads
```

The `dropbox` Profile installs the `dropbox-api` Skill for projects that read,
write, synchronize, or share Dropbox content. It is language-independent and
requires current official API verification for scopes, transfer limits,
namespace/team-space behavior, and endpoint contracts. Compose it with the
target language Profile as needed:

```yaml
profiles:
  - python3
  - dropbox
```

The `youtube` Profile installs the `youtube-api` Skill for projects that
work with YouTube Data API v3, uploads, Analytics, Reporting, or Live Streaming.
It is language-independent and requires current official API verification for
scopes, quota behavior, resources, metrics/dimensions, upload protocol, and live
state transitions. Compose it with the target language Profile as needed:

```yaml
profiles:
  - go
  - youtube
```

The `meta-marketing` Profile installs the `meta-marketing-api` Skill for projects
that manage or report on Meta advertising. It is language-independent and
requires current official verification for Graph/Marketing API versions,
permissions and Marketing API Access Tier, campaign-delivery schemas, creative
and media behavior, Insights fields/breakdowns/attribution, and rate limits.
Compose it with the target language Profile as needed:

```yaml
profiles:
  - typescript
  - meta-marketing
```

The `smartnews-marketing` Profile installs the `smartnews-marketing-api` Skill
for projects that manage or report on SmartNews advertising. It is
language-independent and requires current official verification for Marketing
API versions, OAuth, Campaign/AdGroup/Ad schemas, media, targeting, Insights,
pagination, rate limits, and catalog allowlisting. Compose it with the target
language Profile as needed:

```yaml
profiles:
  - go
  - smartnews-marketing
```

The `tiktok-business` Profile installs the `tiktok-api-for-business` Skill
for projects that integrate with TikTok advertising and business APIs. It is
language-independent and requires current official verification for API
versions, advertiser authorization, Manual/Upgraded Smart+ schemas, identities
and Spark Ads, reporting dimensions/metrics, event/webhook contracts, and rate
limits. Compose it with the target language Profile as needed:

```yaml
profiles:
  - typescript
  - tiktok-business
```

The `google-ads` Profile installs the `google-ads-api` Skill for projects
that manage or report on Google advertising. It is language-independent and
requires current official verification for API versions, OAuth/developer-token
access, manager/customer context, GAQL field compatibility, mutation schemas,
batch-job support, quotas, and retry behavior. Compose it with the target
language Profile as needed:

```yaml
profiles:
  - go
  - google-ads
```

The `line-yahoo-ads` Profile installs the `line-yahoo-ads` Skill for projects
that traffic, review, launch, or report LINE Yahoo advertising. It is
language-independent and requires current official verification for product/UI
migration, Search Ads, Display Ads (Auction), Display Ads (Guaranteed), creative
and targeting rules, review/activation state, and report definitions. Compose it
with the target language Profile as needed:

```yaml
profiles:
  - typescript
  - line-yahoo-ads
```

The `convex` Profile records Convex as an external platform Skill dependency rather
than vendoring Convex-specific guidance here. Install the official
`get-convex/agent-skills` collection in the consuming project so schema/design,
auth, migrations, testing, review, optimization, and operational workflows stay
aligned with Convex's maintained documentation and evaluations. Compose it with
the target language/frontend Profiles as needed:

```yaml
profiles:
  - typescript
  - frontend
  - convex
```

The `yomiyasu` Profile installs upstream `nanaism/yomiyasu` for Japanese prose\npolishing. Keep it separate from `tanteki`: use the latter for technical\ndocument drafting and the former for an explicitly requested final editing pass.\n\n```yaml\nprofiles:\n  - yomiyasu\n```\n\nThe `tanteki` Profile installs the upstream `iwasa-kosui/tanteki` Skill for
Japanese business and technical writing. It is kept external so its writing
rules, references, lint workflow, and evaluation work stay aligned with the
upstream project:

```yaml
profiles:
  - tanteki
```

The `vercel-agent-skills` Profile installs Vercel-maintained Agent Skills for
React/Next.js performance, web design, writing, deployment, and Vercel
optimization:

```yaml
profiles:
  - vercel-agent-skills
```

The frontend Profile selects seven frontend Skills spanning framework-agnostic
web quality, browser testing, form validation, and framework/styling mechanics.
It composes with a language Profile and the TypeScript DOM, performance, or
security specialists where those concerns apply.
Profiles may declare `external_skills` requirements. A structured entry uses
`source` with either `skills: all` or a list of repository-relative Skill
paths. `skills: all` retains the upstream CLI's all-Skills behavior. For each
listed path, the installer runs `npx skills add SOURCE/PATH --agent '*' --yes`
in the project directory. For HTTPS GitHub sources, it uses the equivalent
`/tree/main/PATH` URL. Legacy scalar entries and user-scope external dependencies
are reported without automatic installation. The Terraform Profile lists only
paths under `plugins/terraform/skills/`, so it does not install Packer Skills.
Profiles do not require or provide generic implementation or review workflows;
use the workflow configured for the project.

## External cloud skills

AWS, Google Cloud, and Azure Skills are intentionally external to this repository.
Use the official upstream repositories directly:

- AWS Agent Toolkit: https://github.com/aws/agent-toolkit-for-aws
- Google Agent Skills: https://github.com/google/skills
- Azure Agent Skills: https://github.com/MicrosoftDocs/agent-skills
- Convex Agent Skills: https://github.com/get-convex/agent-skills
- tanteki: https://github.com/iwasa-kosui/tanteki
- Vercel Agent Skills: https://github.com/vercel-labs/agent-skills
- Agent Skills CLI: https://github.com/vercel-labs/skills

## Installation

Run the installer from this repository checkout:

```sh
/path/to/agent-capabilities/scripts/install-profile rust sqlite workflows \
  --agent codex --scope project
```

The installer resolves the union of selected Profiles. It installs each
selected Skill with `gh skill install`, passing `--agent` as the host selector;
`omp` is translated to `universal`, the supported generic host. `--scope`
selects the project or user scope. OMP Agent definitions are copied separately
to `.omp/agents/` for project scope or `~/.omp/agent/agents/` for user scope.

By default, Skills come from `yuru-sha/agent-capabilities`. Add `--from-local`
to install Skills from the checkout for development. Profile metadata is
resolved from the checkout in either mode.

Use `--target /path/to/project` when installing into a project from elsewhere.
Existing OMP Agent definitions with matching contents are left unchanged;
different contents cause an error. The installer does not remove files or
manifests created by the legacy link-and-copy flow. Check those paths before
removing them manually.

If a later `gh skill install` fails, earlier successful Skill installations
remain. The installer copies OMP Agent definitions after all Skill installs
succeed.

The external Skill selector accepts `skills: all` or a list of repository-relative
Skill paths. The installer runs selected external Skills only for project scope.
Legacy scalar entries and user-scope external dependencies are reported without
automatic installation. The Terraform Profile selects paths under
`plugins/terraform/skills/` and does not install Packer Skills.


## Monorepos and Skill directory names

Profiles are additive. A monorepo may select multiple language, database, contract,
and frontend Profiles at the same time, for example:

```yaml
profiles:
  - go
  - typescript
  - postgresql
  - openapi
  - frontend
```

Every distributable Skill directory is globally namespaced and its directory
basename must exactly match the Skill frontmatter `name`. For example,
`languages/go/go-api-client/SKILL.md` declares `name: go-api-client`, while
`languages/typescript/typescript-api-client/SKILL.md` declares
`name: typescript-api-client`. This lets `gh skill install` place both Skills
under the same project scope without one replacing the other.

Consumers that installed older revisions may have stale unnamespaced directories
such as `.agents/skills/api-client/`, `.agents/skills/design/`, or
`.agents/skills/testing/`. Remove those stale generated Skill directories and
reinstall the selected Profiles so the namespaced directories are populated.
Do not remove project-owned Skills that were not installed from this repository.
