# Cortex documentation, offline

Condensed copy of the Palo Alto Networks Cortex docs portal, built by cortexpack from the mirror exported 2026-12-31. Local use only. Plain Markdown: read with Read, search with Grep/rg.

Your working directory is this folder, and every path in this file is relative to it. Run `rg`, `awk` and `head` directly on those paths: no `cd`, and one command per call. Read-only permission setups refuse commands chained with `cd`, `;`, `&&` or `| xargs`.

## Layout

- `README.md`: when this pack was built, from which mirror export, and its size before and after packing.
- `platform/`: XSIAM, XDR, Cortex Cloud (Runtime, Posture, AppSec, Kubernetes, Outposts), Data Security and AgentiX guides, merged into one file per topic (4863 files). Start with `platform/INDEX.md`.
- `api/`: REST API docs for XSIAM, XDR, Cortex Cloud and AgentiX, merged (231 files). Start with `api/INDEX.md`.
- `rules/analytics/`, `rules/appsec/`, `rules/posture/`, `rules/biocs/`: one file per rule (1435, 1828, 4552, 360). `CATALOG.tsv` in each folder lists every rule on one line.
- `reference/<book>/`: books that are not merged, each with an `INDEX.md`:
  - `agent`: Cortex XDR Agent Administrator Guide (36 pages)
  - `agent-android`: Cortex XDR Agent Android Guide (10 pages)
  - `agent-ios`: Cortex XDR Agent iOS Guide (29 pages)
  - `agent-oss`: Cortex XDR Agent OSS Listings (11 pages)
  - `aws-onboarding`: AWS Manual Onboarding Guide (9 pages)
  - `azure-onboarding`: Azure Manual Onboarding Guide (19 pages)
  - `compatibility`: Cortex XDR Compatibility Matrix (13 pages)
  - `compliance`: Cortex Compliance (1 pages)
  - `cortex-api`: Cortex API Documentation (1 pages)
  - `cortex-cli`: Cortex CLI (15 pages)
  - `cortex-commands`: Cortex Commands Guide (39 pages)
  - `developer`: Cortex XSIAM Developer Guide (94 pages)
  - `discovery-catalog`: Discovery Catalog (8 pages)
  - `gateway`: Cortex Gateway (18 pages)
  - `gcp-onboarding`: GCP Manual Onboarding (31 pages)
  - `linux-kernels`: Linux Kernel Versions (102 pages)
  - `mcp-integration`: MCP Integration Contributor Guide (7 pages)
  - `xdm-schema`: XSIAM Data Model Schema (298 pages)
  - `xdr-upgrade`: Upgrade to Cortex XDR 6 (9 pages)
  - `xql`: Cortex XQL Command Reference (200 pages)
  - `xql-schema`: Cortex XQL Schema Reference (10 pages)
- `releases/<book>/`: release notes, each with an `INDEX.md`:
  - `agent-release-info`: Cortex XDR Agent Release Information (5 pages)
  - `agent-releases`: Cortex XDR Agent Releases (4 pages)
  - `agentix-rn`: Cortex AgentiX Release Information (20 pages)
  - `analytics-releases`: Cortex Analytics Content Release Notes (82 pages)
  - `api-ingestion-releases`: API Ingestion (6 pages)
  - `cloud-onboarding-templates`: Cloud Onboarding Templates (7 pages)
  - `cloud-posture-rn`: Cortex Cloud Posture Management Release Information (83 pages)
  - `cloud-runtime-rn`: Cortex Cloud Runtime Security Release Information (111 pages)
  - `data-security-rn`: Cortex Data Security Release Information (6 pages)
  - `xdr-content-releases`: Cortex XDR Content Releases (96 pages)
  - `xdr-rn`: Cortex XDR 6.x Release Information (97 pages)
  - `xsiam-rn`: Cortex XSIAM Release Information (98 pages)
  - `content`: content pack releases, one file per day
- `changes/`: what changed in the docs per day. `changes/INDEX.md` lists them newest first.
- `_shared/`: 259 text blocks that repeat on many pages, stored once.

## Reading a page

Every page starts with a header:

- `Applies to:` which licenses or packages the page covers (tags below).
- `Topics:` extra portal tags, when the page has any.
- `Other versions:` the same page for other products, kept separate because the text differs too much to merge.
- `src:` portal path of each source page. The URL is `https://cortex-docs.paloaltonetworks.com/` + src. Cite that URL.

In the body:

- Text without a marker applies to every tag in `Applies to`.
- `[only XDR CLOUD-RT]` ... `[/only]`: the text between applies only to those tags.
- Text shared by several products names the product "Cortex". Text inside `[only ...]` keeps the original product name.
- `[shared B0012 B0013]`: read `_shared/B0012.md` and `_shared/B0013.md`; their text belongs at that spot.
- Links are relative paths to other files in this folder.

File names:

- A merged page sits at the path of its highest-priority book (XSIAM first), so a folder such as `configure-cortex-xsiam/` can hold pages that apply to XDR or Cloud too. Trust `Applies to`, not the path.
- `page~xdr.md`, `page~xsiam.md`: per-product versions of a page that differ too much to merge. The plain `page.md` belongs to the product in its `Applies to`.
- Several pages can share a title. INDEX lines show their tags to tell them apart.

## Tags

- `XSIAM`: Cortex XSIAM
- `XDR`: Cortex XDR
- `CLOUD-PM`: Cortex Cloud Posture Management
- `CLOUD-RT`: Cortex Cloud Runtime Security
- `CLOUD`: Cortex Cloud, both packages (used in API docs)
- `APPSEC`: Cortex Cloud Application Security
- `K8S`: Cortex Cloud Kubernetes Security
- `OUTPOSTS`: Cortex Cloud Outposts
- `DSPM`: Cortex Data Security
- `AGENTIX`: Cortex AgentiX
- `AGENT`: Cortex XDR agent

## Abbreviated keys

ActP = Activation Period, Assets = Asset Types, Cat = Category, CatSub = Category - Subcategory, Clouds = Cloud Providers, DedupP = Deduplication Period, DetMods = Detection Modules, FID = Finding ID, FType = Finding Type, FW = Framework, GenFinding = Generates a Finding, MappedRule = Mapped CSPM/KSPM Rule, Module = Platform Module, Name = Rule Name, Prov = Provider, ReqData = Required Data, RuleID = Cortex AppSec Rule ID, Sev = Severity, Subcat = Subcategory, Tactic = ATT&CK Tactic, Tags = Detector Tags, Tech = ATT&CK Technique, TestP = Test Period, TrainP = Training Period, Type = Rule Type.

## Searching

1. Find the page: `rg -i "<words from the title>" platform/INDEX*.md` (or `api/`, `reference/<book>/`).
2. Full text: `rg -l -i "<term>" platform/` then Read the best file.
3. One product only: `rg -l -i "<term>" platform/`, then `rg -H "^Applies to:" <those files>` shows which products each covers. Also check `[only ...]` blocks in the file.
4. Rules: `rg -i "<term>" rules/*/CATALOG.tsv`, then Read `rules/<kind>/<file>.md`. Catalog columns are tab-separated with a header row; list values are comma-separated. Filter by column, e.g. `awk -F'\t' '$2=="Critical" && $6 ~ /S3_BUCKET/' rules/posture/CATALOG.tsv`.
5. XQL syntax: `reference/xql/`; datasets and fields: `reference/xdm-schema/`, `reference/xql-schema/`.
6. Recent changes: `changes/INDEX.md`.

Prefer a narrow rg over reading whole INDEX files. Large INDEX files are split by section into `INDEX-<section>.md` files (not numbered); follow `contents:` pointers, or search them all with `INDEX*.md`. File paths in an INDEX line are relative to the folder that INDEX file is in.
