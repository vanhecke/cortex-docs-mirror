# OCI IAM local (non-federated) user account does not have a valid and current email address

ID: posture/detection-rules-oci-iam-local-non-federated-user-account-does-not-have-a-valid-and-current-email-address
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Oracle Cloud Infrastructure (OCI) IAM local users lacking valid email addresses are difficult to manage, increase the chance of unauthorized access or account takeover. The OCI IAM service allows the creation of local users without mandatory email verification. Without a valid email address, password resets are impossible, leading to account lockouts and potential service disruptions. Attackers might exploit this weakness by attempting brute-force attacks without fear of account lockout. Successful compromise could grant access to sensitive resources. A compromised account without a recovery email address results in significant data loss or unauthorized modifications to cloud resources. Maintaining current email addresses enables account recovery and strengthens overall security posture. This best practice aligns with least privilege and facilitates rapid response to security incidents. To mitigate this risk, enforce a policy requiring all OCI IAM local users to have valid and current email addresses. Regular audits should verify email address validity and prompt updates as needed.

## Response

Manual steps: OCI IAM User - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Domains'. Select the appropriate Identity Domain where the policy needs to be updated (commonly the 'Default' domain). At the top of the page, select 'User management'. From the list of users, click the name of the local (non-federated) reported user. On the User Details page, click 'Edit User' at the top right of page. In the 'Email' field, enter a valid and current email address. Click 'Save changes'.
