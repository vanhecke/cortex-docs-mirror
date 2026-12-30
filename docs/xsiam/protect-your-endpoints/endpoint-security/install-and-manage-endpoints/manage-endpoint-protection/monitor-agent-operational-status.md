# Monitor agent operational status

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Manage endpoint protection > Monitor agent operational status
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/monitor-agent-operational-status
Products: cortex-xsiam
Summary: Monitor Cortex XSIAM agent operational status across managed endpoints.
In Cortex XSIAM, you have full visibility into the Cortex XDR agent operational status on the endpoint, which indicates whether the agent is protecting according to its predefined security policies and profiles. By observing the operational status on the endpoint, you can identify when the agent may suffer from a technical issue or misconfiguration that interferes with the agent’s protection capabilities or interaction with Cortex XDR and other applications. The Cortex XDR agent reports the operational status as follows:

* **Protected**: Indicates that the Cortex XDR agent is running as configured and did not report any exceptions to Cortex XDR.
* **Partially protected**: Indicates that the Cortex XDR agent reported one or more exceptions to Cortex XDR.
* **Unprotected**: Indicates that the Cortex XDR agent is not enforcing protection on the endpoint.
* **Local Resource Impact**: Indicates that the Cortex XDR agent machine resources currently available for use are not enough for the agent to operate smoothly.

You can monitor the Cortex XDR agent Operational Status in Inventory → Endpoints → All Endpoints. If the Operational Status field is missing, add it.

The operational status that the agent reports varies according to the exceptions reported by the XDR agent.

- Protected: Notifications permission
- Protected: Background app refresh permission
- Protected: The Cortex XDR widget is in use on the home screen. When the Network Shield is disabled, the Cortex XDR widget is required. The widget is mandatory on unsupervised devices.
- Partially protected: XDR data collection is not running, or not set
- Partially protected: Behavioral threat protection is not running
- Partially protected: Malware protection is not running
- Partially protected: Exploit protection is not running
- Partially protected: Operating system adaptive mode*
- Partially protected: XDR Data Collection is not running, or not set
- Partially protected: Behavioral threat protection is not running
- Partially protected: Malware protection is not running
- Partially protected: Exploit protection is not running
- Partially protected: Kernel module not loaded**
- Partially protected: Kernel module compatible but not loaded**
- Partially protected: Kernel version not compatible**
- Partially protected: XDR Data Collection is not running, or not set
- Partially protected: Behavioral threat protection is not running
- Partially protected: Anti-malware flow is asynchronous
- Partially protected: Malware protection is not running
- Partially protected: Exploit protection is not running
- Partially protected: The device is not fully protected, because some, but not all, of the configuration and permission requirements are fulfilled
- Unprotected: Behavioral threat protection and Malware protection are not running
- Unprotected: Exploit protection and malware protection are not running
- Unprotected: The content is unavailable
- Unprotected: Configurations might be incorrect
- Unprotected: The required permissions might not be enabled
- Unprotected: The device is not fully protected, because communication between the device and the tenant has been inactive for three or more hours
- Local Resource Impact: Machine CPU impact on the agent operation
- Local Resource Impact: Machine memory impact on the agent operation
- Local Resource Impact: Low local available memory
- Local Resource Impact: No local available memory

> **Warning:** Status can have the following implications on the endpoint:
>
> **Warning:** * \*(`Status`): The exploit protection module is not running.
> * \*\*(`Status`):
> **Warning:** * XDR data collection is not running
> * Behavioral threat protection is not running
> **Warning:** * Anti-malware flow is asynchronous
> * Local privilege escalation protection is asynchronous
