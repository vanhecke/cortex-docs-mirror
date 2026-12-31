# Use limited administrative roles
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000253
FType: Use limited administrative roles is not required
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/use-limited-administrative-roles

## Description

Limited administrators are users who have more privileges than standard users but not as many privileges as global admins. Leveraging limited administrator roles to perform required administrative work reduces the number of high value high impact global admin role holders you have. Assigning users roles like Password Administrator or Exchange Online Administrator instead of Global Administrator reduces the likelihood of a global administrative privileged account being breached. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page Select the Improvement action “Use limited administrative roles” Click on the tab titled “Implementation” for remediation instructions.
