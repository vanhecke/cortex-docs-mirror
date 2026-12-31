# AWS IAM has expired SSL/TLS certificates
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_IAM_SERVER_CERTIFICATE
Clouds: AWS
FID: 60000123
FType: AWS IAM has expired SSL/TLS certificates
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-iam-has-expired-ssl-tls-certificates

## Description

AWS IAM has expired SSL/TLS certificates stored in AWS IAM pose a significant security risk, potentially leading to application outages and compromised communication security. AWS IAM manages server certificates used for HTTPS connections to applications and websites. Improper certificate management, specifically the failure to remove expired certificates, allows attackers to potentially intercept sensitive data during communication or exploit vulnerabilities related to outdated cryptographic algorithms. This could lead to data breaches, service disruptions, and reputational damage. The impact of this misconfiguration is the compromise of application security and potential unauthorized access. Maintaining up-to-date certificates is crucial for ensuring secure communication channels and preventing man-in-the-middle attacks. Expired certificates cause application unavailability and undermine user trust. To mitigate this risk, regularly review and revoke expired SSL/TLS certificates stored in AWS IAM. Implement automated certificate renewal processes to prevent expiration. Configure monitoring and alerting to promptly identify and address certificate expiration issues before they impact application availability or security.

## Remediation

Manual steps: AWS IAM Server Certificate - Manual remediation steps: Removing invalid certificates via AWS Management Console is not currently supported. To delete SSL/TLS certificates stored in IAM via the AWS API use the Command Line Interface (CLI). Remediation CLI: Run describe-load-balancers command to make sure that the expired server certificate is not currently used by any active load balancer. aws elb describe-load-balancers --region <COMPUTE_REGION> --load-balancer-names <ELB_NAME> --query 'LoadBalancerDescriptions[*].ListenerDescriptions[*].Listener.SSLCertificateId' This command output will return the Amazon Resource Name (ARN) for the SSL certificate currently used by the selected ELB: [ [ "arn:aws:iam::1234567890:server-certificate/MyCertificate" ] ] If the load balancer listener using the reported expired certificate is not removed before the certificate, the ELB may continue to use the same certificate and work improperly. To delete the ELB listener that is using the expired SSL certificate, run following command: aws elb delete-load-balancer-listeners --region <COMPUTE_REGION> --load-balancer-name <ELB_NAME> --load-balancer-ports 443 Now that is safe to remove the expired SSL/TLS certificate from AWS IAM, To delete it run: aws iam delete-server-certificate --server-certificate-name <CERTIFICATE_NAME>
