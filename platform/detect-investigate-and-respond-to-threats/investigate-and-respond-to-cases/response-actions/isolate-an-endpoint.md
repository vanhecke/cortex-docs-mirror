# Isolate an endpoint
> Isolate an endpoint to contain potential threats in Cortex.
Applies to: XDR CLOUD-RT
Other versions: XSIAM `../../investigation-and-response/response-actions/isolate-an-endpoint.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/response-actions/isolate-an-endpoint, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/response-actions/isolate-an-endpoint

Isolating an endpoint contains a compromised device to block lateral movement across your network.

When an endpoint is isolated:

* Network traffic is restricted: All inbound and outbound connectivity stops except for communication with Cortex.
* Status updates: Cortex marks the endpoint status as Isolated once the agent applies the action.
* Upgrades are blocked: Agent upgrades are disabled to ensure the endpoint remains safely isolated.

When isolated, the endpoint will still allow:

* DHCP and HTTPS outgoing traffic for the root user
* DNS traffic

[only XDR]

**Note:**
IP-based file storage protocol traffic will also be blocked. This may affect endpoint functionality if the endpoint uses such mounts.

### Network isolation requirements

[/only]

[only CLOUD-RT]

**Note:**
IP-based file storage protocol traffic will also be blocked. This may affect endpoint functionality if it uses such mounts.

[/only]

Network isolation is supported for endpoints that meet the following requirements:

| Operating System | Prerequisites |
|---|---|
| Windows |

- Agent 6.0 or later.

[only XDR]

- (VDI) Network isolation allow list in the agent settings profile is configured to ensure VDI sessions remain uninterrupted. For more information, see [Set up agent settings profiles](../../../protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md).

[/only]

[only CLOUD-RT]

- (VDI) Network isolation allow list in the agent settings profile is configured to ensure VDI sessions remain uninterrupted. For more information, see Set up agent settings profiles.

[/only]

|
| macOS |

- Agent 7.3 or later.

- macOS 10.15.4 or later.

- Cortex Network extension is enabled on the endpoint.

Network isolation on Mac endpoints does not terminate active connections that were initiated before the agent was installed on the endpoint.
|
| Linux |

- iptables and ip6tables.

- Agent 7.7 or later.

- Linux kernel with the following enabled:

- `CONFIG_NETFILTER`

- `CONFIG_IP_NF_IPTABLES`

- `CONFIG_IP_NF_MATCH_OWNER`

- Network isolation allow list configured in the agent settings profile.

Network isolation on Linux endpoints is based on the defined IP addresses and ports.
|
| iOS | Supported by the Cortex XDR agent on iOS 9.1 or later. This feature is only available on supervised iOS devices where the Network Shield is enabled. |

### Isolate an endpoint in Cortex

[only XDR]

1. Go to I**nvestigation & Response → Response → Action Center**, click **Create Action,** and select **Isolate**.\
   You can also start from **Action Center → Isolated Endpoints** (**Create action**), or go to **Inventory → Endpoints → All Endpoints**, right-click one or more endpoints, and select **Security operations → Isolate endpoint**.
2.  Enter a **Comment** to provide additional background or other information that explains why you isolated the endpoint.

    After you isolate an endpoint, the **Isolation Comment** appears on the **Action Center → Isolated Endpoints** page. To change it, right-click the endpoint and select **Edit isolation comment**.
3. Click **Next**.
4. Select the target endpoint that you want to isolate from your network.\
   If needed, filter the list of endpoints.
5. Click **Next**.
6.  Review the action summary and click **Done** when finished.

    In the next heartbeat, the agent will receive the isolation request from Cortex XDR.
7. To track the status, go to **Action Center**. In the side panel, under **Applied Actions**, select **Isolated Endpoints**.\
   If the endpoint hasn't been isolated yet (Pending Isolation status), you can cancel the action. Go to **Action Center → All Actions**, right-click the isolate action, and select **Cancel isolate**.

**Note:**
If file system operations become unresponsive during isolation, such as being unable to list folder content, unmount the mounted network shares.

[/only]

[only CLOUD-RT]

1. Go to I**nvestigation & Response → Response → Action Center**, click **Create Action,** and select **Isolate**. You can also start from **Action Center → Isolated Endpoints** (**Create action**), or go to **Inventory → Endpoints → All Endpoints**, right-click one or more endpoints, and select **Security operations → Isolate endpoint**.
2.  Enter a **Comment** to provide additional background or other information that explains why you isolated the endpoint.

    After you isolate an endpoint, the **Isolation Comment** appears on the **Action Center → Isolated Endpoints** page. To change it, right-click the endpoint and select **Edit isolation comment**.
3. Click **Next**.
4. Select the target endpoint that you want to isolate from your network. If needed, filter the list of endpoints.
5. Click **Next**.
6.  Review the action summary and click **Done** when finished.

    In the next heartbeat, the agent will receive the isolation request from Cortex Cloud.
7. To track the status, go to **Action Center**. In the side panel, under **Applied Actions**, select **Isolated Endpoints**. If the endpoint hasn't been isolated yet (Pending Isolation status), you can cancel the action. Go to **Action Center → All Actions**, right-click the isolate action, and select **Cancel isolate**.

**Note:**
If file system operations become unresponsive during isolation, such as being unable to list folder contents, unmount the mounted network shares.

[/only]

### Cancel endpoint isolation in Cortex

After you remediate the endpoint, cancel endpoint isolation to resume normal communication.

1. Do one of the following:
   1. Go to I**nvestigation & Response → Response → Action Center → Isolated Endpoints**, right-click the endpoint, and select **Cancel endpoint isolation.**
   2. In **Inventory → Endpoints → All Endpoints**, right-click the endpoint and select **Security operations → Cancel endpoint isolation**.

The endpoint shows a pending status until the agent receives the request in the next heartbeat. After the agent carries out the request, the endpoint no longer shows the **Isolated** status.
