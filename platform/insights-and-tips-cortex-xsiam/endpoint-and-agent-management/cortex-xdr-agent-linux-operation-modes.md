# Cortex XDR Agent Linux operation modes
> Compare Cortex XDR agent Kernel Mode and User Space (eBPF) operation modes for Linux endpoints in Cortex.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../insights-and-tips-cortex-xdr/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-linux-operation-modes.md`
src: cortex-xsiam/insights-and-tips-cortex-xsiam/endpoint-and-agent-management/cortex-xdr-agent-linux-operation-modes, cortex-cloud-runtime-security/insights-and-tips-cortex-cloud/endpoint-and-cortex-xdr-agent-management/cortex-xdr-agent-linux-operation-modes

The Cortex XDR agent combines lightweight kernel-level visibility, user-space processing, and cloud analysis. Heavy analysis, such as WildFire sandboxing and analytics baselining, runs in the cloud, not on the endpoint.

On Linux, you choose how the agent collects data and enforces protection.

| | Kernel Mode | User Space (eBPF) |
|---|---|---|
| How it works | Loads a kernel module compatible with the endpoint kernel | Uses eBPF; no Cortex kernel module is loaded |
| Exploit and malware protection, EDR data collection | ✅ Yes | ✅ Yes |
| Kernel integrity monitoring, kernel module examination, local privilege escalation protection | ✅ Yes | ❌ No |
| Requirements | Supported kernel module for your distribution. With UEFI Secure Boot, enroll the Cortex certificate. | Agent 7.7 or later and Linux kernel 5.0 or later |

To use eBPF, set **Agent Operation Mode** to **User Space** in the Linux Agent Settings profile. You can also configure Kernel Mode agents to fall back to User Space when a compatible kernel module isn't available. If neither mode's requirements are met, the agent runs in asynchronous mode.

[only XSIAM]

For hardware and package requirements, see the Linux requirements in the [Cortex XDR agent documentation](../../readme~k8s.md).

[/only]

[only CLOUD-RT]

For hardware and package requirements, see the Linux requirements in the Cortex XDR agent documentation.

[/only]
