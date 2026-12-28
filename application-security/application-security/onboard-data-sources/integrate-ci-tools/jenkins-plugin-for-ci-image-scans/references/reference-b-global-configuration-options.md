---
description: Controller-wide Cortex Cloud options under Manage Jenkins > System.
tags:
  - cortex-cloud
  - appsec
---

# Reference B: Global configuration options

Options in the Cortex Cloud section under **Manage Jenkins > System**. These options apply to every job on the Jenkins controller.

| **Field label**     | **Description**                                                                                                                                                                                                                                                                                                       | **Default**                              |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| API base URL        | Tenant API base URL. Must be HTTPS and must resolve to a public tenant address. Required                                                                                                                                                                                                                              | —                                        |
| API key             | Cortex Cloud API key. Stored encrypted and never rendered back in plain text. Required                                                                                                                                                                                                                                | —                                        |
| API key ID          | Numeric Cortex Cloud API key ID. A non-numeric value produces a warning but does not block saving. Required                                                                                                                                                                                                           | —                                        |
| CLI path (optional) | Absolute path to a pre-installed Cortex Unified CLI binary on the agent. A path that does not exist falls back to automatic download. Under Advanced                                                                                                                                                                  | Blank — download and cache automatically |
| Debug logging       | Writes the Cortex Unified CLI command line to the build log for every scan, and the scan output for scans that exit with code `0`. The scan output for a non-zero exit code, and any error output from the Cortex Unified CLI, are always written. Credentials are never part of the command line. Under **Advanced** | Cleared                                  |

### How the plugin resolves the Cortex Unified CLI binary

The plugin resolves the binary on each agent in this order:

1. The path in CLI path (optional), when the path exists on the agent.
2. A previously cached binary on the agent whose checksum matches the checksum the tenant reports.
3. A fresh download from the tenant, verified against the tenant checksum, marked executable, and cached for later builds.\
   \
   The plugin caches the binary as `cortexcli` (`cortexcli.exe` on Windows) in the `caches/cortexcli` directory under the agent's root directory, or under the build workspace when the agent root directory cannot be determined. To force a fresh download on an agent, delete the cached binary from that directory.

The Cortex Unified CLI is a self-contained binary, so the agent requires no Java runtime.

<br>
