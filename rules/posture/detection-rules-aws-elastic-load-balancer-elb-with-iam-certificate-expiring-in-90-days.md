# AWS Elastic Load Balancer (ELB) with IAM certificate expiring in 90 days
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000225
FType: AWS Elastic Load Balancer (ELB) with IAM certificate expiring in 90 days
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-elb-with-iam-certificate-expiring-in-90-days

## Description

AWS Elastic Load Balancers (ELBs) using IAM certificates nearing expiration within 90 days pose a significant security risk. Improper certificate management can lead to service disruptions and potential security breaches. Elastic Load Balancers rely on IAM certificates for secure communication. Certificates nearing expiration create a window of vulnerability where attackers could exploit the lack of valid certificates to intercept traffic or launch man-in-the-middle attacks. This could result in data breaches, application downtime, and reputational damage. The impact of this misconfiguration is service interruption and potential data compromise. Maintaining up-to-date certificates ensures uninterrupted service and protects sensitive data transmitted through the ELB. Regular certificate renewal is a critical security best practice. To mitigate this risk, implement automated certificate renewal processes. Monitor certificate expiration dates proactively and replace certificates well before their expiry date. Regularly review and update your ELB configurations to ensure all certificates are valid and appropriately managed.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Removing invalid certificates via AWS Management Console is not currently supported. To delete/upload SSL/TLS certificates stored in IAM via the AWS API use the Command Line Interface (CLI). Remediation CLI: Run describe-load-balancers command to make sure that the expiring server certificate is not currently used by any active load balancer. aws elb describe-load-balancers --region <COMPUTE_REGION> --load-balancer-names <ELB_NAME> --query 'LoadBalancerDescriptions[*].ListenerDescriptions[*].Listener.SSLCertificateId' This command output will return the Amazon Resource Name (ARN) for the SSL certificate currently used by the selected ELB: [ [ "arn:aws:iam::1234567890:server-certificate/MyCertificate" ] ] Create new AWS IAM certificate with your desired parameters value To upload new IAM Certificate: aws iam upload-server-certificate --server-certificate-name <NEW_CERTIFICATE_NAME> --certificate-body file://Certificate.pem --certificate-chain file://CertificateChain.pem --private-key file://PrivateKey.pem To replaces the existing SSL certificate for the specified HTTPS load balancer: aws elb set-load-balancer-listener-ssl-certificate --load-balancer-name <ELB_NAME> --load-balancer-port 443 --ssl-certificate-id arn:aws:iam::1234567890:server-certificate/<NEW_CERTIFICATE_NAME> Now that is safe to remove the expiring SSL/TLS certificate from AWS IAM, To delete it run: aws iam delete-server-certificate --server-certificate-name <CERTIFICATE_NAME>
