---
description: >-
  Investigate cloud audit log issues and share confirmed findings with the
  appropriate cloud owner.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Investigate cloud audit log issues

Decide whether a cloud audit log issue is malicious by reviewing the attack graph, indicators, timeline, and suggested queries in the issue card.

For an issue raised from cloud audit logs, the **Evidence** section of the issue card shows four parts: an attack graph, **Outstanding indicators**, **Attack timeline**, and **Investigate further - suggested XQL queries**. Together, the four parts bring the source IP addresses, identities, cloud operations, and target assets behind the issue into one view, with posture and risk context for each identity and asset. You don't need to stitch raw audit logs together or switch between the asset inventory and query tools.

The four parts present evidence for one issue. They don't run response actions and don't change cloud resources, identities, or credentials. Contain and remediate in the cloud provider console or CLI.

### Which issues include the investigation section

The four parts appear in the **Evidence** section when all of the following are true:

* The issue event type includes Cloud Audit Log.
* The issue isn't a health issue.
* The issue isn't matched by an exclusion.

Supported cloud providers are Amazon Web Services (AWS), Google Cloud, and Microsoft Azure. To find eligible issues, filter the **Issues** page by event type **Cloud Audit Log**.

### Who investigates cloud audit log issues

* **SOC analysts** validate the issue, reconstruct the sequence of cloud operations, and decide whether to escalate.
* **Cloud platform and identity owners** receive confirmed findings and contain the affected identities and resources in the cloud provider.

### What each part shows

The **Evidence** section shows the four parts in a fixed order. Parts with no data for the issue are hidden or show an empty state.

| Part                   | Answers the question                                                                                     | Topic                         |
| ---------------------- | -------------------------------------------------------------------------------------------------------- | ----------------------------- |
| Attack graph           | Who acted, from which IP address, and on which cloud assets? How exposed or privileged are those assets? | Review the attack graph       |
| Outstanding indicators | Does the activity match historical baselines?                                                            | Review outstanding indicators |
| Attack timeline        | What happened before and after the event that triggered the issue?                                       | Review the attack timeline    |
| Suggested XQL queries  | What else did the identity or IP address do?                                                             | Run suggested XQL queries     |

For node types, insights, IP fields, and edge labels, see [Attack graph reference](investigate-cloud-audit-log-issues/attack-graph-reference). For event fields and statuses, see [Attack timeline event reference](investigate-cloud-audit-log-issues/attack-timeline-event-reference).

### Hand off confirmed findings

After you confirm the issue, give the cloud platform or identity owner the following details from the case and the issue card **Evidence** section so they can contain the affected identities and resources in the cloud provider:

* **Case ID:** The case that groups the related cloud issues, so you can see every issue in the attack.
* **Actor identity and account:** The user, service account, or role that performed the operations, and the cloud account of the identity.
* **Source IP address:** The address the actor used, with the geolocation and threat intelligence verdict.
* **Target assets:** Every asset on the attack graph that the actor reached, with the UAI asset ID of each asset found in the asset inventory. Flag assets that are internet exposed or hold sensitive data.
* **Key events:** The event that triggered the issue and any permission or resource changes, with the raw event JSON for each.

{% hint style="info" %}
**Important**: Revoke or rotate the credentials the actor used before deleting resources the actor created. Deleting the resources first destroys evidence while the credentials stay usable.
{% endhint %}
