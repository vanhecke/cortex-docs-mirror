# Cortex docs pack

This is an unofficial offline copy of the Cortex documentation.
Source commit: a038c298555fdb70a06fbd5a6dea5d8f5b275a6a
Source date: 2026-12-30T16:36:35+08:00

## Rules

- Search these files before answering from memory on anything about Cortex.
- Cite the file and its `Source:` URL. If the pack has no answer, say so.
- Cortex XSIAM, Cloud, XDR and Data Security share one platform. Cortex AgentiX overlaps the same way.
- A deduped page has an `Applies to:` line and every `Source:` URL. A duplicate path is a stub: open its `Canonical:` file.
- XSIAM: `docs/xsiam/`, `docs/xsiam-api/`, `docs/xsiam-rn/`. Cloud: `docs/cloud-runtime/`, `docs/cloud-posture/`, `docs/application-security/`, `docs/cloud-api/`, cloud release notes. XDR: `docs/xdr/`, `docs/xdr-api/`, `docs/xdr-rn/`. Data Security: `docs/data-security/`, `docs/data-security-rn/`. AgentiX: `docs/agentix/`, `docs/agentix-api/`, `docs/agentix-rn/`.
- Check XQL names in `index/xql.md` and XDM fields in `index/xdm.md`.
- Take API paths and parameters only from the API reference docs (`docs/xsiam-api/` and any other mirrored `*-api/` books).
- Built-in rules have no detection logic here. Call a match a *candidate*, never *covered*.

## How to search

- Product question: `rg -n "<words>" docs index/pages.tsv`
- XQL stage or function: `rg -n "<name>" index/xql.md`
- XDM field: `rg -n "xdm.<field>" index/xdm.md`
- API operation: `rg -n "<path or title>" index/api.md`
- Built-in rule: `python3 bin/cortex-rules search <words> --kind analytics`
- Page by title: `rg -n "<title>" index/pages.tsv`

## Index

- `docs/xsiam/` — Cortex XSIAM Documentation (2639 files)
  - `docs/xsiam/learn-about-cortex-xsiam` — Learn about Cortex XSIAM (21 pages)
  - `docs/xsiam/onboard-cortex-xsiam` — Onboard Cortex XSIAM (82 pages)
  - `docs/xsiam/configure-cortex-xsiam` — Configure Cortex XSIAM (1470 pages)
  - `docs/xsiam/protect-your-endpoints` — Protect your endpoints (89 pages)
  - `docs/xsiam/detect-investigate-and-respond-to-threats` — Detect, Investigate, and respond to threats (441 pages)
  - `docs/xsiam/cloud-security` — Cloud Security (174 pages)
  - `docs/xsiam/data-security` — Data Security (1 pages)
  - `docs/xsiam/reference-and-developer-docs` — Reference and developer docs (232 pages)
  - `docs/xsiam/insights-and-tips-cortex-xsiam` — Insights & Tips - Cortex XSIAM (47 pages)
  - `docs/xsiam/migrating-to-a-new-broker-vm-image` — Migrating to a new Broker VM image (3 pages)
- `docs/xql/` — Cortex XQL Command Reference (204 files)
- `docs/xql-schema/` — Cortex XQL Schema Reference (10 files)
- `docs/agent/` — Cortex XDR Agent Administrator Guide (36 files)
- `docs/developer/` — Cortex XSIAM Developer Guide (103 files)
- `docs/compatibility/` — Cortex XDR Compatibility Matrix (13 files)
- `docs/linux-kernels/` — Linux Kernel Versions (129 files)
- `docs/agent-releases/` — Cortex XDR Agent Releases (4 files)
- `docs/agent-release-info/` — Cortex XDR Agent Release Information (5 files)
- `docs/xsiam-rn/` — Cortex XSIAM Release Information (105 files)
- `docs/xsiam-api/` — Cortex XSIAM APIs (555 files)
- `docs/xdm-schema/` — XSIAM Data Model Schema (351 files)
- `docs/cortex-cli/` — Cortex CLI (15 files)
- `docs/discovery-catalog/` — Discovery Catalog (22 files)
- `docs/compliance/` — Cortex Compliance (1 files)
- `docs/gateway/` — Cortex Gateway (20 files)
- `docs/cortex-commands/` — Cortex Commands Guide (45 files)
- `docs/mcp-integration/` — MCP Integration Contributor Guide (7 files)
- `docs/gcp-onboarding/` — GCP Manual Onboarding (31 files)
- `docs/aws-onboarding/` — AWS Manual Onboarding Guide (12 files)
- `docs/azure-onboarding/` — Azure Manual Onboarding Guide (29 files)
- `docs/analytics-releases/` — Cortex Analytics Content Release Notes (130 files)
- `docs/xdr-content-releases/` — Cortex XDR Content Releases (96 files)
- `docs/api-ingestion-releases/` — API Ingestion (12 files)
- `docs/cloud-onboarding-templates/` — Cloud Onboarding Templates (7 files)
- `docs/cortex-api/` — Cortex API Documentation (1 files)
- `docs/cloud-runtime/` — Cortex Cloud Runtime Security (1664 files)
- `docs/cloud-runtime-rn/` — Cortex Cloud Runtime Security Release Information (119 files)
- `docs/cloud-posture/` — Cortex Cloud Posture Management (1336 files)
- `docs/cloud-posture-rn/` — Cortex Cloud Posture Management Release Information (88 files)
- `docs/application-security/` — Cortex Cloud Application Security (519 files)
- `docs/kubernetes-security/` — Kubernetes Security (55 files)
- `docs/cloud-outposts/` — Cortex Cloud Outposts (13 files)
- `docs/cloud-api/` — Cortex Cloud APIs (543 files)
- `docs/xdr/` — Cortex XDR Documentation (1628 files)
- `docs/xdr-rn/` — Cortex XDR 6.x Release Information (101 files)
- `docs/xdr-upgrade/` — Upgrade to Cortex XDR 6 (9 files)
- `docs/xdr-api/` — Cortex XDR 6.x APIs (527 files)
- `docs/agentix/` — Cortex AgentiX Documentation (1028 files)
- `docs/agentix-rn/` — Cortex AgentiX Release Information (20 files)
- `docs/agentix-api/` — Cortex AgentiX APIs (62 files)
- `docs/data-security/` — Cortex Data Security Documentation (541 files)
- `docs/data-security-rn/` — Cortex Data Security Release Information (8 files)
- `docs/agent-ios/` — Cortex XDR Agent iOS Guide (29 files)
- `docs/agent-android/` — Cortex XDR Agent Android Guide (10 files)
- `docs/agent-oss/` — Cortex XDR Agent OSS Listings (11 files)
