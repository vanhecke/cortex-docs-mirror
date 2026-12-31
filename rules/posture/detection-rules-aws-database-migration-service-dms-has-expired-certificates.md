# AWS Database Migration Service (DMS) has expired certificates
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_DMS_CERTIFICATE
Clouds: AWS
FID: 60000517
FType: AWS Database Migration Service (DMS) has expired certificates
GenFinding: yes
Tactic: TA0005 (TA0005)
Tech: T1553 (T1553)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-database-migration-service-dms-has-expired-certificates

## Description

AWS Database Migration Service (DMS) instances with expired certificates present a significant security risk. Expired certificates compromise the confidentiality and integrity of data transmitted during database migrations. AWS DMS relies on certificates for secure communication between the source and target databases. Using expired certificates allows attackers to intercept and manipulate data during migration, potentially leading to data breaches or unauthorized access. Failure to follow best practices exposes sensitive data and disrupts database operations. The impact of this misconfiguration includes data breaches, loss of data integrity, and service disruptions. Maintaining up-to-date certificates is crucial for ensuring secure and reliable database migrations. Regular certificate renewal prevents attackers from exploiting vulnerabilities and maintaining the confidentiality and integrity of data in transit. To mitigate this, regularly review and renew DMS certificates before their expiry date. Implement automated certificate renewal processes to prevent manual oversight. Consider using AWS Certificate Manager (ACM) for automated certificate management and renewal.

## Remediation

Manual steps: AWS DMS Certificate - Manual remediation steps: Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated Navigate to 'AWS DMS' service Click on 'Certificates', Choose the reported certificate Make sure the reported certificate is already out of date from the 'Valid to' field Click on 'Delete', to delete the expired certificate.
