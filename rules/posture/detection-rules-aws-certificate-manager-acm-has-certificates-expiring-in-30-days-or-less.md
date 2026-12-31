# AWS Certificate Manager (ACM) has certificates expiring in 30 days or less
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ACM_CERTIFICATE
Clouds: AWS
FID: 60000233
FType: AWS Certificate Manager (ACM) has certificates expiring in 30 days or less
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-certificate-manager-acm-has-certificates-expiring-in-30-days-or-less

## Description

AWS Certificate Manager (ACM) certificates expiring within 30 days pose a significant security risk, potentially disrupting service and exposing sensitive data. ACM certificates nearing expiration disrupt secure communication between clients and associated AWS resources. Failure to renew certificates renders them invalid, leading to connection failures and potential data breaches if used for applications handling sensitive data. Untrusted connections could be exploited by attackers. The impact of expired certificates includes service outages, data exposure, and reputational damage. Proactive renewal prevents these issues by ensuring continuous secure communication. Regular renewal is a crucial security best practice. Implement automated renewal for all ACM certificates wherever possible. For certificates that cannot be automatically renewed, establish a robust monitoring system with alerts triggering at least 30 days before expiration to allow ample time for manual renewal. Regularly review and update certificate inventory to identify and renew those nearing expiration.

## Remediation

Manual steps: ACM Certificate - Manual remediation steps: Log in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to the Certificate Manager(ACM) service Choose the reported certificate Verify that the 'Status' column shows 'Issued' for the reported certificate Under 'Actions' drop-down select 'Reimport certificate' option On the Import a certificate page, perform the following actions: 7a. In 'Certificate body*' box, paste the PEM-encoded certificate to import, purchased from your SSL certificate provider. 7b. In 'Certificate private key*' box, paste the PEM-encoded, unencrypted private key that matches the SSL/TLS certificate public key. 7c.(Optional) In 'Certificate chain' box, paste the PEM-encoded certificate chain delivered with the certificate body specified at step 7a. Click on 'Review and import' button On the Review and import page, review the imported certificate details then click on 'Import'
