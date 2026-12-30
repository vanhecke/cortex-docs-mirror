# Investigate cloud attack

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > Investigate cloud attack
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-attack
Products: cortex-cloud-runtime, cortex-cloud
Summary: Investigate related cloud issues as one attack and identify affected assets.
### Overview

A cloud attack rarely produces one issue. A threat actor signs in, assumes roles, and changes several resources, and each step can raise its own issue. Cortex Cloud brings these issues together so you see the full extent of the attack without correlating issues, logs, and assets by hand:

* **Case grouping:** Related cloud issues group into one case, so you see the whole attack in one place.
* **Attack graph, indicators, and timeline:** In the issue card **Evidence** section, each cloud audit log issue shows an attack graph, outstanding indicators, an attack timeline, and suggested XQL queries for log exploration. For details, see [Investigate cloud audit log issues](investigate-cloud-audit-log-issues.md).
* **Posture and risk context:** Identity and asset nodes in the attack graph show insights from the asset inventory, such as internet exposure, sensitive data, or admin permissions. For the full list, see [Attack graph reference](investigate-cloud-audit-log-issues/attack-graph-reference.md).
* **UAI asset ID:** Cloud issues and agent issues enriched with cloud context include the Unified Assets Inventory (UAI) asset ID of involved assets found in the asset inventory, so you can tie each issue to the asset it affects.

### Who uses these capabilities

* **SOC analysts** assess the full attack from the case, validate each issue, and decide whether to escalate.
* **Cloud platform and identity owners** receive the confirmed identities and assets, and contain them in the cloud provider.

These capabilities display information only. They don't block activity and don't change cloud resources, identities, or credentials. Contain and remediate in the cloud provider console or CLI.

### Investigate a cloud attack from the case

1. Open the case that contains the cloud issues.
2. Review the issues in the case to see which identities acted and which assets they reached.
3. Select a cloud issue to open the issue card.
4. In the issue card evidence, review the attack graph, the outstanding indicators, and the attack timeline. For each part, see [Investigate cloud audit log issues](investigate-cloud-audit-log-issues.md).
5. Prioritize issues where the attack graph nodes show insights such as **Internet exposed**, **Sensitive data**, or **Admin permissions**.
6. To review the owner and configuration of an affected asset, hover over the asset node in the attack graph, and then select **View details**.
7. To look beyond the issue, open a suggested XQL query. For details, see [Run suggested XQL queries](investigate-cloud-audit-log-issues/run-suggested-xql-queries.md).
8. Repeat steps 3–7 for the other cloud issues in the case.

### Hand off confirmed findings

When you've confirmed the attack and know which identities, source IP addresses, and assets it involves, give the cloud platform or identity owner the findings for each issue in the case. For the details to include, see [Investigate cloud audit log issues](investigate-cloud-audit-log-issues.md).
