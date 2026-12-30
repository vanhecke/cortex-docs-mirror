# AWS Application Load Balancer (ALB) is not configured to drop HTTP headers

ID: posture/detection-rules-aws-application-load-balancer-alb-is-not-configured-to-drop-http-headers
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Application Load Balancers (ALBs) lacking HTTP header dropping misconfiguration exposes them to HTTP desync attacks. These attacks manipulate headers, causing inconsistencies between servers and potentially leading to unauthorized access. ALBs distribute traffic across targets. A misconfigured ALB forwards requests with invalid headers, bypassing security checks. Attackers could exploit this to inject malicious code or bypass authentication mechanisms, compromising application security and potentially leading to data breaches. The impact of this misconfiguration is unauthorized access and potential data breaches. Dropping invalid headers prevents attackers from exploiting inconsistencies in server responses. This strengthens the ALB's security posture and reduces the attack surface. Implement a configuration to drop invalid HTTP headers on all ALBs. Regularly review and update the ALB configuration to ensure it remains secure.

## Response

Manual steps: AWS Load Balancer - Manual remediation steps: To configure the application load balancer to drop invalid HTTP header fields, perform the following actions: Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/ In the navigation pane, choose 'Load balancers' Choose the reported Application Load Balancer From 'Actions', choose 'Edit load balancer attributes' Enable the 'Drop invalid header fields' option Click on 'Save changes'
