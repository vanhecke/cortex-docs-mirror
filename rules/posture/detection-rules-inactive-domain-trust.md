# Inactive domain trust

ID: posture/detection-rules-inactive-domain-trust
Severity: Medium
Type: Detection
MITRE: T1558 (T1558) (T1558)
Tactics: TA0003 (TA0003) (TA0003), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory domain trusts where the trust account password has not been changed for more than 365 days, indicating the trust may be inactive. An inactive trust with a stale shared secret can be exploited by an attacker to issue fake Kerberos tickets and use the trust as a backdoor. The remote domain may no longer exist or may have connectivity issues preventing automatic password rotation.

## Response

Verify network connectivity to the remote domain. If the remote domain no longer exists, remove the trust using Remove-ADTrust -Identity <trust_name> or Active Directory Domains and Trusts (domain.msc). If the remote domain exists but the trust is stale, reset the trust shared secret using netdom trust <local_domain> /domain:<remote_domain> /Reset. Investigate why automatic secret rotation is not occurring.
