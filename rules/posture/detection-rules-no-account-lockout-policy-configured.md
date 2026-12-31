# No account lockout policy configured
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/no-account-lockout-policy-configured

## Description

Identifies Active Directory domains where no account lockout policy is configured (lockout threshold is 0 or not set). Without an account lockout policy, brute-force password attacks are completely unrestricted.

## Remediation

Configure an account lockout policy for the domain. This can be set via Group Policy: Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy. Set the 'Account lockout threshold' to a reasonable value (e.g., 5-10 failed attempts). Also configure 'Account lockout duration' (e.g., 30 minutes) and 'Reset account lockout counter after' (e.g., 30 minutes). Alternatively, use PowerShell: Set-ADDefaultDomainPasswordPolicy -LockoutThreshold 10 -LockoutDuration 00:30:00 -LockoutObservationWindow 00:30:00. Ensure the change is applied to the Default Domain Policy GPO.
