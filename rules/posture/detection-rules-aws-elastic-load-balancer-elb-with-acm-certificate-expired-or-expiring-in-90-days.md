# AWS Elastic Load Balancer (ELB) with ACM certificate expired or expiring in 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000227
FType: AWS Elastic Load Balancer (ELB) with ACM certificate expired or expiring in 90 days
GenFinding: yes
Tactic: TA0005 (TA0005)
Tech: T1553 (T1553)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-elb-with-acm-certificate-expired-or-expiring-in-90-days

## Description

AWS Elastic Load Balancers (ELBs) using ACM certificates that are expired or nearing expiration within 90 days pose a significant security risk. These misconfigurations can lead to application downtime and potential data breaches. Elastic Load Balancers distribute incoming traffic across multiple instances. ACM certificates are crucial for secure HTTPS communication. Expired certificates disrupt this process, causing the ELB to become unavailable and preventing legitimate users from accessing the application. Untrusted IPs could exploit this interruption, potentially leading to unauthorized access and compromise. The impact of this misconfiguration includes application unavailability, leading to business disruption and revenue loss. Furthermore, the lack of secure HTTPS communication exposes the application to man-in-the-middle attacks and data breaches. Maintaining valid ACM certificates ensures continuous application availability and secure communication. To mitigate this risk, implement automated renewal processes for ACM certificates. Regularly review certificates nearing expiration and proactively renew or replace them before they expire. Configure monitoring alerts to notify security teams of impending certificate expirations. Regularly audit your ELB configurations to verify that all certificates are valid and appropriately configured.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to Certificate Manager(ACM) service Choose the reported certificate Under 'Actions' drop-down click on 'Reimport certificate' On the 'Import a certificate' page: 6a. For 'Certificate body*', paste the PEM-encoded certificate to import 6b. For 'Certificate private key*', paste the PEM-encoded, unencrypted private key that matches the SSL/TLS certificate public key 6c. (Optional) For 'Certificate chain', paste the PEM-encoded certificate chain delivered 6d. Click Review and import button to continue the process On the 'Review and import' page, review the imported certificate details then click on 'Import'
