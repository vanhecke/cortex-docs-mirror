# Cursor
> Secure AI-generated code in Cursor with the Cortex AppSec MCP server.
Applies to: APPSEC
Other versions: CLOUD-PM `../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/cursor.md`; CLOUD-PM `../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/cursor/cursor.md`; CLOUD-RT `../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/cursor~cloud-rt.md`; XSIAM `../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/cursor.md`; XSIAM `../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/cursor/cursor.md`
src: application-security/code-security/ide/cursor

The Cortex AppSec integration for Cursor — the Cortex AppSec Model Context Protocol (MCP) server and the Cortex AppSec plugin — brings Palo Alto Networks Cortex Cloud Application Security controls directly into the Cursor AI development environment. By embedding secure-coding guidelines and malicious package checks into the AI agent's decision loop—and intercepting file writes with local scanning hooks—the integration enforces security policies before code reaches disk.

AI coding agents may generate code without awareness of enterprise security policies or open-source package safety. Catching security flaws during pull request reviews forces developers to context-switch and increases remediation costs. The integration addresses these risks with two components: the Cortex AppSec MCP server supplies secure-coding guidance and malicious package checks to the agent, and the Cortex AppSec plugin runs Cortex CLI scans on files the agent writes.

#### Core capabilities

* **Secure-coding guidelines** (**Agent MCP tool**: `get_security_context_plan`): Delivers global SAST rules to the agent at conversation startup to guide code generation
* **Malicious package prevention** (**Agent MCP tool:** `enrich_packages`): Checks open-source package dependencies against Cortex Cloud intelligence before they are added to project manifests
* **Pre-write interception (Pre-write CLI hook)**: Scans agent-generated files for exposed secrets and vulnerable dependencies (SCA) before they are written. When it finds something, it holds the write and reports the findings to the agent, and the developer decides whether to refactor or write anyway (macOS and Linux)
* **Infrastructure-as-code scanning (Post-write CLI hook)**: Conducts detective scans on IaC templates (such as Terraform or Kubernetes manifests) after content reaches disk

**Architecture reference**: For a detailed architectural diagram and comparison of agent reasoning tools versus file-system scanning hooks, see /

### Prerequisites and system requirements

Complete all setup requirements prior to configuring the MCP server in Cursor.

* Cortex Cloud license and API credentials:
* Active Cortex Cloud base license with Application Security entitlements
* An API key with the Standard security level and a role that has the CLITool View (read-only) permission. The API key form defaults to Advanced; select Standard before you generate the key. The integration sends the raw key in the Authorization header, and Advanced keys require a hashed value instead
* API Key ID (x-xdr-auth-id / CORTEX\_KEY\_ID)
* The API Base URL copied from the Cortex Cloud console
* Workstation operating system: macOS or Linux. (The file scanning hooks do not support Windows. Because hooks fail closed in Cursor, installing the plugin on Windows blocks all agent file writes
* CLI and IDE tooling:
* Cursor IDE installed with Model Context Protocol support
* Cortex CLI (cortexcli) installed locally and available in the system PATH. The file scanning hooks run cortexcli from PATH. For more information, see [https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cli/cortex-cli](../../reference-and-developer-docs/about-cortex-cli.md)
* The cursor terminal command configured and available in PATH

#### Terminal launch requirement

The Cortex AppSec plugin's MCP server and file scanning hooks read authentication credentials only from environment variables (CORTEX\_API\_BASE\_URL, CORTEX\_API\_KEY, and CORTEX\_KEY\_ID).

Cursor must be launched from a terminal using cursor . after exporting these variables. Launching Cursor from the OS desktop UI or Dock prevents the hooks from inheriting shell environment variables, causing hooks to fail closed and block all agent file writes.

## Installation and configuration guide

The Cortex AppSec plugin installs both parts of the integration: the MCP server and the file scanning hooks. Both read credentials from environment variables. Complete Step 1 and Step 2 below.

#### Where the configuration is stored

The integration stores its configuration in the following places:

* Credentials: the three environment variables CORTEX\_API\_BASE\_URL, CORTEX\_API\_KEY, and CORTEX\_KEY\_ID (see Prerequisites), exported in your shell profile. The plugin's MCP server and file scanning hooks read them from the shell that launched Cursor, so launch Cursor with cursor .
* Plugin: installed once per Cursor installation. It adds the MCP server and the file scanning hooks
* Hook definitions, only if you add the hooks by hand: \~/.cursor/hooks.json. See Step 2.

## Step-by-step configuration setup

#### Step 1: Export credentials and launch Cursor

1. Export the environment variables in your terminal profile (\~/.zshrc or \~/.bashrc):

```
export CORTEX_API_BASE_URL="https://api-<tenant>.xdr.<region>.paloaltonetworks.com"
export CORTEX_API_KEY="<your-cortex-api-key>"
export CORTEX_KEY_ID="<your-cortex-api-key-id>"
```

#### Step 2: Install the Cortex AppSec plugin

The Cortex AppSec plugin adds the Cortex AppSec MCP server and the pre-write and post-write file scanning hooks, which run cortexcli on files the Cursor agent writes. The plugin is published from the AppSecMCP repository, so the install command and the marketplace listing use that name.

1. In the Cursor agent chat, run `/add-plugin appsecmcp`.\
   Alternatively, open **Settings > Plugins**, search for AppSecMCP, and select **Install**.
2. Restart Cursor from the terminal with `` `cursor .` `` so that the MCP server and the hooks pick up the credentials you exported in Step 1.
3. Run the verification steps below. Verification step 4 confirms that the pre-write hook is active.

If verification step 4 shows that the hooks are not active, add them by hand. Open or create `~/.cursor/hooks.json`, insert the following block, and restart Cursor with `cursor .`:

```
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "command": "bash -c 'CORTEX_HIDE_UPDATE_NOTICE=1 cortexcli --api-base-url \"$CORTEX_API_BASE_URL\" --api-key \"$CORTEX_API_KEY\" --api-key-id \"$CORTEX_KEY_ID\" code ai-hook --agent cursor --framework combined'",
        "matcher": "write_file|file_editor|edit_file|Write",
        "failClosed": true
      }
    ],
    "postToolUse": [
      {
        "command": "bash -c 'CORTEX_HIDE_UPDATE_NOTICE=1 cortexcli --api-base-url \"$CORTEX_API_BASE_URL\" --api-key \"$CORTEX_API_KEY\" --api-key-id \"$CORTEX_KEY_ID\" code ai-hook --agent cursor --framework iac'",
        "matcher": "write_file|file_editor|edit_file|Write",
        "failClosed": true
      }
    ]
  }
}
```

IMPORTANT: Keep `--agent cursor` in both commands. Cursor blocks a write only when the hook exits with code `2`, and only the Cursor adapter returns code `2` when it finds something. With `--agent claude-code`, Cursor allows writes that contain secrets. Keep "`failClosed": true` so that Cursor blocks the write when a hook cannot run, instead of writing unscanned content.

### Verify and test the integration

To confirm that both the MCP tools and file scanning hooks are fully functional, execute the following verification steps:

1. **Verify MCP connection**: Open **Cursor Settings** (**Settings > Tools and MCP**) and verify that the Cortex AppSec server reports a connected status with two callable tools listed. The plugin registers the server as `cortex-appsec`.
2. **Test SAST context plan**: In the Cursor agent chat, request: **"Retrieve the security context plan."** The agent should call `get_security_context_plan` and list secure-coding guidelines.
3. **Test package verification**: Request the agent to add a well-known open-source dependency (such as npm install lodash). The agent should call `enrich_packages` and verify the package against Cortex Cloud intelligence before editing manifest files.
4. **Test pre-write secret interception**: Ask the agent to create a test file in a scratch directory outside your repository containing an AWS documentation example key (such as AKIAIOSFODNN7EXAMPL3). Confirm that the pre-write hook blocks the file write, and that the agent reports the finding and asks whether to refactor or write anyway.
5. **Test normal file write**: Ask the agent to create a standard, harmless file. Confirm that the write succeeds without error.

### Next steps

Continue with the following resources:

* [real-world-usage-and-demo-walkthroughs](cursor/real-world-usage-and-demo-walkthroughs.md)
* [reference-a-shift-left-lifecycle-and-security-architecture](cursor/reference-a-shift-left-lifecycle-and-security-architecture.md)
* [reference-b-cursor-rule-template-.cursor-rules-cortex.mdc](cursor/reference-b-cursor-rule-template-.cursor-rules-cortex.mdc.md)
* [reference-c-enterprise-governance-and-operational-limitations](cursor/reference-c-enterprise-governance-and-operational-limitations.md)
* [reference-d-diagnostic-and-troubleshooting-matrix](cursor/reference-d-diagnostic-and-troubleshooting-matrix.md)
