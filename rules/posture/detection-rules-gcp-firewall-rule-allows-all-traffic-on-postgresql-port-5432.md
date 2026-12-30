# GCP Firewall rule allows all traffic on PostgreSQL port (5432)

ID: posture/detection-rules-gcp-firewall-rule-allows-all-traffic-on-postgresql-port-5432
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unrestricted inbound traffic on PostgreSQL port 5432 within GCP firewall rules exposes databases to unauthorized access. This misconfiguration significantly increases the risk of data breaches and compromises. The GCP firewall service manages network traffic flow into and out of VM. A firewall rule permitting all inbound traffic on port 5432 bypasses crucial access controls. Attackers can exploit this to connect to PostgreSQL databases, potentially exfiltrating sensitive data or disrupting operations. Lack of granular control invites brute-force attacks and unauthorized database access. Such misconfiguration exposes sensitive data stored in PostgreSQL databases to malicious actors. Data breaches can lead to significant financial losses, reputational damage, and regulatory penalties. Restricting access to only trusted IP addresses minimizes the attack surface and protects data integrity. Implement least privilege access control by configuring firewall rules to allow inbound traffic on port 5432 only from explicitly trusted IP addresses. Regularly review and update these rules as needed. Consider using more secure protocols like TLS/SSL to encrypt database traffic.

## Response

If the Firewall rule reported indeed needs to restrict all traffic, follow the instructions below: Login to GCP Console Go to 'VPC Network' Go to the 'Firewall' Click on the reported Firewall rule Click on 'EDIT' Modify Source IP ranges to specific IP Click on 'SAVE'.
