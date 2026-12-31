# Cortex as a control
Applies to: XSIAM XDR
Topics: exposure-management
src: cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/security-controls/cortex-xdr-as-a-control, cortex-xdr/detect-investigate-and-respond-to-threats/exposure-management/security-controls/cortex-xdr-as-a-control

Cortex Exposure Management is designed to automatically detect current security controls, including the Cortex XDR Agent, without requiring additional manual effort.

#### **How Automatic Detection Works**

Cortex Exposure Management assesses the effectiveness of the Cortex XDR Agent based on your environment's topology and configuration . To ensure the platform can correctly identify and use the agent as a compensating control, it evaluates the following criteria:

* **Association**: Whether a Cortex XDR agent is actively associated with the vulnerable asset.
* **Coverage**: Whether the specific exploit or vulnerability is covered by the agent's protection modules.
* **Version Check**: Whether the agent is running the minimum required version and content release necessary to be effective against a particular finding.

#### **Manual Actions and Customization**

If the agent is not detected or you need to manage its deployment:

* **Vulnerability Actions**: In the Actions tab of a vulnerability issue, you can find direct links to the Cortex page for installing the agent (e.g., clicking **+ Install the Cortex Security Agen**t).
* **Custom Controls**: While XDR agents are detected automatically, you can also manually inform Cortex about custom security controls or other risk mitigation devices to better reflect your unique business requirements.

#### **Verifying Detection**

To verify that the agent is being recognized as a control, check the **Compensating Control Effectiveness** column in your Issues or Posture dashboards. If detected, the platform automatically calculates its state (e.g., Effective, Partially Effective, or Not Effective).

For **Cortex**, the platform evaluates effectiveness by verifying the presence of the agent and the configuration of specific protection modules, such as Virtual Patching and Exploit Prevention.

#### **Security Checks for Cortex**

The Exposure Management module performs the following checks at the agent level :

[only XSIAM]

* **Agent Deployment**: Is the Cortex XDR agent installed and active on the specific asset associated with the vulnerability?
* **Configuration Status**: Is the required security feature enabled in the endpoint policy?
* **Content Version**: Does the agent have the necessary content updates to recognize and block the specific CVE?

[/only]

[only XDR]

* **Agent Deployment**: Is the Cortex XDR agent installed and active on the specific asset associated with the vulnerability?
* **Configuration Status**: Is the required security feature (like Virtual Patching) **enabled** in the endpoint policy?
* **Content Version**: Does the agent have the necessary **content updates** to recognize and block the specific CVE?

[/only]

#### **Effectiveness Values**

The Compensating Control Effectiveness status for Cortex is determined by matching the asset's vulnerability against the agent's state :

[only XSIAM]

| Effectiveness Value | Determination Logic |
|---|---|
| EFFECTIVE | The agent is deployed, the required module is **Enabled**, and it is configured to **Prevent/Block** the threat . |
| PARTIALLY\_EFFECTIVE | The agent is deployed and the module is active, but it may only be in **Report/Alert** mode, or some sub-capabilities are disabled . |
| EFFECTIVE\_REQUIRES\_CONFIGURATION\_UPDATE | The agent and module are present, but the feature is currently **Disabled** or not configured to block the specific vulnerability . |
| EFFECTIVE\_REQUIRES\_CONTENT\_UPDATE | The agent requires a **newer content version** or signature update to effectively mitigate the identified CVE . |
| NOT\_EFFECTIVE | No agent is detected on the asset, or the agent/module does not support a signature for that specific vulnerability . |
| EXPECTED\_TO\_DISRUPT | Agent may not disrupt the exploit, but will disrupt the attack. |

[/only]

[only XDR]

| Effectiveness Value | Determination Logic |
|---|---|
| EFFECTIVE | The agent is deployed, the required module is **Enabled**, and it is configured to **Prevent/Block** the threat . |
| PARTIALLY\_EFFECTIVE | The agent is deployed and the module is active, but it may only be in **Report/Alert** mode, or some sub-capabilities are disabled . |
| EFFECTIVE\_REQUIRES\_CONFIGURATION\_UPDATE | The agent and module are present, but the feature is currently **Disabled** or not configured to block the specific vulnerability . |
| EFFECTIVE\_REQUIRES\_CONTENT\_UPDATE | The agent requires a **newer content version** or signature update to effectively mitigate the identified CVE . |
| NOT\_EFFECTIVE | No agent is detected on the asset, or the agent/module does not support a signature for that specific vulnerability . |
| EXPECTED\_TO\_DISRUPT | Agent may not disrupt the exploit but will disrupt the attack. |

[/only]

#### **Visualizing and Resolving Gaps**

In the **Resolution** tab of an issue, the platform will provide prescriptive steps if an Cortex control is not Effective:

* **Deploy Agent**: If no agent is found on a vulnerable workload, you'll receive a recommendation to deploy one.
* **Enable Features**: If a feature like Virtual Patching is disabled, the UI provides a direct link to the Cortex product page to update the policy.
* **Content Guidance**: For **Update Required** states, the platform indicates exactly which content version needs to be pushed to the endpoint.
