---
description: >-
  Create assessment profiles to evaluate selected asset groups against
  compliance standards in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Use an assessment profile to run compliance checks on your assets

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

## Configuring assessments for custom compliance standards based on custom cloud security rules

When using custom compliance standards based on custom cloud security rules make sure to create a cloud security policy including your custom rules to ensure accurate assessment results are generated

While a majority of these guidelines reflect standard practices applicable to other use cases, when using custom compliance standards based on custom cloud security rules make sure to create a cloud security policy including your custom rules to ensure accurate assessment results are generated.

The following table describes the components that are necessary to configure custom compliance standards based on custom rules to ensure that the standard will be assessed against a configured scope of assets:

| **Component**                    | **Requirements**                                                                                                                                                                                                                                                                                                                                                                                                                                                           | **Documentation link**                                                                                                                                                     |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Custom compliance standard**   | Create a custom compliance standard as usual.                                                                                                                                                                                                                                                                                                                                                                                                                              | [Create a custom standard](../choose-compliance-standards-from-the-compliance-catalog/use-a-built-in-or-custom-standard#create-a-custom-standard)                          |
| **Custom compliance controls**   | Create custom compliance controls and populate the custom standard with the relevant custom controls.                                                                                                                                                                                                                                                                                                                                                                      | [Create a custom control](../choose-compliance-standards-from-the-compliance-catalog/use-a-built-in-or-custom-control#create-a-custom-control-to-use-in-a-custom-standard) |
| **Custom cloud security rules**  | Create custom cloud security rules, which implement the detection capabilities necessary to determine the status of the corresponding controls. When creating the rules, make sure to associate them with the relevant custom compliance controls.                                                                                                                                                                                                                         | [Create custom cloud security rules](../rules-and-policies/cloud-security-rules-and-policies/create-and-manage-cloud-security-rules)                                       |
| **Asset group**                  | Create an asset group which includes the appropriate scope of assets based on the intended purpose of the custom compliance standard.                                                                                                                                                                                                                                                                                                                                      | [Create an asset group](../../detect-investigate-and-respond-to-threats/asset-management/asset-groups)                                                                     |
| **Assessment profile**           | Create an assessment profile for the custom standard using the asset group created above. Configure reporting as desired.                                                                                                                                                                                                                                                                                                                                                  | [Create an assessment profile](use-an-assessment-profile-to-run-compliance-checks-on-your-assets)                                                                          |
| **Custom cloud security policy** | <p>To guarantee accurate assessment results, you must create a custom cloud security policy that incorporates all rules from the custom compliance standard. This is required because custom cloud security rules do not automatically generate findings. When creating the policy, make sure that the policy includes:</p><ul><li>The custom compliance standard as the rule scope.</li><li>The asset group used for the assessment profile as the asset scope.</li></ul> | See below                                                                                                                                                                  |

### Create a cloud security policy with the correct rules and scope

When creating a cloud security policy, make sure it fulfills the requirements listed above.

1. Navigate to **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Security**.
2. Click **Create Policy**.
3. On the **Details** page, provide Policy Name, Description, and Labels (optional).
4. Click **Next**.
5. (Important) On the **Rules** page, select **All Matching Filter Criteria**. Next, select “Compliance Standards”, “Contains”, and then select your custom compliance standard. This ensures that all the cloud security rules from your custom compliance standard are attached to the cloud security policy.\
   ![](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-eab1d24c267e8105789282325d2dd445e92d5870%2Fimage%20\(11\).png?alt=media)
6. Click **Next**.
7. (Important) On the **Scope** page, select **From Asset Groups** and then select the asset group used for the assessment profile:\
   ![](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-d102a7a5fcc887f2ede31a713aec609945dca251%2Fimage%20\(12\).png?alt=media)
8. Click **Done** to save the policy.
