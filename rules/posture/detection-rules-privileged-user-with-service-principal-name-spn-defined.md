# Privileged user with Service Principal Name (SPN) defined

ID: posture/detection-rules-privileged-user-with-service-principal-name-spn-defined
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies privileged accounts that have Service Principal Names (SPNs) defined. These accounts are targets for Kerberoasting attacks, allowing attackers to crack passwords offline.

## Response

Remove unnecessary SPNs from the privileged account. If the SPN is required, ensure the account uses a long, complex password (25+ characters) and enable AES encryption. Consider migrating the service to use a Group Managed Service Account (gMSA) instead.
