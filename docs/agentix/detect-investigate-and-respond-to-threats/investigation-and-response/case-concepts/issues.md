# Issues

Path: Cortex AgentiX Documentation > Detect, Investigate, and Respond to Threats > Investigation and Response > Case concepts > Issues
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/case-concepts/issues
Products: cortex-agentix
Summary: Understand how issues identify security risks within Cortex AgentiX cases.
Issues identify the problems that you need to solve in your environment. Cortex AgentiX creates issues when problems occur in your environment that cross defined thresholds, or surpass your organization's accepted level of risk and threat tolerance.

Each issue comprises a defined framework of:

* **What happened:** A description of the problem
* **How is your environment impacted:** Affected assets or the impact of this issue in your environment
* **Contributing evidence:** Data that supports our analysis and observations
* **Recommended actions:** Automations, playbooks, and manual suggestions

Issues are created from events that occur in your environment. When an issue is created, Cortex AgentiX assesses the content of the issue and assigns it to a new or existing case. In addition, according to the content of the issue, it is assigned to a domain that reflects the operational use case of the issue, such as **Security** or **Health**. Using case grouping logic, Cortex AgentiX then determines whether to link the issue to a case.

When you open a case, you can see all issues that are linked to the case. Review the **Grouping graph** to see why the issues were grouped together in the case. For more information about how issues are grouped in cases, see [Case grouping](case-grouping.md).

In addition, Cortex AgentiX offers the flexibility to:

* Create issues from custom rules that you define. For example, correlation rules. For more information about setting up rules, see [What's a correlation rule?](../../../configure-cortex-agentix/cases-and-issues-configuration/whats-a-correlation-rule.md).
