---
name: cortex-docs
description: >-
  Search the Cortex docs pack for XQL, XDM, the Cortex APIs, agent and kernel
  support, release notes, built-in rules, and SIEM migration from Splunk,
  Sentinel, QRadar and Sigma. Use when answering Cortex product questions,
  writing XQL, checking API parameters, matching a customer SIEM rule to a
  built-in candidate, or gathering facts for a demo.
---

# Cortex docs

Read `AGENTS.md` first. Search the pack before answering from memory.

## Product questions

Cortex XSIAM, Cloud, XDR and Data Security share one platform. Cortex AgentiX
overlaps the same way. A deduped page has an `Applies to:` line and every
`Source:` URL. A duplicate path is a short stub: open the `Canonical:` file.

Look in the product's own books when the page is not shared:

- Cortex XSIAM: `docs/xsiam/`, `docs/xsiam-api/`, `docs/xsiam-rn/`
- Cortex Cloud: `docs/cloud-runtime/`, `docs/cloud-posture/`, `docs/application-security/`, `docs/cloud-api/`, `docs/cloud-runtime-rn/`, `docs/cloud-posture-rn/`
- Cortex XDR: `docs/xdr/`, `docs/xdr-api/`, `docs/xdr-rn/`
- Cortex Data Security: `docs/data-security/`, `docs/data-security-rn/`
- Cortex AgentiX: `docs/agentix/`, `docs/agentix-api/`, `docs/agentix-rn/`

1. Search `index/pages.tsv` and the relevant `docs/<book>/` tree.
2. Open the matching page. Follow `Part:` files when a page was split. If the page is a stub, open its `Canonical:` file.
3. Cite the file path and its `Source:` URL. If the pack has no answer, say so.

## Writing XQL

1. Confirm every stage and function name in `index/xql.md`.
2. Confirm every `xdm.*` field in `index/xdm.md`.
3. Open the stage, function or field page before using a parameter or datatype.

## SIEM migration

Follow `references/siem-migration.md`. Search rules with `bin/cortex-rules`.
A hit is a candidate, never coverage: the pack has no detection logic.

## Demo facts

1. Prefer release-note books (`xsiam-rn`, `agent-release-info`, `analytics-releases`) and the product book for the feature.
2. Quote the page and `Source:` URL.
3. Do not invent licence, version or support claims that the pack does not state.
