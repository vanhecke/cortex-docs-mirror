# Only Account Owners, Authors or Shared with users can edit or delete business rules
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: BUSINESSMAP_INSTANCE
FID: 160002562
FType: Only Account Owners, Authors or Shared with users can edit or delete business rules is not disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/only-account-owners-authors-or-shared-with-users-can-edit-or-delete-business-rules

## Description

Allow only Account Owners, authors of business rules, or users with whom the business rule is shared to edit or delete business rules. If disabled, users with Manage Business Rules admin privilege will be able to edit or delete business rules too. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log into the application. Click on the 'Gear icon' on top right corner. Navigate and click on 'Security & Audit' section. Navigate to the 'Only Account Owners, Authors or Shared with users can edit or delete business rules' section. Toggle the 'Only Account Owners, Authors or Shared with users can edit or delete business rules' to the suggested value.
