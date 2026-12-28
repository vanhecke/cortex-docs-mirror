---
description: >-
  How the Cursor integration verifies packages and intercepts file writes on the
  workstation.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: Shift-left lifecycle and security architecture

The Cortex AppSec integration positions package verification and file write interception at the developer workstation layer, reducing finding volume at downstream CI/CD gates.

```
[Agent Writes Code in Cursor]
            │
            ▼
[MCP Tools: Rules and Package Verification]
            │
            ▼
[Pre-Write CLI Hook: Secrets and SCA]
     ├── (Blocked) ──> [Agent Reports Findings and Requests Fix] ──> [Code Corrected]
     └── (Allowed) ──> [Pull Request Scan] ──> [CI/CD Scan] ──> [Periodic Scan]
```

#### Protection layer comparison

The table below contrasts the mechanisms and scope of the MCP tools layer and the CLI hooks layer:

| Security capability            | Operating mechanism         | Layer type | Protection scope and enforcement                                                                                                                                                           |
| ------------------------------ | --------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Secure-coding guidelines       | `get_security_context_plan` | MCP tool   | Advisory SAST rules retrieved at conversation start                                                                                                                                        |
| Malicious package check        | `enrich_packages`           | MCP tool   | Pre-addition verification for NPM, PyPI, Maven, Go modules, NuGet, Cargo, Composer, and RubyGems                                                                                           |
| Pre-write secrets and SCA scan | Pre-write cortexcli hook    | CLI hook   | Intercepts agent file tools. Holds the file write and reports secrets or vulnerable dependencies to the agent. The developer decides whether to refactor or write anyway (macOS and Linux) |
| Post-write IaC scan            | Post-write cortexcli hook   | CLI hook   | Detective scan on IaC files executed after content reaches disk                                                                                                                            |

### Governance and limitations reference

#### **MCP tools layer (agent reasoning loop)**

* `get_security_context_plan`: Called once per agent session before code generation. Returns global SAST rules maintained by Cortex Cloud. (Note: Tenant-specific rules configured in the Cortex console do not alter this plan)
* `enrich_packages`: Accepts package batches identified by name, version, and ecosystem (NPM, PYPI, MAVEN, GO\_MODULES, NUGET, CARGO, COMPOSER, RUBYGEMS). Returns malicious package findings
* Operational caveat: enrich\_packages exclusively checks for malicious packages. It does not evaluate known vulnerabilities (CVEs), open-source licenses, or operational risks. Vulnerability checks occur downstream via CLI hooks and pull request scans

#### **CLI hooks layer (file system interception boundary)**

* Interception scope: Scans files created or modified by agent file tools. (Does not scan files edited manually by developers or generated via terminal shell commands)
* Pre-write blocking and overrides: When findings occur, the hook blocks the write and returns the findings to the agent. For secrets findings, the agent asks whether to refactor or write anyway. If the developer chooses to write anyway, the agent retries the same write and the hook allows that single retry without scanning. The override applies to the file path, not the content, and is used up by the retry

**Note**: For rollout and removal guidance, see [reference-c-enterprise-governance-and-operational-limitations](reference-c-enterprise-governance-and-operational-limitations "mention").
