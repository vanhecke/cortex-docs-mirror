---
description: >-
  Use Cortex XSIAM security controls to assess compensating-control
  effectiveness and residual exposure risk.
---

# Security controls

**Security controls** allow you to reduce visibility gaps by providing a clear, granular picture of the security mechanisms deployed in your cloud environment. This helps you go from managing inherent risk (theoretical danger in a vacuum) to quantifying residual risk, meaning the actual danger remaining after your defenses do their job. With Security Controls you can move beyond counting defects and alert fatigue to a more accurate view of your risk landscape that takes into account the defenses you already have in place.

Before you proceed with implementation and rollout, it is important to understand the following key concepts:

* **Security control**: This is the security measure or technology you have deployed, for instance, a Palo Alto Networks Next Generation Firewall (NGFW). You can inform Cortex XSIAM about the existence of risk mitigation devices or custom security controls.
* **Compensating control**: This is the effectiveness of a technology against a specific finding, for instance, NGFW's effectiveness in mitigating against Log4Shell. You can specify how effective a control is to mitigate risk for specific findings and issues, using states like Effective, Partially Effective or Not Effective.

{% hint style="info" %}
Control changes do not occur in real time. Updates are triggered only when a Findings update takes place.
{% endhint %}

The Cortex platform can automatically detect current security controls you may already have in place. The effectiveness of these controls is calculated without any additional effort on your part. Based on your environment's current topology and configuration, Cortex can asses the effectiveness of security controls such as Cortex XDR Agent and VM-Series NGFW (Next-Generation Firewall).

{% hint style="info" %}
### Note

Auto-detection of controls is supported when certain constraints regarding topology and configuration are met. Learn more about [Network Exposure Detection](../../cloud-security/network-exposure-detection/internet-exposure-detection).
{% endhint %}

## **Cortex XDR as a Control**

Cortex Exposure Management is designed to automatically detect current security controls, including the Cortex XDR Agent, without requiring additional manual effort.

#### **How Automatic Detection Works**

Cortex Exposure Management assesses the effectiveness of the Cortex XDR Agent based on your environment's topology and configuration . To ensure the platform can correctly identify and use the agent as a compensating control, it evaluates the following criteria:

* **Association**: Whether a Cortex XDR agent is actively associated with the vulnerable asset.
* **Coverage**: Whether the specific exploit or vulnerability is covered by the agent's protection modules.
* **Version Check**: Whether the agent is running the minimum required version and content release necessary to be effective against a particular finding.

#### **Manual Actions and Customization**

If the agent is not detected or you need to manage its deployment:

* **Vulnerability Actions**: In the Actions tab of a vulnerability issue, you can find direct links to the Cortex XSIAM page for installing the agent (e.g., clicking + Install the Cortex Security Agent).
* **Custom Controls**: While XDR agents are detected automatically, you can also manually inform Cortex XSIAM about custom security controls or other risk mitigation devices to better reflect your unique business requirements .

#### **Verifying Detection**

To verify that the agent is being recognized as a control, check the **Compensating Control Effectiveness** column in your Issues or Posture dashboards. If detected, the platform automatically calculates its state (e.g., Effective, Partially Effective, or Not Effective).

For **Cortex XDR**, the platform evaluates effectiveness by verifying the presence of the agent and the configuration of specific protection modules, such as **Virtual Patching** and **Exploit Prevention**.

#### **Security Checks for Cortex XDR**

The Exposure Management module performs the following checks at the agent level :

* **Agent Deployment**: Is the Cortex XDR agent installed and active on the specific asset associated with the vulnerability?
* **Configuration Status**: Is the required security feature (like Virtual Patching) **enabled** in the endpoint policy?
* **Content Version**: Does the agent have the necessary **content updates** to recognize and block the specific CVE?

#### **Effectiveness Values**

The Compensating Control Effectiveness status for XDR is determined by matching the asset's vulnerability against the agent's state :

| Effectiveness Value                        | Determination Logic                                                                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| EFFECTIVE                                  | The agent is deployed, the required module is **Enabled**, and it is configured to **Prevent/Block** the threat .                    |
| PARTIALLY\_EFFECTIVE                       | The agent is deployed and the module is active, but it may only be in **Report/Alert** mode, or some sub-capabilities are disabled . |
| EFFECTIVE\_REQUIRES\_CONFIGURATION\_UPDATE | The agent and module are present, but the feature is currently **Disabled** or not configured to block the specific vulnerability .  |
| EFFECTIVE\_REQUIRES\_CONTENT\_UPDATE       | The agent requires a **newer content version** or signature update to effectively mitigate the identified CVE .                      |
| NOT\_EFFECTIVE                             | No agent is detected on the asset, or the agent/module does not support a signature for that specific vulnerability .                |
| EXPECTED\_TO\_DISRUPT                      | Agent may not disrupt the exploit but will disrupt the attack.                                                                       |

#### **Visualizing and Resolving Gaps**

In the **Resolution** tab of an issue, the platform will provide prescriptive steps if an XDR control is not "Effective":

* **Deploy Agent**: If no agent is found on a vulnerable workload, you'll receive a recommendation to deploy one.
* **Enable Features**: If a module like Virtual Patching is disabled, the UI provides a direct link to the XDR product page to update the policy.
* **Content Guidance**: For **Update Required** states, the platform indicates exactly which content version needs to be pushed to the endpoint.

## **NGFW as a Control**

Security and Compensating Controls such as Palo Alto Networks Next-Generation Firewalls (NGFW) help you automatically adjust vulnerability risk scores based on how effectively the firewall mitigates a specific threat.

#### Key Benefits:

* **Identify Security Controls**: Automatically detect when a firewall rule is protecting an internet-exposed asset with a high-risk vulnerability.
* **Prioritize Real Risks**: Filter and prioritize vulnerabilities that lack an effective compensating control, focusing remediation on truly exposed assets.
* **Adjust Risk Scores**: The platform can lower the risk score of a vulnerability if a firewall is actively blocking exploitation attempts.
* **Root Cause Analysis**: Identify the specific firewall rule associated with an exposure to instruct administrators on exactly what needs to be fixed.

### Associate NGFW to a Control

To use NGFW as a control, you must ensure the Cortex platform can ingest your firewall configuration, typically through an integration with NGFW. Follow the steps below to set your NGFW device as a [Security Contro](#create-a-security-control)l:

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

<div data-with-frame="true"><figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2FnTJdUrhIJj8JZRH4A5KD%2Fimage.png?alt=media&#x26;token=904d5e58-19d9-4d64-8c6c-cebb29ea4a98" alt=""><figcaption><p><strong>Asset protected by deployed NGFW Compensating Control</strong></p></figcaption></figure></div>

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

## **Establish security control roles**

Before you get started with security controls, you must define who can manage it. The _Exposure Management Administrator_ role, along with the _Tenant Administrator_ role, possesses full Create, Read, Update, and Delete (CRUD) permissions to manually add Controls and Effectiveness Rules.

Crucially, they can also manage ownership and change a security control from public to private. Other roles (e.g., Vulnerability Management, Data Security Administrator, Identity Security Administrator) are permitted to create effectiveness rules in their respective domains.

Role-Based Access Control Roles

| Role                                                        | Permissions                                                          | Recommended Governance Model                                                                                                                                                                                                       |
| ----------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Exposure Management Administrator                           | Can CRUD all controls and rules and change ownership/privacy         | Centralized Model. Assign this role to 2-3 Senior Analysts. This small group learns the feature, defines the initial controls, and establishes best practices.                                                                     |
| Tenant Administrator                                        | Same as above                                                        | Used for initial setup and assignment of the Exposure Management Administrator role.                                                                                                                                               |
| Vulnerability Management (and other domain-specific admins) | Can update effectiveness in their domains                            | Federated Model. After best practices are set, "deputize" these domain admins. This scales the feature, allowing endpoint teams to manage controls, while implementing strong central guidance on naming conventions and taxonomy. |
| Read Only All                                               | Can view all Security and Compensating Controls objects, rules, etc. | Assign to general SOC analysts, auditors, and stakeholders (like Asset Owners) who need visibility but not edit rights.                                                                                                            |

{% hint style="info" %}
### Tip

Start with a centralized model. This helps a core team master the new object models, states, and taxonomies to prevent confusion and ensure high-quality control creation.
{% endhint %}

{% hint style="info" %}
### Note

Ensure that you have clear visibility into the controls that are created and implemented by periodically reviewing the [Audit Logs](../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding#UUID-e8d71334-5069-e57a-17d8-86b229a90659) as part of your change management process. Audit logs track the following actions:

* Create/Update/Delete Security Controls
* Create/Update/Delete Effectiveness Rules
* Update an Effectiveness Value in a finding or issue
{% endhint %}

## **Create a security control**

Focus your initial security control creation on high-impact assets and undetected technologies to achieve an optimal level of visibility into your internet-facing environments. Instead of modeling every implemented security measure focus instead on the top ten list of controls that fit the following criteria:

* **High-Impact**: Controls protecting your most critical, internet-facing applications (for example, the Network Gateway Firewall for your primary e-commerce site, the Security Agent solution for your production workloads).
* **High-Noise**: Controls that suppress the largest volume of low-to-medium-priority findings (for example, a host-based firewall that blocks certain ports).

Once you have identified the top ten measures you would like to classify as Security Controls, follow the steps below to manually classify them:

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Security Controls** and select **Create Security Control**.
2.  Enter the required details in the **New Security Control** panel. [Learn more](#manually-attested-security-control-taxonomy) about all the available options for the **Control Category** and **Control Type** fields.

    ![new-sec-con.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-8ce2279e3edfd91a358dc9178c53c22cd603ed77%2F3ac509fb699011fb36622155952cbb059b8f78c263a8c2d9163c3a0d1f2fa153.png?alt=media)
3. Click on the applicable technology **Vendor** from the drop-down list.
4.  Select an **Associated Asset** from the drop-down for all agent-based workloads. As a best practice, associate each control with one or more **Asset Groups**. New assets added to a group will have the Security Control automatically applied to it after the initial **Discovery** period.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Note</h3><p>Discovery and Security Control application for new and updated assets may experience some latency.</p></div>
5. Select a **Provider** from the drop-down list of cloud service providers.
6. Choose **Associated Networks** when asset-level identification is not possible. Use this option to map controls to on-prem data center subnets or entire cloud VPCs/VNets that you know are protected by a single perimeter control. The network objects are drawn from cloud V-Nets (Azure, EC2, Google).
7. Click Save to complete the **Security Control** creation process.

## **Manage security controls**

After a security control is created, it does not immediately enter an **Active state**. You cannot create a control and immediately see it on a finding. All security controls go through the lifecycle outlined below before they are fully active:

Table 8. Security control lifecycle and monitoring

| State     | Definition                                                                  | Take Action                                                                                                                                                                |
| --------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Disabled  | The security control is not associated with at least one Asset or Network.  | This is an initial state that must be updated as soon as possible. You must edit the control and add an association (Assets or Networks).                                  |
| Discovery | The control is newly created and associated with Asset Groups and Networks. | This state lasts for 24 hours. The platform is mapping assets. The control is not yet active.                                                                              |
| Active    | The control has successfully matched at least one asset in the inventory.   | The control is now live. The platform will re-verify this association at least every 24 hours.                                                                             |
| Inactive  | The control was found to have no matching assets during its last check.     | This health metric indicates that your Asset Group is outdated, the assets were decommissioned, or the control is stale. The platform checks for new Assets every 4 hours. |

### **View and edit security controls**

Follow the steps below to view, edit, delete or copy security controls:

1. Navigate to **Vulnerability & Exposure Management Exposure Management Security Controls** to view a list of all previously created controls. Select the filter icon to narrow your search by the categories provided in the drop-down.
2.  Right-click on a control to view all available actions. Select **Edit Control** to update control details and click **Save**.

    ![edit-control.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-7c7756efb0015d752322a8a963c5119e29ec9300%2F8a748e29b09f57e04bc07b6b0aec458fa7d28dd1e11beb8bd35b165e830ab67e.png?alt=media)
3. Alternatively, you can also find **Detected Controls** and **Detected Controls Coverage** on the Vulnerability Issue (**Posture Management** → **Vulnerability Management** → **Vulnerability Issues** page.

## **Set compensating controls**

Leverage the full potential of your security control by manually attesting its effectiveness.

Use the workflow below to manually set compensating control effectiveness:

1. Navigate to **Vulnerability & Exposure Management** → **Vulnerability Issues** or **Findings** and sort the vulnerabilities listed by their CVRS score or **Compensating Control Effectiveness**. Select a a high-priority issue (e.g., a critical and exploitable vulnerability on a production and internet facing web server) to inspect further.
2. Click on an issue to open the detailed issue side-panel view. In the **Security Controls** section, you will find active security controls that are in effect mitigating the issue. You can also sort issues by **Control Effectiveness** and select all issues that are Effective for instance. From this list, right click on any issue to update the effectiveness level.
3.  Examine the **Compensating Control Effectiveness** column. If the security control was automatically detected and the platform has access to its configuration, the effectiveness will be also automatically defined.

    If the effectiveness is listed as **Unknown**, you will have to manually define the security control's effectiveness. The Cortex platform does not presume effectiveness. It urges you to use your expertise to make a determination.
4. Based on your knowledge of the Security Control configuration, manually change the Unknown value to one of the following effectiveness states:
   * **Effective**: The control can fully mitigate the risk. (e.g., "I know this SC is in 'Block' mode for this vulnerability").
   * **Partially Effective**: The control mitigates the risk under certain conditions. (e.g., The Security is in 'Log Only' mode or it only blocks some of the available exploits, but not all variants. This is a partial mitigation.).
   * **Not Effective**: The control is not adequate. (e.g., This is an SSH 'root' login vulnerability; the Security Control in place does not mitigate the issue).

After you complete the workflow above, the **Compensating Control** state will be set as manually defined. The platform will re-prioritize the finding, potentially moving it out of the Critical remediation bucket, since an expert has reviewed this issue and their assessment is considered the source of truth.

## **Improve controls coverage**

The Vulnerability Issues page provides you with control information, to help you evaluate the efficacy of your risk mitigation efforts. The **Vulnerability Issues** table includes fields for **Detected Controls** and **Detected Control Coverage** for each vulnerability issue, so you can filter and sort on these fields. The issue details panel also provides additional information on detected controls and coverage.

1. Navigate to **Vulnerability & Exposure Management** → **Vulnerability Issues**.
2.  On the Vulnerability Issues page, controls information can be found in the following columns:

    **Detected Controls**: Lists the Security controls detected for this issue.

    **Detected Control Coverage**: Summarizes the effectiveness of the control.

    You can filter and sort on these fields as needed.
3. Click on an issue to display the issue details panel. Details about Security controls appear on the **Risk Details** tab. Specifics include which control, if any, was detected, details about the control coverage, and information about recommended steps to improve the coverage.
4.  Select the **Actions** tab and review the list of **Recommended Actions**.

    ![recommended-actions.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-b1189f011198763cda3c8ed871091c9a88805582%2Fd70e8508d251c04e5d1497afed7691abcead6e580bff441b5d43acca71afff66.png?alt=media)

    The Actions tab in a vulnerability issue lists the recommended actions as a set of links. Those links take you to **Cortex XSIAM** page where you can perform the recommended action. For example, if you click **+ Install the Cortex Security Agent**, the system will not automatically install the agent; instead it will open the page where you can install agents. Current available actions are limited to installing the Cortex Security Agent.
5. Click on an action to open the **Cortex XSIAM** page where you can complete that action.

## **Create effectiveness rules**

Utilize compensating control effectiveness rules to automate effectiveness mapping for common, often repeated, high-confidence risk mitigation scenarios. Effectiveness Rules help you reduce the time spent triaging issues manually.

{% hint style="info" %}
### Note

Only users with the role Exposure Management Administrator can create effectiveness rules.
{% endhint %}

Follow the steps below to create an effectiveness rule:

1. Navigate to **Vulnerability & Exposure Management** → **Exposure Management** → **Compensating Control** → **Effectiveness Rules** and select **Create New Effectiveness Rules**.
2. Enter the required rule details in the fields as shown below:
   * **Name**: e.g., NGFW-Effective-Rule
   * **Description**: Automatically marks all NGFW-protected vulnerabilities findings as Effective.
   * **Issue Category**: Vulnerability (A rule is restricted to a single Issue Category).
   *   **Source Risk**: This is the "IF" condition. You can select CVE-ID, PRISMA-ID, GHSA-ID, or All.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h3>Tip</h3><p>Use All, rather than selecting individual CVEs, unless you explicitly only want to mark specific CVEs as Effectively Mitigated.</p></div>
   * **Security Controls**: Select one or more Security Controls this rule applies to (e.g., Prod-Datacenter-NGFW, Staging-NGFW).
   * **Compensating Control Effectiveness**: This is the "THEN" action. Set to **Effective**.

![effectiveness-rules.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-b1367724bd5593c204be71e9c191a28da76c012d%2Fb07f57baefb4c8687f967f8a2dbe5ad24f874d0b0db5bc4152d34cc307e7426e.png?alt=media)

Save the rule. After it is in effect, any new finding that matches these criteria will automatically have its effectiveness set to **Effective**.

## **Manage effectiveness rules**

Effectiveness rules allow you to automate 80% of your control decisions, with senior analysts having the option to override automations on a case-by-case basis as needed. In order to implement them correctly, it is important to understand the underlying logic. The precedence hierarchy logic outlined below, uses clear, strict guidelines to perfectly balance automation and human expertise,

Table 9. Effectiveness value precedence

| Precedence | Source             | Logic                                                                                                  |
| ---------- | ------------------ | ------------------------------------------------------------------------------------------------------ |
| Highest    | Manual Per Finding | A value set manually by an analyst on a specific finding will never be-overwritten by a rule.          |
| Middle     | Effectiveness Rule | Only applies if the current value is the default Unknown. It cannot override a Manually Defined value. |
| Lowest     | Default Value      | Unknown is applied if no manual setting or automated rule matches the finding.                         |
