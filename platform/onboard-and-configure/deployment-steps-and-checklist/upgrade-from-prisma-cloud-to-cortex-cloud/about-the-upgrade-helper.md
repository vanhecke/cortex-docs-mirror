# About the Upgrade Helper
> Learn how the Upgrade Helper supports your migration to Cortex.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud/about-the-upgrade-helper, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud/about-the-upgrade-helper

If you are a Prisma Cloud customer, you can use the Upgrade Helper to copy data from your Prisma Cloud tenant to your new Cortex tenant. If you have not received your entitlement details to activate your Cortex tenant, contact your account team to learn more about tenant activation and the upgrade process.

**Note:**
Your Prisma Cloud tenant remains available and fully operational during the agreed upgrade period.

The Upgrade Helper provides a gradual and flexible upgrade experience, while Prisma Cloud and Cortex run in parallel during the transition period. It enables you to copy configurations from your Prisma Cloud tenant into your Cortex tenant at your own pace.

*   Administrators can use the Upgrade Helper at any stage of the upgrade process, as many times as needed. If you copied a record previously, it gets updated and overwritten with the latest details from Prisma Cloud during each run.

    For example, when you copy custom permission groups the second time, all custom roles that you previously created in the Cortex tenant are overwritten with the latest configurations.
* Choose exactly what to copy and what to skip. This allows you to choose a clean start or do a selective migration of content.
* The Upgrade Helper does not modify any existing content in your Prisma Cloud tenant.

The following table lists the types of content that are copied from your Prisma Cloud tenant to your Cortex tenant during the upgrade process:

| Upgrade Helper Section | Content Item Name in Prisma Cloud | Content Item Name in Cortex |
|---|---|---|
| Global Configurations | Permission Groups and Roles | Roles and User Groups |
| CSPM Configurations | Policies | Rules |
| Custom Alert Rules | Custom Policies | |
| Notifications | Automation Rules | |
| Custom Compliance Standards | Custom Compliance Standards | |
| CWP Configurations | Rules and Their Collections | Policies and Their Asset Groups |
| Application Security Configurations | Policy Labels | Application Security Rule Labels |
| Custom Policies | Application Security Custom Rules | |
| Enforcement Rules | Application Security Policies | |
| Non-default Scanned Branches | Non-default Scanned Branches | |
| Git History & Validate Secrets | Git History & Validate Secrets | |
| Developer Suppressions | Application Security Policies | |
| AppDNA Discovery Criteria | Application Criteria | |
