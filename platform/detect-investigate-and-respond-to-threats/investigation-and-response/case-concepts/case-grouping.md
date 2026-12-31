# Case grouping
> Learn how Cortex automatically groups related issues and artifacts into unified cases.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-grouping, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/case-concepts/case-grouping, cortex-cloud-posture-management/cases-and-issues/case-concepts/case-grouping, cortex-cloud-runtime-security/cases-and-issues/case-concepts/case-grouping, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/case-grouping

Case grouping is a Precision AI™-powered capability that eliminates alert fatigue by automatically consolidating related issues and artifacts into a single unified case. Case grouping links issues that originate from the same attack flow or involve the same entity to reveal the full scope of a case. This approach replaces manual correlation with automated context, allowing you to focus on resolving complete problems rather than triaging isolated events.

[only XSIAM XDR CLOUD-PM AGENTIX]

**Warning:**
Case grouping is supported for Security and Posture domains only.

[/only]

### **Grouping methodologies**

[only XSIAM]

The key grouping methodologies of case grouping in Cortex XSIAM are:

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

The key grouping methodologies of case grouping are:

[/only]

* **Artifact association:** Groups issues that share core artifacts (for example, SHA256, HostName, UserName).
* **Exact match detection:** Groups similar detections for the same entities.
* **Related entities:** Groups detections involving related assets within a close timeframe to highlight possible connections.

[only CLOUD-RT]

**Note:**
**Note:**\
Related cloud issues group into one case, so you can investigate a cloud attack as one story. For details, see [Investigate cloud attack](../../../cases-and-issues/investigation-and-response/investigate-issues/investigate-cloud-attack.md).

[/only]

### **Case grouping qualification**

When a new issue is triggered, it is evaluated to determine if it meets the criteria for case promotion. If the issue qualifies, the system uses case grouping logic to correlate the issue with an existing case; if no match is found, a new case is generated.

**Note:**
The case grouping logic is dynamic and may be updated to reflect ongoing research and threat relevance.

Issues with the following conditions automatically qualify for case grouping:

* Assigned to the **Security** domain with **Medium** severity or higher.
* Assigned to the **Posture** domain with **Medium** severity or higher.

While case grouping is active, Cortex can continue to link new issues to a case, however, to keep cases manageable, specific grouping thresholds are enforced. For more information see [Case thresholds](../overview-of-cases/case-thresholds.md).

In cases with multiple linked issues, you can see the connection between the issues and the case grouping status (active/inactive) in the [Grouping Graph](../analyze-and-resolve-cases/analyze-case-details/grouping-graph~xsiam.md).

### **Grouping artifacts**

The grouping algorithm evaluates extracted artifacts to determine whether an issue should join an existing case or initiate a new one. Each artifact type is governed by specific logic that accounts for its unique lifecycle and reliability. For example, grouping by Username may be subject to temporal constraints, while IP address logic varies based on whether the address is public, private, or dynamically allocated (DHCP).

These proprietary grouping logics are continuously tuned and updated. As a result, artifact behavior and correlation may change over time.

[only XSIAM XDR CLOUD-RT]

If you set up custom detections with correlation rules that trigger issues, you can influence the grouping of the triggered issues by mapping specific fields in your configuration. For more information, see [Optimize case grouping in correlations](../../../configure-cortex-xsiam/customize-cases-and-issues/optimize-case-grouping-in-correlations.md).

[/only]

[only CLOUD-PM]

If you set up custom detections with correlation rules that trigger issues, you can influence the grouping of the triggered issues by mapping specific fields in your configuration. For more information, see Optimize case grouping in correlations.

[/only]

[only XSIAM CLOUD-PM CLOUD-RT]

### **Integration with SmartScore**

Case grouping and SmartScore work together to improve triage efficiency. While case grouping provides the full context of an attack, **SmartScore** assigns a numerical value to that context, indicating the urgency and impact of the case. This allows you to prioritize the most critical cases first.

[/only]

[only CLOUD-PM]

### Limitations

Case grouping is natively supported within built-in domains only, for example Security.

[/only]

[only AGENTIX]

If you set up custom detections with correlation rules that trigger issues, you can influence the grouping of the triggered issues by mapping specific fields in your configuration. For more information, see [Create a correlation rule](../../../configure-cortex-agentix/cases-and-issues-configuration/whats-a-correlation-rule/create-a-correlation-rule.md).

[/only]
