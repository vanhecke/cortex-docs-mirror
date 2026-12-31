# DC with AllowNT4Crypto enabled
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tech: T1558 (T1558)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/dc-with-allownt4crypto-enabled

## Description

Detects Domain Controllers with the AllowNT4Crypto registry setting enabled, which allows weak DES and RC4 Kerberos encryption types.

## Remediation

Disable the AllowNT4Crypto setting on the Domain Controller. Set the registry value HKLM\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters\AllowNT4Crypto to 0. Alternatively, use Group Policy: Computer Configuration > Administrative Templates > System > Net Logon > DC: Allow cryptography algorithms compatible with Windows NT 4.0 - set to Disabled. Reference: https://learn.microsoft.com/en-us/services-hub/unified/health/remediation-steps-ad/disable-the-allownt4crypto-setting-on-all-affected-domain-controllers
