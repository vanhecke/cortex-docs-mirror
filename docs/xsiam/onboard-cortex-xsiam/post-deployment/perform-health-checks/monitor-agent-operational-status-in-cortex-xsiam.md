# Monitor agent operational status in Cortex XSIAM

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Post-deployment > Perform health checks > Monitor agent operational status in Cortex XSIAM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/post-deployment/perform-health-checks/monitor-agent-operational-status-in-cortex-xsiam
Products: cortex-xsiam, troubleshooting
Summary: Monitor Cortex XDR agent operational status in Cortex XSIAM, including protected, partially protected, unprotected, and resource-impact states.
Cortex XSIAM provides information about the XDR agent operational status on an endpoint. It indicates whether the agent provides protection according to its predefined security policies and profiles. This information can help you identify technical issues or misconfigurations that interfere with the agent’s protection capabilities or interactions with Cortex XSIAM and other applications.

The XDR agent reports the operational status as follows:

* **Protected:** Indicates that the XDR agent is running as configured and did not report any exceptions to Cortex XSIAM.
* **Partially protected:** Indicates that the XDR agent reported one or more exceptions to Cortex XSIAM.
* **Unprotected:** Indicates the XDR agent is not enforcing protection on the endpoint.
* **Local Resource Impact:** Indicates that available endpoint resources are insufficient for the XDR agent to operate smoothly.

You can monitor the Cortex XDR agent **Operational Status** in Endpoints → **All Endpoints**.

The reported operational status varies according to exceptions reported by the XDR agent.

- **Protected**: (Windows, Mac, and Linux) Indicates all protection modules are running as configured on the endpoint.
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
&gt; **Note:**
> Any of the listed items could lead to a partially protected state. Refer to the Cortex XSIAM management console for specific reasons for the state.
</li></ul> |
| **Unprotected**           | Windows, Mac, and Linux:
- Behavioral threat protection and Malware protection are not running
- Exploit protection and malware protection are not running
- The content is unavailable.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **Local Resource Impact** | Windows, Mac, Linux
- Machine CPU impact on the agent operation
- Machine memory impact on the agent operation
In addition to the status, either one of the following sub-statuses appear:
- Low local available memory
- No local available memory
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

> **Warning:** A status can have the following implications for the endpoint:
>
> **Warning:** * \*(`Status`): The exploit protection module is not running.
> * \*\*(`Status`):
> **Warning:** * XDR data collection is not running
> * Behavioral threat protection is not running
> **Warning:** * Anti-malware flow is asynchronous
> * Local privilege escalation protection is asynchronous
