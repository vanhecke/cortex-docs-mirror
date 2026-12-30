# Edit vulnerable Certificate Authority setting (ESC6)

ID: posture/finding-rules-edit-vulnerable-certificate-authority-setting-esc6
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Edit vulnerable Certificate Authority setting (ESC6) to address security weaknesses and prevent potential compromise of your certificate infrastructure. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To disable “user specifying SAN” setting, execute the following command and then restart the certsvc service: certutil -setreg policy EditFlags -EDITF_ATTRIBUTESUBJECTALTNAME2 net stop certsvc & net start certsvc
