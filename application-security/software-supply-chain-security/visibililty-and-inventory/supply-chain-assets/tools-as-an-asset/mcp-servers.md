---
description: Discover, assess, and govern MCP servers in your supply chain.
tags:
  - cortex-cloud
  - appsec
---

# MCP servers

Model Context Protocol (MCP) servers represent a dedicated class of Supply Chain Tools. Like other third-party tools, discovered MCP servers appear in Supply Chain Tools (active environment), while cataloged servers reside in the Supply Chain Catalog (global baseline).

**Standard table and UI functionality**: Because MCP servers are fully integrated into both inventories, all table properties, filtering controls, side-panel tabs (Overview, Usage, Vulnerabilities), and UI actions (right-click status changes, collaborative comments, and data exports) in Supply Chain Tools and Supply Chain Catalog apply directly to MCP servers.

**Operational scope**: Cortex Cloud discovers, classifies, and evaluates MCP servers and generates security issues for unapproved or hazardous usage. Discovery does not block execution or alter configuration files; remediation must be performed directly within the source configuration.

**Supply chain risk profile**: MCP servers grant AI assistants direct access to repositories, file systems, ticketing systems, and command shells. Configured via simple JSON or YAML files, they run with host or build-runner execution rights—carrying a supply-chain risk comparable to GitHub Actions or Jenkins plugins.

## Discovery and identity rules

**Discovery**: Cortex Cloud aggregates MCP server discovery across three sources:

* **Repository configuration files**: Committed MCP configuration files for common AI clients, including Claude Code and Claude Desktop, Visual Studio Code, Visual Studio, Cursor, Roo Code, Junie, Devin, Zed, Goose, and Continue (for example, `mcp.json`, `.mcp.json`, `.vscode/mcp.json`, `.cursor/mcp.json`, `.zed/settings.json`, `.continue/mcpServers/`)
* **CI/CD pipeline definitions**: Pipeline steps in Jenkinsfile, azure-pipelines.yml, .gitlab-ci.yml, .github/workflows/, or .circleci/ that launch MCP packages, images, or URLs
* **Developer workstations**: IDE configurations reported by Cortex CLI

**Identity rules and omissions**

* **Identity**: Defined by what the server actually executes (package, container image, or URL host), ignoring developer-assigned display names and npm or PyPI package versions
* **Catalog matching**: Uncataloged or internal servers default to Pending. The side panel header shows Not identified by Cortex Cloud Catalog, and the Risk Factors column shows Not in Cortex Cloud catalog
* **Omitted data**: Environment secrets (API keys or tokens) are never recorded. Malformed or unparseable files are skipped silently

## MCP server types and isolation

Discovery categorizes servers into three distinct execution types:

| Tool type             | Execution method                              | Identification key       | Host isolation level           |
| --------------------- | --------------------------------------------- | ------------------------ | ------------------------------ |
| **Remote MCP Server** | Reached over HTTP or SSE URL                  | Server URL hostname      | External (runs outside host)   |
| **Docker MCP Server** | Container execution ( docker run )            | Container image name     | Isolated (container boundary)  |
| **Local MCP Server**  | Direct host CLI ( npx uvx python , and so on) | npm or PyPI package name | None (full host system access) |

## Risk assessment and containerization

Cortex Cloud evaluates two specific risk factors for MCP servers:

* **Dangerous capability**: Triggered when launch arguments contain any of `--allow-root`, `--shell`, `--exec`, or `--write-all`. **Response**: Remove unnecessary flags or restrict write access to specific directories
* **Archived**: Triggered when a recognized catalog server has been archived or deprecated by its maintainer. **Response**: Replace with a maintained alternative and set status to Rejected

**Local server hardening**: Local MCP servers run without isolation but do not trigger explicit risk flags. Filter by Type: Local MCP Server to identify wide-usage tools and containerize them into Docker runs.\
**Note**: Containerizing an uncataloged local server registers a new Docker MCP Server entry starting in Pending status.

## Approval governance and pre-adoption

* **Tenant-wide scope**: Approval status (**Approved**, **Pending**, **Rejected**) applies across the entire tenant, covering all versions, repositories, pipelines, and workstations
* **Pre-adoption catalog governance**: AppSec Admins can set a server's status in the **Supply Chain Catalog** before developers adopt it. When the server is later discovered in a repository, pipeline, or IDE, the status applies automatically, and the matching issue is raised by the next periodic scan

## Issue matrix and prioritization

Discovered servers trigger four issue conditions, each raised separately for repository, pipeline, and IDE discovery.

| Trigger condition                                          | Context                | Issue name                                                   | Severity |
| ---------------------------------------------------------- | ---------------------- | ------------------------------------------------------------ | -------- |
| **Status = Rejected**                                      | Repo, pipeline, or IDE | Rejected MCP Server name is in use …                         | Critical |
| **Dangerous capability**                                   | Repo, pipeline, or IDE | MCP Server name with Dangerous Capability Request detected … | High     |
| **Status = Pending**                                       | Repo, pipeline, or IDE | Unapproved MCP Server name is in use …                       | Low      |
| **Archived risk factor (catalog-recognized servers only)** | Repo, pipeline, or IDE | Archived or Deprecated MCP Server name detected …            | Critical |

The end of each issue name identifies where the server was found: the SCM repository, the CI/CD pipeline, or a developer's IDE.

### Triage priority

1. **Replace archived servers**: Remove archived or deprecated servers and replace them with a maintained alternative.
2. **Resolve rejected servers**: Remove rejected configurations from all assets listed on the Usage tab.
3. **Remediate dangerous capabilities**: Harden arguments or containerize host execution.
4. **Clear pending backlog**: Approve or reject unreviewed servers to eliminate low-severity issues.

## Verification of fixes and system limitations

* **Fix verification**: Changes are verified after the repository is re-scanned, or when Cortex CLI sends an updated IDE report. (Caveat: Unparseable files also disappear from the Usage tab; always verify valid JSON or YAML syntax in source control)
* **Scan cycle**: A status change takes effect in the inventory immediately. Issues are opened and closed by the next periodic scan (about every 12 hours). The inventory itself refreshes about every 6 hours
* **Key limitations**: Publisher verification and dependency vulnerabilities are not evaluated for MCP servers. Local file-path configurations cannot match catalog entries
