# Review findings
> Review findings for an asset to gain insights into an asset’s posture status.
Applies to: XDR CLOUD-PM CLOUD-RT
Other versions: XSIAM `../investigation-and-response/review-findings.md`
src: cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/review-findings, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/review-findings, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/review-findings

[only XDR]

**Note:**
### Notice

This feature is included with Cloud Runtime Security or Cloud Posture Security add-ons.

[/only]

[only XDR CLOUD-PM]

Findings provide knowledge about an asset by leveraging the data we collect from various sources. This process helps build a more accurate and comprehensive understanding of the asset’s current state, including its configuration, behavior, and context within the environment. Additionally, findings provide visibility into potential exposures and vulnerabilities, contributing to a clearer assessment of the asset’s risk level. By continuously analyzing and updating findings, we can maintain an up-to-date view of the asset’s security posture and support more informed decision-making for detection, prioritization, and remediation efforts. For more information, see [Findings and events](../investigation-and-response/case-concepts/issues-findings-and-events.md).

[/only]

[only CLOUD-RT]

Findings provide knowledge about an asset by leveraging the data we collect from various sources. This process helps build a more accurate and comprehensive understanding of the asset’s current state, including its configuration, behavior, and context within the environment. Additionally, findings provide visibility into potential exposures and vulnerabilities, contributing to a clearer assessment of the asset’s risk level. By continuously analyzing and updating findings, we can maintain an up-to-date view of the asset’s security posture and support more informed decision-making for detection, prioritization, and remediation efforts. For more information, see [Issues, findings, and events](../investigation-and-response/case-concepts/issues-findings-and-events.md).

[/only]

Click on a finding from any location in the UI to open the findings card. For more information, see [Findings card](review-findings/findings-card.md). To view all findings, go to **Issues**+**Findings table**. You can also see findings for a specific asset by opening the asset card.

[only XDR]

**Show me more**

[/only]

### **Types of findings**

The following table describes the different types of findings:

[only XDR]

**Note:**
Depending on your license type, some finding types require the Cortex Cloud Posture Management add-on.

| Type | Description |
|---|---|
| Code | Discovery of security issues within application source code, such as bugs, logic flaws, and insecure coding practices. |
| Configuration | Discovery of incorrect settings or configurations in systems, applications, or devices that reduce the environment's resilience and increase the potential for compromise. |
| Data | Discovery of sensitive data misuse, secrets, and shadow data. |
| Identity | Discovery of suspicious user identities, highlighting authentication and access control to prevent unauthorized access and minimize the risk of over-permissive access rights that could lead to security breaches. |
| Malware | Discovery of malicious files within cloud workloads. |
| Posture | Discovery of posture risks that might expose critical assets to potential cyberattacks and operational disruption. |
| Vulnerability | Discovery of weaknesses or flaws in software or hardware that attackers can exploit to gain unauthorized access, disrupt operations, or steal data. Includes the Contextual Asset ID (e.g., the specific Image Name, Container Instance ID) to help distinguish if the vulnerability is a host OS issue or originates from a nested workload. |

[/only]

[only CLOUD-PM]

**Note:**
| Type | Description |
|---|---|
| Code | Discovery of security issues within application source code, such as bugs, logic flaws, and insecure coding practices. |
| Compliance | Discovery of compliance violations that do not adhere to the security standards for your organization. |
| Configuration | Discovery of incorrect settings or configurations in systems, applications, or devices that reduce the environment's resilience and increase the potential for compromise. |
| Data | Discovery of sensitive data misuse, secrets, and shadow data. |
| Identity | Discovery of suspicious user identities, highlighting authentication and access control to prevent unauthorized access and minimize the risk of over-permissive access rights that could lead to security breaches. |
| Malware | Discovery of malicious files within cloud workloads. |
| Posture | Discovery of posture risks that might expose critical assets to potential cyberattacks and operational disruption. |
| Vulnerability | Discovery of weaknesses or flaws in software or hardware that attackers can exploit to gain unauthorized access, disrupt operations, or steal data. Includes the Contextual Asset ID (e.g., the specific Image Name, Container Instance ID) to help distinguish if the vulnerability is a host OS issue or originates from a nested workload. |

[/only]

[only CLOUD-RT]

| Type | Description |
|---|---|
| Code | Discovery of security issues within application source code, such as bugs, logic flaws, and insecure coding practices. |
| Compliance | Discovery of compliance violations that do not adhere to the security standards for your organization. |
| Configuration | Discovery of incorrect settings or configurations in systems, applications, or devices that reduce the environment's resilience and increase the potential for compromise. |
| Data | Discovery of sensitive data misuse, secrets, and shadow data. |
| Identity | Discovery of suspicious user identities, highlighting authentication and access control to prevent unauthorized access and minimize the risk of over-permissive access rights that could lead to security breaches. |
| Malware | Discovery of malicious files within cloud workloads. |
| Posture | Discovery of posture risks that might expose critical assets to potential cyberattacks and operational disruption. |
| Vulnerability | Discovery of weaknesses or flaws in software or hardware that attackers can exploit to gain unauthorized access, disrupt operations, or steal data. Includes the Contextual Asset ID (e.g., the specific Image Name, Container Instance ID) to help distinguish if the vulnerability is a host OS issue or originates from a nested workload. |

[/only]

### **Set up rules to trigger issues from findings**

Findings themselves are not issues, but findings that match a specific logic can generate issues. You can also set up your own policies and rules to trigger issues when the following types of findings are recorded:

[only XDR]

* Compliance, Malware, or Secrets findings, for more information, see [Extend Cortex XDR 5.x with Cortex Cloud Runtime Security](../../learn-about-cortex-xdr/extend-cortex-xdr-5.x-with-cortex-cloud-runtime-security.md).
* Vulnerability findings, for more information, see [Vulnerability policies](../vulnerability-management/vulnerability-policies.md).

[/only]

[only CLOUD-PM]

* Compliance, Malware, or Secrets findings, for more information, see [Cloud workload policies and rules](../../cloud-security/rules-and-policies/cloud-workload-policies-and-rules.md).
* Vulnerability findings, for more information, see [Vulnerability policies](../../vulnerability-management/vulnerability-policies.md).

[/only]

[only CLOUD-RT]

* Compliance, Malware, or Secrets findings, for more information, see [Cloud workload policies](../../cloud-security/rules-and-policies/cloud-workload-policies-and-rules/cloud-workload-policies.md).
* Vulnerability findings, for more information, see [Vulnerability policies](../../vulnerability-management/vulnerability-policies.md).

[/only]

### **Query findings data**

You can query finding data in the `findings` data set.

[only XDR]

**Example:**

[/only]

[only CLOUD-PM CLOUD-RT]

Example

[/only]

The following query searches for all findings for AssetA:

```programlisting
dataset = findings | filter xdm.finding.asset_name = "AssetA"
```
