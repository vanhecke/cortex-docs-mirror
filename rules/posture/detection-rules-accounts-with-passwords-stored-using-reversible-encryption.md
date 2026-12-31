# Accounts with passwords stored using reversible encryption
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/accounts-with-passwords-stored-using-reversible-encryption

## Description

Identifies accounts configured to store passwords using reversible encryption. This setting effectively stores the password in plain text and exposes it to DCSync and offline attacks.

## Remediation

Disable reversible encryption for the account by unchecking 'Store password using reversible encryption' in the account properties or via Group Policy. Reset the password after disabling this setting to ensure the password is stored securely. Review Fine-Grained Password Policies to ensure no policy enforces reversible encryption.
