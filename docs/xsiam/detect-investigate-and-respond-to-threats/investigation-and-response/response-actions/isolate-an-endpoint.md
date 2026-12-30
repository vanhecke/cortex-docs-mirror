# Isolate an endpoint

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Response actions > Isolate an endpoint
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/response-actions/isolate-an-endpoint
Products: cortex-xsiam
Summary: Isolate compromised endpoints to contain threats and protect your network with Cortex XSIAM.
Isolating an endpoint contains a compromised device to block lateral movement across your network.

When an endpoint is isolated:

* Network traffic is restricted: All inbound and outbound connectivity stops except for communication with Cortex XSIAM.
* Status updates: Cortex XSIAM marks the endpoint status as Isolated once the agent applies the action.
* Upgrades are blocked: Agent upgrades are disabled to ensure the endpoint remains safely isolated.

When isolated, the endpoint will still allow:

* DHCP and HTTPS outgoing traffic for the root user
* DNS traffic

> **Note:** IP-based file storage protocol traffic will also be blocked. This may affect endpoint functionality if the endpoint uses such mounts.

### Network isolation requirements

Network isolation is supported for endpoints that meet the following requirements:

- Windows: Agent 6.0 or later.
- Windows: (VDI) Network isolation allow list in the agent settings profile is configured to ensure VDI sessions remain uninterrupted. For more information, see [Set up agent settings profiles](../../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md).
- macOS: Agent 7.3 or later.
- macOS: macOS 10.15.4 or later.
- macOS: Cortex XSIAM Network extension is enabled on the endpoint.
- Linux: iptables and ip6tables.
- Linux: Agent 7.7 or later.
- Linux: Linux kernel with the following enabled: - `CONFIG_NETFILTER` - `CONFIG_IP_NF_IPTABLES` - `CONFIG_IP_NF_MATCH_OWNER`
- Linux: `CONFIG_NETFILTER`
- Linux: `CONFIG_IP_NF_IPTABLES`
- Linux: `CONFIG_IP_NF_MATCH_OWNER`
- Linux: Network isolation allow list configured in the agent settings profile.
- iOS: Supported by Cortex XDR agent for iOS 9.1 or later. This feature is only available on supervised iOS devices where the Network Shield is enabled.

### Isolate an endpoint in Cortex XSIAM

1. Go to I**nvestigation & Response → Response → Action Center**, click **Create Action,** and select **Isolate**.\
   You can also start from **Action Center → Isolated Endpoints** (**Create action**), or go to **Inventory → Endpoints → All Endpoints**, right-click one or more endpoints, and select **Security operations → Isolate endpoint**.
2.  Enter a **Comment** to provide additional background or other information that explains why you isolated the endpoint.

    After you isolate an endpoint, the **Isolation Comment** appears on the **Action Center → Isolated Endpoints** page. To change it, right-click the endpoint and select **Edit isolation comment**.
3. Click **Next**.
4. Select the target endpoint that you want to isolate from your network.\
   If needed, filter the list of endpoints.
5. Click **Next**.
6.  Review the action summary and click **Done** when finished.

    In the next heartbeat, the agent will receive the isolation request from Cortex XSIAM.
7. To track the status, go to **Action Center**. In the side panel, under **Applied Actions**, select **Isolated Endpoints**.\
   If the endpoint hasn't been isolated yet (Pending Isolation status), you can cancel the action. Go to **Action Center → All Actions**, right-click the isolate action, and select **Cancel isolate**.

> **Note:** If file system operations become unresponsive during isolation, such as being unable to list folder contents, unmount the mounted network shares.

### Cancel endpoint isolation in Cortex XSIAM

After you remediate the endpoint, cancel endpoint isolation to resume normal communication.

1. Do one of the following:
   1. Go to I**nvestigation & Response → Response → Action Center → Isolated Endpoints**, right-click the endpoint, and select **Cancel endpoint isolation.**
   2. In **Inventory → Endpoints → All Endpoints**, right-click the endpoint and select **Security operations → Cancel endpoint isolation**.

The endpoint shows a pending status until the agent receives the request in the next heartbeat. After the agent carries out the request, the endpoint no longer shows the **Isolated** status.
