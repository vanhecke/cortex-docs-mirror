# Computer account with old password
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/computer-account-with-old-password

## Description

Identifies computer accounts with passwords that have not been changed for over 90 days. Computer accounts should automatically rotate their passwords every 30 days. Failure to do so could indicate evidence of tampering or legacy system misconfigurations.

## Remediation

Investigate why the computer account has not rotated its password. Verify the machine is still active and connected to the domain. If the machine is decommissioned, disable or remove the computer account. If the machine is active, reset the computer account password using 'Reset-ComputerMachinePassword' or rejoin the machine to the domain.
