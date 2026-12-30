# Host firewall overview

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Security operations and response > Host firewall overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/security-operations-and-response/host-firewall-overview
Products: cortex-xsiam
Summary: Configure and manage the Cortex XSIAM host firewall through the Cortex XDR agent, including rules and location-based policies.
The Cortex XDR agent includes a host firewall. You manage endpoint firewall policy centrally from Cortex XSIAM, without a separate firewall agent.

### What you can configure

* **Action:** Allow or Block.
* **Direction:** Inbound, Outbound, or Both.
* **Protocol:** TCP, UDP, ICMPv4, ICMPv6, or a custom protocol number.
* **Addresses and ports:** Local and remote IP addresses or ranges, and ports.
* **Application:** Limit a rule to specific applications or services. Options depend on the platform.
* **Location:** Use separate **Internal** and **External** rule groups, depending on whether the endpoint is on your corporate network.

Rules are organized into rule groups and enforced in priority order, from top to bottom.

### Location-based rules

To apply different rules on and off the corporate network, enable **network location configuration** in the Agent Settings profile, and enable **Location Based** in the host firewall profile. The agent re-evaluates its location at each heartbeat and when it detects a network change. If **Location Based** is disabled, the internal rules apply everywhere.

> **Warning:** On Windows, enforcing Cortex host firewall rules takes control from Windows Firewall. On macOS, disabling or removing the Cortex host firewall policy also disables the system firewall.

See [Host firewall](../../reference-and-developer-docs/role-based-access-control/inventory-agent-permissions/host-firewall.md), [Host firewall for Windows](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/harden-endpoint-security/host-firewall/host-firewall-for-windows.md), and [Host firewall for macOS](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/harden-endpoint-security/host-firewall/host-firewall-for-macos.md).
