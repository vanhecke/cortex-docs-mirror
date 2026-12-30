# Certificate template with the No Security Extension flag set (ESC9)

ID: posture/detection-rules-certificate-template-with-the-no-security-extension-flag-set-esc9
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0004 (TA0004) (TA0004), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AD CS certificate templates that have the CT_FLAG_NO_SECURITY_EXTENSION flag (0x80000) set in the msPKI-Enrollment-Flag attribute. This flag disables the security extension that tracks the certificate requester, enabling an attacker who compromises a host to change its dnsHostName to impersonate a Domain Controller and request a certificate on its behalf. This is known as the ESC9 attack vector (CVE-2022-26923).

## Response

Edit the certificate template and unset the CT_FLAG_NO_SECURITY_EXTENSION flag (0x80000) from the msPKI-Enrollment-Flag attribute. This can be done by subtracting 524288 from the current msPKI-Enrollment-Flag value using ADSI Edit or PowerShell: Open ADSI Edit and navigate to CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration Find the affected template and edit the msPKI-Enrollment-Flag attribute Subtract 524288 (0x80000) from the current value Alternatively, ensure the May 2022 security update (KB5014754) is applied to all Domain Controllers, which mitigates CVE-2022-26923 by enforcing strong certificate mapping.
