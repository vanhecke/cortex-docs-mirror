# Enforce encryption for RPC certificate enrollment interface (ESC8)

ID: posture/finding-rules-enforce-encryption-for-rpc-certificate-enrollment-interface-esc8
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Enforce encryption for RPC certificate enrollment interface (ESC8) to protect sensitive information during certificate enrollment processes. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: To require packet encryption for RPC enrollment, execute the following command and then restart the certsvc service: certutil -setreg CA InterfaceFlags +IF_ENFORCEENCRYPTICERTREQUEST net stop certsvc & net start certsvc
