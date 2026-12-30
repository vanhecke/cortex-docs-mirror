# Policies

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Policies
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/policies
Part: 4 of 10
## Create an AppSec policy

> Creates a new Application Security policy.\
> \
> An application security policy defines how a system responds to application security threats. Each policy consists of **Conditions**, **Scope**, **Triggers**, and **Actions**. \
> \
> **Triggers** determine the execution context, such as a Pull Request, CI pipeline, registry scan, or periodic code scan, while **Actions** are executed only when both the **Condition** and **Scope** criteria are met. \
> \
> **Actions** can include generating a remediation issue for detection or actively blocking threats within the PR or CI workflow. \
> \
> > **Note:** To block threats in the CI workflow, you must integrate the Cortex CLI into your pipeline.\
> \
> For the fields you can use in `conditions` and `scope`, see the Supported Condition Fields and Supported Scope Fields tables.\
> \
> **Required role**: Any role with AppSec Policies (`app_sec_policies_edit`) set to **Edit**.\
> \
> **Required license:** Cortex XSIAM Premium: Application Security add-on. Cloud Posture and Cloud Runtime Security are included. Cortex XSIAM Enterprise or Cortex XSIAM NG SIEM: either the Cloud Posture add-on or Cloud Runtime Security, together with the Application Security add-on. Cortex XSIAM Enterprise Plus: not supported. Available on platform tenants only.\
> \
> #### Limitations\
> \
> Be aware of the following limitations when creating policies:\
> \
> ##### Trigger and Action Constraints by Finding Type\
> \
> 1. **Code & Image scanners Finding Types** (for example, `IAC_MISCONFIGURATION`, `SECRETS`, `VULNERABILITY`, `LICENSES`, `OPERATIONAL_RISK`, `CODE_WEAKNESS`, `MALWARE`, `MALICIOUS_PACKAGE`, `IMAGE_MISCONFIGURATIONS`, and `DAST` (Dynamic Application Testing))\
> \
>    * For **scope filters**, only the following parameters are supported:\
>      * Asset Type\
>      * Provider\
>      * Business Application Names\
>      * Application Business Criticality\
>      * Application Business Owner\
>      * Application Business Unit\
>      * Asset Id\
>      * Tags\
>      * Image Names\
>      * Source Branch\
>      * Repository Name\
>      * Repository Id\
>      * Is Public Repository\
>      * Has Deployed Assets\
>      * Has Internet-exposed deployed assets\
>      * Has deployed assets with Access to sensitive data\
>      * Has deployed assets with privileged capabilities\
>      * Repository labels\
>      * Image Architecture\
>      * Organization URL\
>    * The `category` parameter only supports `Application`, `Container Image` and `Repository` values.     \
>    * Setting the `overrideIssueSeverity` parameter is mandatory when `ciImage` or `imageRegistry` actions are enabled.\
> \
> 2. **CI/CD Risks Finding Type** (`CICD_RISKS` and `ATTESTATION`)\
> \
>    * Only the Code **Periodic Scan** trigger is supported.\
>    * Only the **reportIssue** action is available.\
>    * For **conditions**, the `category` parameter supports only the following values:\
>      * Category\
>      * Application\
>      * Azure Repos User\
>      * Bitbucket DataCenter User\
>      * Bitbucket User\
>      * GitHub Enterprise User\
>      * GitHub User\
>      * GitLab Self-Managed User\
>      * GitLab User\
>      * CI/CD Instance\
>      * CI/CD Pipeline\
>      * VCS Organization\
>    * For **scope filters**, only the following parameters are supported:\
>      * Category\
>      * Asset Type\
>      * Provider\
>      * Tags\
>      * Business Application Names\
>      * Asset Id\
>      * Application Business Criticality\
>      * Application Business Owner\
>      * CI/CD Instance Name\
>      * CI/CD Instance Id\
>      * CI/CD Pipeline Name\
>      * CI/CD Pipeline Id\
>      * VCS Collaborator Name\
>      * VCS Collaborator Email\
>      * VCS Collaborator MFA Enabled\
>      * VCS Collaborator Last Observed\
>      * VCS Organization Name\
>      * Repository Name\
>      * Repository Id\
>      * Is Public Repository\
>    \
> 3. **Drift Finding Type** (`DRIFT`)\
> \
>    * Only the Code **Periodic Scan** trigger is supported.\
>    * Only the **reportIssue** action is available.\
>    * For **conditions**, the `category` parameter only supports `Application` and `Repository` values.\
>    * For **scope filters**, only the following parameters are supported:\
>      * Category\
>      * Provider\
>      * Business Application Names\
>      * Application Business Criticality\
>      * Application Business Owner\
>      * Application Business Unit\
>      * Asset Id\
>      * Cloud Account\
>      * Cloud Region\
>      * Repository Name\
>      * Repository Id\
>      * Is Public Repository\
>      * Has Deployed Assets\
>      * Has Internet-exposed deployed assets\
>      * Has deployed assets with Access to sensitive data\
>      * Has deployed assets with privileged capabilities\
> \
> ##### General Policy Constraints\
> 1. **Third-Party Integration Data**\
> \
>    * For ingested data from third-party integrations:\
> \
>      * Only the **periodic** scan trigger is supported, along with the `ingestedData` action that must be explicitly configured.\
> \
> \
> 2. **Multiple Finding Types in Conditions**\
> \
>    * When selecting multiple `Finding Type` values within a single condition, only common filters across those types are available.\
>    * To use filters specific to a `Finding Type`, add another condition group that is separated by the **OR** operator.\
> \
> 3. **Condition and Scope Depth**\
> \
>    * The UI supports up to **2 levels** of depth for conditions and scope.\
>    * The API allows up to **10 levels** of depth for more complex policy configurations.\
> \
> 4. **Scope vs. Asset Groups**\
> \
>    * You must define either a **scope** (detailed asset filters) or specify **assetGroupIds**, but **not** both in the same policy.\
>    * If both fields are defined (contain values), then only the **assetGroupIds** will be applied and the **scope** will be ignored.\
> \
> 5. **Empty Results during Configuration**\
> \
>    * `Conditions` and `scope` filters may return **empty results** during policy configuration.\
>    * Policies can still be saved for future use. \
>    * Once the policies are active, they will evaluate the conditions and trigger defined actions if matching results are found.

