---
description: How the Cortex CLI enforces Block in CI policies for supply chain attacks.
tags:
  - cortex-cloud
  - appsec
---

# CLI workflow

The Cortex CLI does not provide a Supply Chain Attacks surface. The attack catalog, sidecar, and Block in CI action are tenant capabilities. The CLI is, however, the enforcement point for the policy that **Block in CI** generates: when the CLI performs the CI scan, the CLI evaluates findings against enabled policies, including the Block in CI policy that blocks the compromised package by name and version. A pipeline that attempts to introduce the blocked package is stopped at CI.

## References

For how the CLI evaluates and enforces policies, see the [CLI workflow in Unified Application Security Policies](../../application-security-posture-management-aspm/unified-application-security-policies/cortex-cli-workflow).

For the complete CLI reference, see [Cortex CLI user guide](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cli).
