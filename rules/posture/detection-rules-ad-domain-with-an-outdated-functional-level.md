# AD domain with an outdated functional level

ID: posture/detection-rules-ad-domain-with-an-outdated-functional-level
Severity: Low
Type: Detection
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies Active Directory domains running at an outdated functional level (Windows Server 2012 R2 or lower). Outdated levels lack critical security enhancements available in newer versions.

## Response

Raise the domain functional level to the latest supported version (at least Windows Server 2016). Before raising the level, ensure all Domain Controllers in the domain are running the target Windows Server version or higher. Use the Active Directory Domains and Trusts console or PowerShell: Set-ADDomainMode -Identity -DomainMode Windows2016Domain. This operation is irreversible, so plan and test accordingly.
