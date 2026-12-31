# View compliance issues
> Find issues related to compliance standards, categories, and controls by filtering the Issues page.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets/view-compliance-issues, cortex-xdr/detect-investigate-and-respond-to-threats/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets/view-compliance-issues, cortex-cloud-posture-management/compliance/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets/view-compliance-issues, cortex-cloud-runtime-security/compliance/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets/view-compliance-issues

When a detection rule that is associated with a compliance control creates an issue, the issue is linked to the compliance standard, category, and control that it violates. You can use this information to find all the issues that affect a specific standard or control.

Use the compliance filters on the **Issues** page to narrow the issues table to a specific standard, category, or control.

1. Go to **Cases & Issues** → **Issues**.
2. Add the **Compliance Standard** filter and select one or more standards, for example, PCI-DSS or NIST SP 800-53.\
   The table displays only the issues that violate controls in the selected standards.
3. (Optional) To narrow the results to a group of related controls, add the **Compliance Category** filter and select one or more categories.
4. (Optional) To find the issues for a specific control, add the **Compliance Control** filter and select one or more controls.
5. (Optional) You can combine the compliance filters with other **Issues** page filters, such as severity or status, to focus on the issues that matter most.
6. Review the filtered results. To see the standards and controls that an issue violates, click the issue to open its card. For more information, see [Issue card](../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-card~xsiam.md).
