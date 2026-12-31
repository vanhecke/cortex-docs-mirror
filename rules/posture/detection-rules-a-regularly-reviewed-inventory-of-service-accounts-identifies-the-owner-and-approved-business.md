# A regularly reviewed inventory of service accounts identifies the owner and approved business use case
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT; WORKDAY_TENANT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/a-regularly-reviewed-inventory-of-service-accounts-identifies-the-owner-and-approved-business

## Description

While unnamed accounts, such as service accounts and root accounts, are often necessary for automation, they also pose a threat to app security if compromised. To ensure accountability for service account access, maintain an inventory of the accounts, including the owner of the account, department, and the authorized business use case and enable access to only those areas of the app that are necessary for the use case. Review the inventory regularly and remove service accounts that are no longer needed.

## Remediation

Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Resolve unsecure account attributes, Please follow steps below to remediate violation for : Remove shares from the root folder Workday: Workday Tenant - Please follow steps below to remediate violation for : Payroll Web Services - Do Not Allow Add/Update for Worker as Self
