---
description: Isolate an endpoint from the network in Cortex Cloud.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
---

# Isolate an endpoint

Isolating an endpoint contains a compromised device to block lateral movement across your network.

When an endpoint is isolated:

* Network traffic is restricted: All inbound and outbound connectivity stops except for communication with Cortex Cloud.
* Status updates: Cortex Cloud marks the endpoint status as Isolated once the agent applies the action.
* Upgrades are blocked: Agent upgrades are disabled to ensure the endpoint remains safely isolated.

When isolated, the endpoint will still allow:

* DHCP and HTTPS outgoing traffic for the root user
* DNS traffic

{% hint style="info" %}
IP-based file storage protocol traffic will also be blocked. This may affect endpoint functionality if it uses such mounts.
{% endhint %}

Network isolation is supported for endpoints that meet the following requirements:

| Operating System | Prerequisites                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows          | <ul><li>Agent 6.0 or later.</li><li>(VDI) Network isolation allow list in the agent settings profile is configured to ensure VDI sessions remain uninterrupted. For more information, see <a href="https://app.gitbook.com/s/FOhYBYLdbwpnbJgr6uaX/cortex-xdr-3.x-documentation/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles">Set up agent settings profiles</a>.</li></ul> |
| macOS            | <ul><li>Agent 7.3 or later.</li><li>macOS 10.15.4 or later.</li><li>Cortex Cloud Network extension is enabled on the endpoint.</li></ul><p>Network isolation on Mac endpoints does not terminate active connections that were initiated before the agent was installed on the endpoint.</p>                                                                                                                                                                                         |
| Linux            | <ul><li>iptables and ip6tables.</li><li>Agent 7.7 or later.</li><li><p>Linux kernel with the following enabled:</p><ul><li><code>CONFIG_NETFILTER</code></li><li><code>CONFIG_IP_NF_IPTABLES</code></li><li><code>CONFIG_IP_NF_MATCH_OWNER</code></li></ul></li><li>Network isolation allow list configured in the agent settings profile.</li></ul><p>Network isolation on Linux endpoints is based on the defined IP addresses and ports.</p>                                     |
| iOS              | Supported by Cortex XDR agent for iOS 9.1 or later. This feature is only available on supervised iOS devices where the Network Shield is enabled.                                                                                                                                                                                                                                                                                                                                   |

### Isolate an endpoint in Cortex Cloud

1. Go to I**nvestigation & Response → Response → Action Center**, click **Create Action,** and select **Isolate**. You can also start from **Action Center → Isolated Endpoints** (**Create action**), or go to **Inventory → Endpoints → All Endpoints**, right-click one or more endpoints, and select **Security operations → Isolate endpoint**.
2.  Enter a **Comment** to provide additional background or other information that explains why you isolated the endpoint.

    After you isolate an endpoint, the **Isolation Comment** appears on the **Action Center → Isolated Endpoints** page. To change it, right-click the endpoint and select **Edit isolation comment**.
3. Click **Next**.
4. Select the target endpoint that you want to isolate from your network. If needed, filter the list of endpoints.
5. Click **Next**.
6.  Review the action summary and click **Done** when finished.

    In the next heartbeat, the agent will receive the isolation request from Cortex Cloud.
7. To track the status, go to **Action Center**. In the side panel, under **Applied Actions**, select **Isolated Endpoints**. If the endpoint hasn't been isolated yet (Pending Isolation status), you can cancel the action. Go to **Action Center → All Actions**, right-click the isolate action, and select **Cancel isolate**.

{% hint style="info" %}
If file system operations become unresponsive during isolation, such as being unable to list folder contents, unmount the mounted network shares.
{% endhint %}

#### Cancel endpoint isolation in Cortex Cloud <a href="#cancel-endpoint-isolation-in-cortex-xsiam" id="cancel-endpoint-isolation-in-cortex-xsiam"></a>

After you remediate the endpoint, cancel endpoint isolation to resume normal communication.

1. Do one of the following:
   1. Go to I**nvestigation & Response → Response → Action Center → Isolated Endpoints**, right-click the endpoint, and select **Cancel endpoint isolation.**
   2. In **Inventory → Endpoints → All Endpoints**, right-click the endpoint and select **Security operations → Cancel endpoint isolation**.

The endpoint shows a pending status until the agent receives the request in the next heartbeat. After the agent carries out the request, the endpoint no longer shows the **Isolated** status.
