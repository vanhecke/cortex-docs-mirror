---
description: How the Jenkins plugin stores and protects credentials.
tags:
  - cortex-cloud
  - appsec
---

# Reference G: How the plugin protects credentials

| Control                             | Behavior                                                                                                                                                                                                                    |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Encrypted storage                   | Jenkins stores the API key as an encrypted secret and never renders the API key back to the configuration form in plain text                                                                                                |
| No credentials in process arguments | The plugin passes the API base URL, API key, and API key ID to the Cortex Unified CLI as environment variables, never as command-line arguments, so the credentials cannot be read from a process listing on the agent      |
| Build log masking                   | The plugin replaces every occurrence of a known secret in captured scan output with \*\*\*\* before writing the output to the build log                                                                                     |
| Mandatory integrity verification    | The plugin verifies the downloaded Cortex Unified CLI binary against a checksum supplied by the tenant. A missing checksum or an unrecognized checksum format is a hard error, and the plugin refuses to execute the binary |
| HTTPS-only down load                | The plugin downloads the Cortex Unified CLI only over HTTPS. When the tenant returns a download link that is not HTTPS, the plugin refuses the download and fails the build                                                 |
| Restricted URL targets              | The configuration form rejects an API base URL that is not HTTPS, and rejects loopback, link-local, and private or internal addresses                                                                                       |
| Permission-gated connection test    | Test Connection accepts POST requests only and requires the Overall/Administer permission, so a stored secret cannot be probed with a crafted request                                                                       |
