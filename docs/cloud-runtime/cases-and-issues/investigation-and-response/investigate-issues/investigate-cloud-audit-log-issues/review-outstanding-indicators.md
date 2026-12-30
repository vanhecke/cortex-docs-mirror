# Review outstanding indicators

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Investigate issues > Investigate cloud audit log issues > Review outstanding indicators
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-audit-log-issues/review-outstanding-indicators
Products: cortex-cloud-runtime, cortex-cloud
Summary: Evaluate investigation signals and reconstruct cloud activity around the triggering event.
Weigh how far the activity in a cloud audit log issue departs from historical baselines before deciding whether the issue is malicious.

Outstanding indicators compare the activity in the issue against historical baselines for the identities, IP addresses, and assets involved. The outstanding indicators section appears after the attack graph and is hidden when no indicators are available.

Indicators fall into two groups:

| Indicator group | Meaning | Use when |
| --- | --- | --- |
| Concerning indicators | Anomalous or suspicious behavior that points to potential risk. For example, the identity performed the operation on the asset for the first time. | Raise confidence that the issue is malicious, and prioritize the investigation. |
| Mitigating indicators | Expected behavior that establishes what is normal for the assets involved. For example, the identity regularly connects from the same country. | Weigh the issue as possible expected behavior. Confirm with the attack timeline before closing the issue. |

> **Note:** **Important:** Mitigating indicators don't clear an issue on their own. A stolen credential used from a usual location produces a mitigating indicator for location, while the operations stay malicious before deciding whether the issue is malicious.
