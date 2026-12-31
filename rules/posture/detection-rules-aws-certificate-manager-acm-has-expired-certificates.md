# AWS Certificate Manager (ACM) has expired certificates
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ACM_CERTIFICATE
Clouds: AWS
FID: 60000122
FType: AWS Certificate Manager (ACM) has expired certificates
GenFinding: yes
Tactic: TA0005 (TA0005)
Tech: T1553 (T1553)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-certificate-manager-acm-has-expired-certificates

## Description

Expired AWS Certificate Manager (ACM) certificates pose a significant security risk. These certificates are crucial for securing communication channels, and their expiration can lead to service disruptions and potential data breaches. ACM certificates are used to secure various AWS services like Elastic Load Balancers and API Gateways. Failure to renew or properly manage certificates results in insecure connections, making applications vulnerable to man-in-the-middle attacks and data interception. Untrusted clients might be able to access sensitive information. The impact of expired ACM certificates includes service outages, loss of user trust, and potential regulatory non-compliance. Maintaining current certificates ensures secure communication, protecting data integrity and confidentiality. Proactive management prevents disruptions and maintains the security posture. To mitigate this risk, implement automated certificate renewal processes. Regularly review and update ACM certificates before their expiration date. For certificates no longer needed, promptly delete them.

## Remediation

Manual steps: ACM Certificate - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to Certificate Manager(ACM) service Choose the reported certificate Verify that the 'Status' column shows 'Expired' for the reported certificate Under 'Actions' drop-down click on 'Delete'
