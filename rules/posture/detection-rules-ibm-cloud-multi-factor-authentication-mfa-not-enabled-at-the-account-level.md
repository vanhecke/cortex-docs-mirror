# IBM Cloud Multi-Factor Authentication (MFA) not enabled at the account level
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_IAM_ACCOUNT
Clouds: IBM_CLOUD
FID: 60000763
FType: IBM Cloud Multi-Factor Authentication (MFA) not enabled at the account level
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1556.006 (T1556.006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-multi-factor-authentication-mfa-not-enabled-at-the-account-level

## Description

Accounts without multi-factor authentication enforced at the account level allow every user to authenticate with a single factor, so one stolen or guessed password is sufficient to obtain an interactive session. Account-level multi-factor settings apply uniformly to users in the account, closing the gap left when enforcement depends on individual users opting in. Passwords are routinely recovered through phishing, reuse across unrelated services and credential-stuffing against earlier breaches, and none of those techniques require any interaction with the target environment. Where a second factor is not required, a successful password attack yields a working session immediately, with the permissions of the compromised user and no further barrier. Administrative users are the natural target, so the first account compromised is often the most privileged. The effect is that the strength of the entire identity perimeter reduces to password hygiene the organisation cannot observe or enforce. Detection is also weakened: an attacker signing in with valid credentials resembles a legitimate user, so the intrusion surfaces only through secondary behavioural signals. Enforce multi-factor authentication at the account level for all users rather than relying on per-user configuration. Prefer phishing-resistant factors, confirm that break-glass identities are covered by a documented alternative control, and alert on changes that weaken or disable the account-level setting.

## Remediation

Manual steps: IBM IAM Account - Manual remediation steps: Follow the below mentioned URL to enable IBM MFA: https://cloud.ibm.com/docs/account?topic=account-enablemfa#enabling
