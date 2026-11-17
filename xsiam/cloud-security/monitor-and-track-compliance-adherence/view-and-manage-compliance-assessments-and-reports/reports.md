---
description: >-
  View, export, and manage historical Cortex XSIAM compliance assessment
  reports.
tags:
  - cortex-xsiam
---

# View compliance assessment reports

When creating a compliance assessment profile, you can optionally generate a compliance assessment report in a PDF or CSV format for immediate viewing or download or schedule recurring reports to continue monitoring compliance over time. The advantage of the reports is that they can be made available to compliance auditors who do not have access to Cortex.

Once generated, these reports can be viewed, downloaded, or deleted from the **Reports** page available from **Posture Management → Compliance → Reports.**

The table listing reports displays report details, including:

* **Standard Name**: The name of the standard for which the report was generated.
* **Assessment Profile**: The name of the assessment profile for which the report was generated.
* **Asset Group**: The assessed asset group.
* **Score:** The overall compliance scope for the asset group.
* **Controls Status**: The breakdown of passed and failed controls.
* **Failed Controls by Severity**: The breakdown of failed controls by severity.
* **Evaluation Time (UTC)**: The time when the assessment was created, adjusted to Coordinated Universal Time (UTC).
* **Assessment Profile ID**: The ID of the assessment profile for which the report was generated.

{% hint style="info" %}
The Evaluation time indicates when the compliance assessment was last performed, not when the report was generated. Because compliance assessments occur every six hours, the Evaluation Time typically precedes the actual report generation time.
{% endhint %}

## Download a compliance assessment report

You can export the results of an existing compliance assessment to PDF or CSV format using these steps.

**Prerequisites**: A report is generated for an assessment profile if **Generate a scheduled report** was selected during assessment profile configuration. For more information, see [use-an-assessment-profile-to-run-compliance-checks-on-your-assets](../use-an-assessment-profile-to-run-compliance-checks-on-your-assets "mention").

1. Navigate to **Posture Management → Compliance → Reports.**
2. Right-click a report file in the table and select **Export to PDF** or **Export to CSV.**

## Report content

The downloaded files contain the following information:

| Exported file type | Information Included                                                                                                                                                                                                                                             | File retention after report generation | Restrictions                                                                                                                                    |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| PDF                | An executive summary, as well as category-level and control-level breakdowns, complete with rule violations and clear remediation steps for any failed controls.                                                                                                 | Up to six months                       | A PDF report is truncated at 5000 rules to keep the file size within limits. Export the report to a CSV format to get a complete list of rules. |
| CSV                | A report detailing assets, controls, rules, and remediation steps. Each row in a CSV report represents a single compliance check, detailing a specific asset, the security rule applied to it, whether it passed or failed, and how to remediate any violations. | Up to three days                       | A CSV report is restricted to a maximum of 1,000,000 records.                                                                                   |

### PDF report content

A compliance report PDF starts with high-level summaries and cascades down to specific technical checks, featuring category and control-level breakdowns. Failed controls display the specific rule violations, complete with descriptions and actionable remediation steps.

{% hint style="info" %}
A PDF report is truncated at 5000 rules to keep the file size within limits. Export the report to a CSV format to get a complete list of rules.
{% endhint %}

Here are the unique sections found in a compliance report PDF:

* **Cover page**: This introductory section defines the basic parameters of the scan, including the report title, the specific asset group or scope being evaluated, the date and time the report was generated, and the applicable cloud accounts and regions.
* **Table of contents**: A structural overview listing the core categories evaluated in the report.
* **Executive summary**: A high-level, visual dashboard providing the overall and category-level compliance score and the breakdown of the total number of controls and assets by their current status, such as Passed, or Failed.
* **Category overviews**: These sections group related security controls together. Each category overview displays an aggregated score and a breakdown of the specific controls and assets evaluated within that group.
* **Control overviews**: This section drills down into individual security controls. It includes a detailed description of the control's purpose, its severity level, and the overall pass/fail status for the assets evaluated against it.
* **Specific rules**: Under each control, the report lists the specific technical rules executed by the scanner to verify compliance. Each rule includes a description of the risk, the severity, and the number of assets evaluated.
* **Failed assets and remediations**: When a rule is violated, the report lists the specific assets that failed and provides actionable remediation instructions to fix the misconfiguration.

### CSV report content

Each row in a CSV report represents a single compliance check, detailing a specific asset, the security rule applied to it, whether it passed or failed, and how to remediate any violations.

{% hint style="info" %}
A CSV report is restricted to a maximum of 1,000,000 records.
{% endhint %}

A CSV report includes the following columns:

* **ASSET\_ID**: A unique alphanumeric hash or identifier assigned to the specific resource being evaluated.
* **ASSET\_NAME**: The human-readable name of the evaluated resource.
* **ASSET\_TYPE**: The classification of the resource.
* **ASSET\_CLOUD\_ACCOUNT\_ID**: The designated identifier for the cloud environment or account hosting the asset.
* **PROVIDER**: The cloud service provider facilitating the environment.
* **TAGS**: Key-value metadata labels attached to the asset for internal categorization or billing.
* **REGION**: The geographical cloud region where the asset is actively deployed.
* **REALM**: The security realm, tenant, or logical grouping managing the asset.
* **ORGANIZATION**: The overarching corporate entity or organizational unit mapped to the environment.
* **ASSET\_STRONG\_ID**: A strictly unique, platform-specific identifier used to track the asset over time across different scans.
* **CONTROL\_REVISION\_ID**: A unique numerical identifier tracking the specific revision or version of the CIS control being tested.
* **CONTROL**: The formal CIS Benchmark section number and description.
* **RULE\_ID**: A UUID representing the exact version of the platform rule mapped to the CIS control.
* **RULE\_NAME**: The plaintext name of the rule executed during the scan.
* **RULE\_TYPE**: The technological scope or environment targeted by the rule.
* **SEVERITY**: The designated risk level associated with violating the rule (such as low, medium, high).
* **REMEDIATION\_STEPS**: Detailed, actionable instructions on how to modify the asset's configuration to comply with the rule, often including the operational impact of making the change.
* **STATUS**: The final boolean or state result of the assessment for that specific asset and rule (such as PASSED, FAILED).
* **SOURCE**: The origin of the evaluation record, indicating how the status was derived (such as Scan Log, Finding).
