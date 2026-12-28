---
description: >-
  Cases and issues go through various processes in Cortex AgentiX including
  ingestion, case/issue creation, planning, investigation, and response.
tags:
  - cortex-agentix
---

# Case and issue lifecycle

Cortex AgentiX uses the following for structured containers for all actionable security issues:

*   Issues

    Issues identify the problems that you need to solve in your environment. Cortex AgentiX creates issues when problems occur in your environment that cross defined thresholds or surpass your organization's accepted level of risk and threat tolerance. Issues are the primary focus of autonomous actions.

    There are several issue triggers, including:

    * SIEM issues
    * Mail issues
    * Security issues

    These issues are generated from third-party services, such as SIEMs, mailboxes, and data.
*   Cases

    Cases are a workbench for resolving security problems in your environment. Each case groups related issues, highlights the impacted assets, and provides essential data in one place. Cases help you stay focused on threats and risks that have the most impact on the organization's security, help you reduce noise in your environment, and guide you to resolution using automation actions that reduce time and effort.

    Cases serve as a broader, overarching container for complex or prolonged security investigations, capable of encompassing multiple related Issues over time, providing a holistic view and serving as a central point for intricate or multi-stage security incidents.

    For more information about cases and issues in Cortex AgentiX, see [Investigation and Response](../../detect-investigate-and-respond-to-threats/investigation-and-response).

Cortex AgentiX includes several out-of-the-box cases and issue types, fields, and layouts, some of which can be customized to suit your use case. You can also create custom fields and layouts as necessary. Cases can be created manually, from an API, or from an integration feed.

You can define integrations with your third-party security and incident management vendors. You can trigger events from these integrations that become cases/issues in Cortex AgentiX. You can run playbooks on these cases/issues to enrich them with information from other products in your system, which helps you complete the picture.

**Planning**

Before you begin configuring integrations and ingesting information from third parties, consider the following:

| Phase                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data ingestion              | Data ingestion is the entry point of all security data into Cortex AgentiX, which relies on integrations to pull in alerts, events, and data from third-party sources. Configure integrations with third-party products to start fetching events, such as potential phishing emails, authentication attempts, and SIEM events. For more information, see [Content configuration](broken-reference).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Configure correlation rules | <p>Correlation rules are logic-driven rules that detect complex attack patterns by analyzing relationships and behaviors across data sources and events, such as:</p><ul><li>Detecting multi-stage attacks</li><li>Tying related issues or activities together</li><li>Raising high-fidelity issues by enriching, filtering, or correlating data</li></ul><p>For example, you may want to set up a correlation rule to generate a single issue where a user triggers five or more failed login events from the same source IP within 10 minutes, or if multiple failed logins are followed by a successful login, raise a higher severity issue.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>NOTE: You don't always need to create a parsing rule before a correlation rule. Some ingested data is pre-parsed.</p></div><p>For more information, see What's a correlation rule?.</p> |
| Create case/issue domains   | <p>Consider whether you want to create case domains for your use case.</p><p>Every organization has unique incident response plans, escalation matrices, and remediation steps. Customizing cases allows you to align the platform's workflow precisely with your established internal processes. For example, a cyber incident response domain or a compliance and risk management domain. SOC analysts focus on active threats (cyber incident response), and GRC teams handle long-term risk (compliance and risk management).</p><p>For more information, see <a href="../../detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-and-issue-domains">Case and issue domains</a>.</p>                                                                                                                                                                                                   |
| Fields and layouts          | <p>Customize Cortex AgentiX security investigations by tailoring precisely to an organization's specific operational needs, workflows, and reporting requirements. This ensures the platform truly reflects the unique context of each SOC.</p><p>SOC engineers can create and manage unique data fields essential for capturing specific information (for example, business impact rating, affected Department, and design the visual presentation of an issue or case.</p><p>Cortex AgentiX relies on these definitions to understand what information to collect, where to store it, and how to present its findings, while human analysts interact with these structured views for efficient collaboration and oversight.</p><p>For more information, see <a href="customize-your-cases">Customize your cases</a>.</p>                                                                                                        |
| Playbooks                   | Configure playbooks for automated handling, enrichment, and disposition of issues once they are created. Set up triggers to run a playbook on an issue. For more information, see [Automations](../automations).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
