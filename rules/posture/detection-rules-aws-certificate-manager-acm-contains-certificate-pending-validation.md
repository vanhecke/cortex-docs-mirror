# AWS Certificate Manager (ACM) contains certificate pending validation
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ACM_CERTIFICATE
Clouds: AWS
FID: 60000124
FType: AWS Certificate Manager (ACM) contains certificate pending validation
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-certificate-manager-acm-contains-certificate-pending-validation

## Description

Untrusted or invalid certificates in AWS Certificate Manager (ACM) pose a significant security risk, leading to application disruptions and potential breaches. ACM certificates not validated within 72 hours become invalid. This misconfiguration exposes applications relying on these certificates to man-in-the-middle attacks and data breaches due to the lack of secure communication channels. Failure to manually renew unused or disassociated certificates exacerbates this risk. The impact of invalid certificates includes service outages, compromised data confidentiality, and loss of user trust. Proactive certificate management is crucial for maintaining secure communication and application availability. Regularly reviewing and renewing certificates ensures consistent security posture. Implement a process to monitor ACM certificates nearing expiration. Regularly check for invalid certificates and immediately renew or replace those that have expired or are nearing expiration. Automate the renewal process where possible using tools and scripts that integrate with ACM. Establish clear roles and responsibilities for certificate management.

## Remediation

Manual steps: ACM Certificate - Manual remediation steps: To validate Certificates: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to Certificate Manager(ACM) service Choose the reported certificate Validate your certificate for your domain using either Email or DNS validation, depending upon your certificate validation method. OR If the certificate is not required you can delete that certificate. To delete invalid Certificates: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Go to Certificate Manager(ACM) service Choose the reported certificate Under 'Actions' drop-down click on 'Delete' Note: This alert will get auto-resolved, as the certificate becomes invalid in 72 hours. It is recommended to either delete or validate the certificate within the timeframe.
