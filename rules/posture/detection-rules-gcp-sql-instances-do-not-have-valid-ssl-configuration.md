# GCP SQL Instances do not have valid SSL configuration
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000074
FType: GCP SQL Instances do not have valid SSL configuration
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-instances-do-not-have-valid-ssl-configuration

## Description

Cloud SQL instances lacking valid SSL configurations are vulnerable to data breaches. Unencrypted connections allow attackers to intercept sensitive data transmitted to and from the database. The Cloud SQL service offers SSL/TLS encryption for secure communication. Disabling or misconfiguring SSL exposes the database to man-in-the-middle attacks, data breaches, and unauthorized access. Attackers can eavesdrop on network traffic, potentially stealing credentials or sensitive data. Compromised data can lead to significant financial losses, regulatory fines, and reputational damage. Enforcing SSL encryption ensures data confidentiality and integrity, protecting against various threats. This best practice safeguards sensitive data in transit. Implement and enforce a policy requiring all Cloud SQL instances to use valid SSL certificates. Regularly renew certificates before expiration. Monitor for instances without SSL enabled and remediate immediately.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: To configure SQL instance with SSL configuration,follow the steps mentioned below: Log in to google cloud console Navigate to 'Cloud SQL Instances' Click on the alerted instance and navigate to 'Security' under 'Connections' tab Select one of the following under 'Manage SSL mode': Allow only SSL connections Require trusted client certificates To verify the validity of the current certificate, follow the steps mentioned below: Log in to google cloud console Navigate to 'Cloud SQL Instances' Click on the alerted instance and navigate to 'Security' under 'Connections' tab Verify the expiration date of your server certificate under 'Manage server CA certificates' table To create a new client certificate, follow the URL mentioned: https://cloud.google.com/sql/docs/mysql/configure-ssl-instance#client-certs
