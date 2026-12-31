# Certificate template allows requestors to specify a subjectAltName
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_CERTIFICATE_TEMPLATE
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004); TA0006 (TA0006)
Tech: T1649 (T1649)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/certificate-template-allows-requestors-to-specify-a-subjectaltname

## Description

Identifies AD CS certificate templates that have the CT_FLAG_ENROLLEE_SUPPLIES_SUBJECT flag set, allowing requestors to specify a Subject Alternative Name (SAN) in the certificate signing request. When combined with an authentication EKU, this enables attackers to request certificates as any identity (e.g., a domain admin), creating an ESC1 attack vector for privilege escalation.

## Remediation

On the certificate template properties, uncheck the 'Supply in the request' option in the 'Subject Name' property sheet. Alternatively, restrict enrollment on this template to a specific, trusted group. Use the Certificate Templates MMC snap-in (certtmpl.msc) to modify the template settings. If the template must allow user-supplied subject names, ensure it does not also have an authentication EKU (such as Client Authentication or Smart Card Logon) and restrict enrollment permissions to trusted administrators only.
