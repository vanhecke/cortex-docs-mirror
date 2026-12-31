# Endpoint isolation and live terminal
> Isolate endpoints and investigate them with Live Terminal in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/endpoint-isolation-and-live-terminal, cortex-xdr/insights-and-tips-cortex-xdr/endpoint-and-cortex-xdr-agent-management/endpoint-isolation-and-live-terminal, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/endpoint-isolation-and-live-terminal

### Isolate an endpoint

Isolation blocks all network traffic on the endpoint except communication with Cortex. This stops lateral movement and data exfiltration while you keep full control of the agent. DHCP and DNS remain allowed.

[only XSIAM]

| Platform | Requirements |
|---|---|
| Windows | XDR Agent 6.0 or later. VDI requires an isolation allow list. |
| macOS | XDR Agent 7.3 or later and macOS 10.15.4 or later. The Cortex network extension must be enabled. |
| Linux | XDR Agent 7.7 or later, `iptables` and `ip6tables`, required kernel options, and an isolation allow list |
| iOS | XDR Agent 9.1 or later on supervised devices with Network Shield enabled. Android is not supported. |

Isolate an endpoint manually from the endpoint, issue, or case, or automatically from a playbook or automation rule. The request reaches the XDR agent at its next heartbeat. Isolated endpoints can't receive XDR agent upgrades. See [Isolate an endpoint](../../detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/isolate-an-endpoint.md).

**Note:**
XDR agents can request endpoint isolation.

Keep isolation actions sensitive so that an analyst approves each request.

[/only]

[only XDR CLOUD-RT]

| Platform | Requirements |
|---|---|
| Windows | Agent 6.0 or later. VDI requires an isolation allow list. |
| macOS | Agent 7.3 or later and macOS 10.15.4 or later. The Cortex network extension must be enabled. |
| Linux | Agent 7.7 or later, `iptables` and `ip6tables`, required kernel options, and an isolation allow list |
| iOS | Agent 9.1 or later on supervised devices with Network Shield enabled. Android is not supported. |

[/only]

[only XDR]

Isolate an endpoint manually from the endpoint, issue, or case, or automatically from a playbook or automation rule. The request reaches the agent at its next heartbeat. Isolated endpoints can't receive agent upgrades. See Isolate an endpoint.

[/only]

[only CLOUD-RT]

Isolate an endpoint manually from the endpoint, issue, or case, or automatically from a playbook or automation rule. The request reaches the agent at its next heartbeat. Isolated endpoints can't receive agent upgrades. See [Isolate an endpoint](../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/response-actions/isolate-an-endpoint.md).

[/only]

### Investigate with Live Terminal

Live Terminal opens a secure remote session to the endpoint, with no third-party remote-access tool required.

[only XSIAM]

* **File Explorer:** Browse, download, delete, or move files, and check file hashes and verdicts. Network drives are not supported.
* **Task Manager:** View processes and terminate, suspend, or resume processes or process trees.
* **Command Line:** Run operating-system commands and scripts. Each command runs independently.
* **Python:** Run Python 3 commands and scripts.
* **File transfer:** Download files up to 200 MB and upload files up to 40 MB.

Live Terminal commands are recorded in the management audit log. See [Initiate a Live Terminal session](../../detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/initiate-a-live-terminal-session.md).

[/only]

[only XDR CLOUD-RT]

* **File Explorer:** Browse, download, delete, or move files, and check file hashes and verdicts. Network drives are not supported.
* **Task Manager:** View processes, and terminate, suspend, or resume processes or process trees.
* **Command Line:** Run operating-system commands and scripts. Each command runs independently.
* **Python:** Run Python 3 commands and scripts.
* **File transfer:** Download files up to 200 MB and upload files up to 40 MB.

[/only]

[only XDR]

Live Terminal commands are recorded in the management audit log. See Initiate a Live Terminal session.

[/only]

[only CLOUD-RT]

Live Terminal commands are recorded in the management audit log. See [Initiate a Live Terminal session](../../detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/initiate-a-live-terminal-session.md).

[/only]

### Other response actions

[only XSIAM]

You can also run scripts, scan for malware, search for and destroy files, and quarantine or restore files. See [Remediation actions](../security-operations-and-response/remediation-actions.md).

[/only]

[only XDR CLOUD-RT]

You can also run scripts, scan for malware, search for and destroy files, and quarantine or restore files.

[/only]
