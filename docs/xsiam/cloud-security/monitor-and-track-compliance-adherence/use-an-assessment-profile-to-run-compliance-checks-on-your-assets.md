# Use an assessment profile to run compliance checks on your assets

Path: Cortex XSIAM Documentation > Cloud Security > Monitor and track compliance adherence > Use an assessment profile to run compliance checks on your assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/compliance/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/compliance/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/monitor-and-track-compliance-adherence/use-an-assessment-profile-to-run-compliance-checks-on-your-assets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Create assessment profiles to evaluate selected asset groups against compliance standards in Cortex XSIAM.

## What is a compliance assessment profile?

The compliance assessment profiles are configurations that define which standard to run on which asset group. An assessment profile runs scans on asset groups to check whether the assets adhere to a specific standard.

Compliance assessment profiles can be managed from **Posture Management → Compliance → Assessment Profiles.**

## Create a new assessment profile

To create a new assessment profile, select a compliance standard and one or more asset groups you want to run it on.

1. Under **Posture Management → Compliance → Assessment Profiles**, click **Create New Assessment**.
2. Define assessment profile metadata, including:
   * Profile name
   * Description (optional)
   * Optionally schedule generating a report.
     1. Enter one or more report email recipients, clicking `enter` or
     2. Set the cadence for the report generation.
   * (Optional) Select **Include controls overview** to add a detailed control breakdown to the PDF report. For details, see [Include controls overview in PDF reports](#include-controls-overview-in-pdf-reports).
3. Click **Next**.
4. Select a compliance standard to associate with the assessment profile.
5. Select an asset group to run the standard against.
6. Click **Next**.
7. Review the profile details in the **Summary** and click **Create**.\
   \
   The assessment profile evaluates the compliance posture and generates a report at the optionally defined cadence, and sends it to the defined emails.

## Include controls overview in PDF reports

The **Include controls overview** checkbox on the first page of the assessment profile wizard controls whether the PDF report generated for the profile includes a detailed **Control Overview** section. It applies to PDF reports only. It does not change the assessment results displayed in Cortex, the scores, or the content of CSV exports.

When you select **Include controls overview**, the PDF report includes the standard sections (cover page, table of contents, executive summary, and category overview) plus the following:

*   **Control Overview section**: Each assessed control starts on its own page and includes:

    * The control name, linked to the control in Cortex, the assessment date, and the asset scope.
    * The control score, severity, status, and the number of assets that passed and failed, linked to the corresponding assets.
    * The control description.
    * Each assessed rule in the control, with its name, status, severity, and the number of passed and failed assets. For failed rules, the report includes a sample of the failed assets, with a count of the remaining assets, and the remediation guidance.

    Controls that are entirely **Not Assessed** are not included.
* **Table of contents**: An **All control overviews** link to the Control Overview section.
* **Category pages**: Links to the related controls in the Control Overview section.

If you clear the checkbox, the report includes only the standard sections.

### Report size limit

To keep the PDF at a manageable size, the Control Overview section is limited to a maximum number of rules. If the report contains more rules than the limit, the entire Control Overview section is omitted from the PDF, together with the related table of contents and category links. A note at the end of the report states the limit and provides a link to download the full CSV export, which lists all entries.

You can change the setting at any time by editing the assessment profile. Changing it doesn't affect existing assessment results, and it applies to reports generated after the change.

## Manage existing assessment profiles

Compliance assessment profiles can be managed from **Posture Management → Compliance → Assessment Profiles.** Right click on the profile to disable, edit, or delete an existing profile.
