# Monitor agent operational status

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Manage endpoint protection > Monitor agent operational status
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/monitor-agent-operational-status
Products: cortex-xdr
From the Cortex XDR management console, you have full visibility into the XDR agent operational status on the endpoint, which indicates whether the agent is providing protection according to its predefined security policies and profiles. By observing the operational status on the endpoint, you can identify when the agent may suffer from a technical issue or misconfiguration that interferes with the agent’s protection capabilities or interaction with Cortex XDR and other applications. The XDR agent reports the operational status as follows:

* **Protected**: Indicates that the XDR agent is running as configured and did not report any exceptions to Cortex XDR.
* **Partially protected**: Indicates that the XDR agent reported one or more exceptions to Cortex XDR.
* **Unprotected**: Indicates the XDR agent is not enforcing protection on the endpoint.
* **Local Resource Impact**: indicates that the XDR agent machine resources currently available for use, are not enough for the agent to operate smoothly.

You can monitor the Cortex XDR agent **Operational Status** in **Endpoints** → **All Endpoints**. If the **Operational Status** field is missing, add it.

The operational status that the agent reports varies according to the exceptions reported by the XDR agent.

- **Protected**: Agents with the Targeted agent type always report Protected, because they don't run malware or exploit protection. To see which endpoints run the Targeted agent type, use the **Agent Type** field in **All Endpoints**.
- **Protected**: Notifications permission
- **Protected**: Background app refresh permission
- **Protected**: The Cortex XDR widget is in use on the home screen. When the Network Shield is disabled, the Cortex XDR widget is required. The widget is mandatory on unsupervised devices.
- **Partially protected**: XDR data collection is not running, or not set
- **Partially protected**: Behavioral threat protection is not running
- **Partially protected**: Malware protection is not running
- **Partially protected**: Exploit protection is not running
- **Partially protected**: Operating system adaptive mode*
- **Partially protected**: XDR Data Collection is not running, or not set
- **Partially protected**: Behavioral threat protection is not running
- **Partially protected**: Malware protection is not running
- **Partially protected**: Exploit protection is not running
- **Partially protected**: Kernel module not loaded**
- **Partially protected**: Kernel module compatible but not loaded**
- **Partially protected**: Kernel version not compatible**
- **Partially protected**: XDR Data Collection is not running, or not set
- **Partially protected**: Behavioral threat protection is not running
- **Partially protected**: Anti-malware flow is asynchronous
- **Partially protected**: Malware protection is not running
- **Partially protected**: Exploit protection is not running
- **Partially protected**: The device is not fully protected, because some, but not all, of the configuration and permission requirements are fulfilled
> Any of the listed items could lead to a partially protected state. Refer to the Cortex XDR management console for specific reasons for the state.
 |
| **Unprotected**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Windows, Mac, and Linux:
- Behavioral threat protection and Malware protection are not running
- Exploit protection and malware protection are not running
- The content is unavailable.
iOS:
- Configurations might be incorrect
- The required permissions might not be enabled
Android:
- The device is not fully protected, because communication between the device and the tenant has been inactive for three or more hours
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| **Local Resource Impact**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Windows, Mac, Linux
- Machine CPU impact on the agent operation
- Machine memory impact on the agent operation
In addition to the status, either one of the following sub-statuses appear:
- Low local available memory
- No local available memory
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| > **Warning:**
> **Caution**
> Status can have the following implications on the endpoint:
> - *(`Status`): The exploit protection module is not running.
> - **(`Status`): - XDR data collection is not running - Behavioral threat protection is not running - Anti-malware flow is asynchronous - Local privilege escalation protection is asynchronous
 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
