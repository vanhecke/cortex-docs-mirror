---
tags:
  - cortex-xdr-agent
---

# Addressed Issues

The following issues have been resolved in this release.

| ISSUE       | PLATFORM | DESCRIPTION                                                                                                                          |
| ----------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| CPATR-41492 | Windows  | Fixed an issue where Cortex XDR agent may keep a file handle open indefinitely, potentially blocking deletion of the file or folder. |
| CPATR-41067 | General  | Fixed an issue to improve the Cortex XDR agent stability posture.                                                                    |
| CPATR-41047 | Windows  | Fixed an issue where Microsoft Word or Excel may freeze when saving documents if on-write malware scanning is enabled.               |
| CPATR-40981 | Windows  | Fixed an issue where security event reports could be delayed after a failed send attempt.                                            |
| CPATR-40923 | CaaS     | Fixed an issue to improve CaaS workload agent compatibility with Alpine Linux (musl-based) base images.                              |
| CPATR-40846 | Windows  | Fixed an issue where third-party VPN solutions that use older OPSWAT OESIS framework builds may not detect the Host Firewall status. |
| CPATR-40806 | Windows  | Fixed an issue to improve Cortex XDR agent stability.                                                                                |
| CPATR-40775 | General  | Fixed an issue where previously queued EDR data archives may fail to upload after a configuration change.                            |
| CPATR-40774 | Windows  | Fixed an issue to improve the timing of agent upgrade retries.                                                                       |
| CPATR-40759 | macOS    | Fixed an issue where the agent's protection status could change to disabled after a macOS upgrade.                                   |
| CPATR-40747 | Linux    | Fixed an issue to improve the agent stability and security posture.                                                                  |
| CPATR-40589 | Linux    | Fixed an issue to improve the agent stability and security posture.                                                                  |
| CPATR-40465 | CaaS     | Fixed an issue to improve performance of the Cortex XDR agent on Alpine Linux running workloads that fork child processes.           |
| CPATR-40401 | Linux    | Fixed an issue to improve Cortex XDR agent performance.                                                                              |
| CPATR-40353 | Linux    | Fixed an issue where the Cortex XDR agent may send incomplete security events when switching between synchronous protection modes.   |
| CPATR-40283 | Linux    | Fixed an issue where the agent's service resource limits may affect other services on hosts using cgroup v1.                         |
| CPATR-40261 | Windows  | Fixed an issue where a content component may not be extracted after upgrading from an agent version earlier than 9.3.                |
| CPATR-40179 | Windows  | Fixed an issue to improve the Cortex XDR agent stability posture.                                                                    |
| CPATR-40117 | General  | Fixed an issue where the browser data security extension may affect websites that use the Osano consent manager.                     |
| CPATR-40064 | General  | Fixed an issue where endpoints may connect to cloud instance metadata endpoints even after cloud metadata collection was disabled.   |
| CPATR-39998 | macOS    | Fixed an issue to improve the agent stability and security posture.                                                                  |
| CPATR-39904 | Linux    | Fixed an issue where behavioral detection rules could trigger on events that did not match the rule logic.                           |
| CPATR-39469 | General  | Fixed an issue where the agent may freeze during policy recalculation.                                                               |
| CPATR-39456 | macOS    | Fixed an issue to improve the Cortex XDR agent security posture.                                                                     |
| CPATR-39415 | General  | Fixed an issue where the agent may stay disconnected from the server after a failed re-registration attempt.                         |
| CPATR-39301 | Linux    | Fixed an issue where a process may cause a race condition in certain rare scenarios.                                                 |
| CPATR-39230 | Linux    | Fixed an issue to improve the Cortex XDR agent stability posture.                                                                    |
| CPATR-39229 | Linux    | Fixed an issue to prevent an agent log file under \`/var/log/traps\` from being created with permissions that are too broad.         |
| CPATR-39184 | Linux    | Fixed an issue where full and scheduled malware scans could fail to finish on hosts with large excluded directory trees.             |
| CPATR-39155 | Windows  | Fixed an issue to improve the Cortex XDR performance posture.                                                                        |
| CPATR-38942 | Linux    | Fixed an issue to improve the Adaptive Policy feature.                                                                               |
| CPATR-38800 | General  | Fixed an issue to improve the performance of the unified malware scanner.                                                            |
| CPATR-38179 | Windows  | Fixed an issue where volume mount and unmount events may not be generated on newer Windows versions.                                 |
| CPATR-37015 | Windows  | Fixed an issue to improve deep packet inspection performance.                                                                        |
| CPATR-36584 | General  | Fixed an issue where a malware scan that is interrupted may not be able to resume.                                                   |
| CPATR-35610 | General  | Fixed an issue where the Cortex XDR agent may delay a system shutdown.                                                               |
| CPATR-35601 | Windows  | Fixed an issue that may occur when using the image tracking component on Windows Server 2019.                                        |
