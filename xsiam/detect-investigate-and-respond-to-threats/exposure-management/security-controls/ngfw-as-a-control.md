---
tags:
  - cortex-xsiam
  - exposure-management
---

# NGFW as a control

Security and Compensating Controls such as Palo Alto Networks Next-Generation Firewalls (NGFW) help you automatically adjust vulnerability risk scores based on how effectively the firewall mitigates a specific threat.

#### Key Benefits:

* **Identify Security Controls**: Automatically detect when a firewall rule is protecting an internet-exposed asset with a high-risk vulnerability.
* **Prioritize Real Risks**: Filter and prioritize vulnerabilities that lack an effective compensating control, focusing remediation on truly exposed assets.
* **Adjust Risk Scores**: The platform can lower the risk score of a vulnerability if a firewall is actively blocking exploitation attempts.
* **Root Cause Analysis**: Identify the specific firewall rule associated with an exposure to instruct administrators on exactly what needs to be fixed.

### Associate NGFW to a Control

To use NGFW as a control, you must ensure the Cortex platform can ingest your firewall configuration, typically through an integration with NGFW. Follow the steps below to set your NGFW device as a [Security Contro](create-a-security-control)l:

1. To sync your NGFW firewall to Cortex you will need to identify the serial number for your firewall. Reference the steps outlined in this [article](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA1Ki000000wkIHKAY\&lang=en_US) to locate your firewall serial number.
2. On the Cortex platform, navigate to **Modules > Vulnerability & Exposure > Security Controls > Create Security Contro**l.
3. On the **Create Security Control** page, enter details for the following fields:
   1. **Name**
   2. **Description**
   3. **Control Category**: Select Network Security
   4. **Control Type:** Next Generation Firewall
   5. **Vendor**: Palo Alto Networks
   6. **Firewall Serial Number**: Choose the serial number for your device from the drop-down
   7. Click **Next**.
4. On the **Control Effectiveness** tab, enter the following details:
   1. **Issue Categories**: Vulnerability
   2. **Associated Asset Groups**: Select an Asset Group that the control is protecting from the drop-down menu.
   3. **Providers**: Select the cloud provider hosting the Asset.
   4. **Associated Networks**: Select your tenant from the drop-down.
   5. Click **Next** to save your Security Control.

<div data-with-frame="true"><figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-58c69889084c239d5b743647d2f5a6a8754302c0%2Fimage%20(38).png?alt=media" alt=""><figcaption><p><strong>Asset protected by deployed NGFW Compensating Control</strong></p></figcaption></figure></div>

#### Determining Effectiveness

The platform evaluates effectiveness based on several factors, resulting in specific status labels:

| Status                                     | Condition for Effectiveness                                                                                                                        |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| EFFECTIVE                                  | Threat signature exists in active content AND associated rule has Threat Prevention enabled and configured to **block** .                          |
| EFFECTIVE\_REQUIRES\_CONFIGURATION\_UPDATE | Signature exists, but the rule/profile is not enabled or not set to block. Details on the specific rule and profile are provided for remediation . |
| EFFECTIVE\_REQUIRES\_CONTENT\_UPDATE       | Signature is available in a newer content version than what is currently installed on the firewall .                                               |
| NOT\_EFFECTIVE                             | No signature exists for the CVE in any content version .                                                                                           |
| UNKNOWN                                    | A signature exists, but no specific firewall rule can be associated with the asset .                                                               |

***

#### Map a firewall rule

To map a security rule to an Internet Exposed asset, Cortex Exposure Management uses a specific set of **Network Tuple Attributes**. These attributes allow the platform to identify which firewall rule is currently mediating traffic for an exposed service .

#### Core network mapping attributes

The following attributes are used to create the association between the firewall configuration and the finding:

| Attribute Name | Mapping Value / Description                                           |
| -------------- | --------------------------------------------------------------------- |
| Source IP      | Defaulted to **0.0.0.0/0** (representing the entire Internet) .       |
| Destination IP | The **Internet Exposed IP** (the public-facing IP of the asset) .     |
| Private IP     | The **internal asset IP** associated with the destination .           |
| Protocol/Port  | The specific **exposed protocol and port** detected during the scan . |
| Application    | Mapped based on the protocol/port (see Application Mapping below) .   |

#### **Manually attested security control taxonomy**

Before you proceed with creating security controls, it is important to review the taxonomy outlined below. to help you map your existing controls to this official schema.

This taxonomy requires four mandatory attributes for every control:

1. **Name (unique)**: The human-readable name (e.g., "Palo\_Alto\_NGFW\_Datacenter").
2. **Category**: The high-level security domain that the Security Control belongs to. See table below for possible values.
3. **Type**: The specific security control capability, which is dependent on the Category.
4. **Vendor**: The vendor that provides the security control as shown in the table below.

Available values for control Category and Type

| Control Category  | Control Type                                                                                                               |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Network Security  | Network Firewall, Next Generation Firewall, Web Application Firewall, Intrusion Prevention System, Virtual Private Network |
| Endpoint Security | Endpoint Detection and Response, Extended Detection and Response, Anti-Virus, Host Based FW                                |

{% hint style="info" %}
### Tip

Take an inventory of your top 10-15 security controls, check which ones need to be manually added into the Cortex Platform, and use the taxonomy to map them into the system.
{% endhint %}

### **Control Workflows**

You can view NGFW and Cortex XDR agent control information under the Risk Details and the Resolution tab. Navigate to **Modules → Vulnerability & Exposure Management → Vulnerability Issues** or **Vulnerability Findings** and click on a specific issue to open its detailed side-panel view.

**View Risk Details**

On the Risk Details tab, the Cortex platform provides a contextual breakdown of how active defenses are influencing the vulnerability's risk level:

* Active Security Controls: A dedicated section displays any detected security controls (such as an NGFW or Cortex XDR agent) that are currently in effect.
* Inherent vs. Residual Risk: You can see the Cortex Vulnerability Risk Score (CVRS) and how it has been adjusted from its theoretical CVSS score based on the presence and effectiveness of these controls .
* Compensating Control: This includes specific information about which control was detected and its current coverage status (e.g., Effective, Partially Effective, or Not Effective).

**View Resolution Guidance**

The Resolution tab serves as your operational dashboard for closing the exposure gap when a control is not fully effective:

* Prescriptive guidance: If a control is marked as EFFECTIVE\_REQUIRES\_CONFIGURATION\_UPDATE, this tab will display the exact firewall rule and profile names that need to be adjusted .
* Health-Check queues: A specific queue for Update Required surfaces misconfigurations that prevent an automatically detected control from being fully leveraged.
* Remediation guidance: You can execute Quick Actions directly from this view, such as launching an automation playbook, deploying a missing XDR agent, or notifying users.
* Playbook work plan: If a playbook is currently running to remediate the issue (e.g., pushing a content update to an NGFW), you can view the Work Plan to see the executed tasks and their outputs.

**Filter by Control Effectiveness**

You can use the platform's precision filtering to isolate findings based on their mitigation status:

1. **Use the Table Filter**: On the **Vulnerability Issues** page, select the **filter icon** at the top of the table.
2. **Filter by Effectiveness**: Choose the **Compensating Control Effectiveness** filter from the dropdown. You can select specific values to narrow your list, such as:
   * **Effective**: To see issues that are already properly mitigated.
   * **Requires Configuration Update**: To see issues where a firewall rule exists but isn't set to block.
   * **Unknown** or **None**: To find high-risk vulnerabilities that have no verified protection.
3. **Sort the List**: You can also **sort** the entire table by the **Compensating Control Effectiveness** column to quickly see which critical vulnerabilities are unprotected.
