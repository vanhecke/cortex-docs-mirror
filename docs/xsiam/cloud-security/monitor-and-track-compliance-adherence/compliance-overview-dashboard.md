# Compliance Overview Dashboard

Path: Cortex XSIAM Documentation > Cloud Security > Monitor and track compliance adherence > Compliance Overview Dashboard
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/monitor-and-track-compliance-adherence/compliance-overview-dashboard
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/compliance/monitor-and-track-compliance-adherence/compliance-overview-dashboard
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/compliance/monitor-and-track-compliance-adherence/compliance-overview-dashboard
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/monitor-and-track-compliance-adherence/compliance-overview-dashboard
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Monitor organization-wide Cortex XSIAM compliance scores, standards, failed controls, and asset group performance.

The **Compliance Overview Dashboard** is an out-of-the-box dashboard that presents a centralized view of your organization's compliance performance against industry standards and your own internal security frameworks.

<figure><figcaption></figcaption></figure>

The Compliance Overview Dashboard provides an immediate and clear visual representation of the organization’s overall compliance posture. By integrating a comparative view, the dashboard allows you to evaluate performance across the monitored environment against assessed compliance standards.

### How to access

1. Navigate to **Dashboards & Reports** → **Dashboard.**
2. From the dashboard header, a drop-down menu lists all available predefined and custom dashboards. Find the **Compliance Overview** dashboard on that list and click on it.

### Dashboard filters

The global filters enable you to refine dashboard data for more granular analysis. You can filter the view using six filters:

* **Standard:** Select specific frameworks such as CIS, NIST, or PCI DSS.
* **Category:** Narrow results by high-level groupings within a chosen standard.
* **Control:** Drill down into specific compliance controls.
* **Assessment:** Isolate results from one or more specific compliance assessment runs.

Click **Run** to apply the selected filters.

Click **Reset Filters** to clear all filters.

### Refreshing the dashboard

The **Last updated** date on top of the page provides the time stamp for when the dashboard was last updated. The widgets and filters are refreshed every 10 minutes. You can refresh the content of each widget manually by clicking on **Refresh**.

> **Note:** **NOTE**
>
> **Note:** If you just created an assessment profile, it may take up to 10 minutes for it to appear in the Assessment filter. As a workaround, you can refresh the URL in the browser.

### Dashboard widgets

The dashboard includes the following information:

- **Compliance Overview**: **Compliance Score:** An aggregated percentage representing overall adherence across all active standards and assets. For more information, see [Compliance score](view-and-manage-compliance-assessments-and-reports.md).
- **Compliance Overview**: **Assets Assessed:** The total number of unique cloud resources currently being evaluated against compliance rules.
- **Compliance Overview**: **Total Assets:** The complete inventory of discovered assets, including those not currently included in a compliance assessment profile.
- **Compliance Standards Overview**: Displays compliance progress (“Compliance Score”) against specific standards. This widget displays up to 200 standards sorted by compliance score in descending order.
- **Failed Controls by Severity**: **Critical:** Immediate risks that require urgent remediation.
- **Failed Controls by Severity**: **High:** Significant security gaps.
- **Failed Controls by Severity**: **Medium:** Moderate deviations from best practices.
- **Failed Controls by Severity**: **Low:** Minor deviations from best practices.
- **Failed Controls by Severity**: **Informational:** Observations that do not necessarily impact the score but provide environmental context.
- **Most Failed Controls**: Identifies 10 specific security controls causing the highest volume of failures. For each control, it shows which standards it belongs to and provides the raw count of resources failing that specific check.
- **Most Compliant Asset Groups**: Lists 10 asset groups with the highest compliance scores, sorted in descending order. Shows compliance score of asset groups, in descending order. This section highlights high-performing segments of the environment. This allows administrators to validate that security policies are effectively applied in production environments.
- **Least Compliant Asset Groups**: Lists 10 asset groups with the lowest compliance scores, sorted by compliance score in ascending order.
