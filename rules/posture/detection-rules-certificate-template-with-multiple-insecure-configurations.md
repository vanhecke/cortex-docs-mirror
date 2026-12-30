# Certificate template with multiple insecure configurations

ID: posture/detection-rules-certificate-template-with-multiple-insecure-configurations
Severity: High
Type: Detection
MITRE: T1649 (T1649) (T1649)
Tactics: TA0004 (TA0004) (TA0004), TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies AD CS certificate templates that have three or more insecure configurations out of the following four: manager approval disabled, no authorized signatures required, SAN enabled (enrollee supplies subject), and authentication EKU present. Templates with multiple insecure configurations are significantly more likely to be exploitable for certificate-based attacks such as ESC1, ESC2, and ESC3. This detection also reports which specific ESC attack vectors the template is vulnerable to.

## Response

Review and harden the certificate template configuration: Enable manager approval: In the certificate template properties, go to the 'Issuance Requirements' tab and check 'CA certificate manager approval'. Require authorized signatures: In the 'Issuance Requirements' tab, set 'This number of authorized signatures' to at least 1. Disable SAN in requests: In the 'Subject Name' tab, uncheck 'Supply in the request' and select 'Build from this Active Directory information' instead. Remove or restrict authentication EKUs: In the 'Extensions' tab, review the 'Application Policies' and remove unnecessary authentication EKUs (Client Authentication, Smart Card Logon, PKINIT, Any Purpose). Use the Certificate Templates MMC snap-in (certtmpl.msc) to modify template settings.
