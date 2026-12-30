# AWS Elastic Load Balancer (ELB) has security group with no outbound rules

ID: posture/detection-rules-aws-elastic-load-balancer-elb-has-security-group-with-no-outbound-rules
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

An AWS Elastic Load Balancer (ELB) configured with a security group lacking outbound rules presents a significant security risk. This misconfiguration renders the ELB ineffective, preventing it from communicating with backend EC2 instances or other resources. The ELB's security group controls network traffic. Without outbound rules, the ELB cannot forward requests to the instances it's supposed to manage. This prevents any application hosted behind the ELB from functioning correctly. Attackers could exploit this to disrupt services or potentially gain unauthorized access if the ELB is part of a larger attack surface. This misconfiguration results in complete service disruption and application unavailability. The lack of outbound connectivity isolates the backend instances from the internet, causing a denial of service condition. Establishing at least one outbound rule is crucial for ELB functionality and preventing potential service outages. To mitigate this, ensure each ELB's security group includes at least one outbound rule. For example, allow outbound traffic on port 443 to the internet for HTTPS communication. Carefully evaluate necessary outbound rules based on the application's requirements and adhere to the principle of least privilege. Regularly review and update security group rules to prevent future misconfigurations.

## Response

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Log in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 Dashboard Click on 'Load Balancers', choose the reported load balancer Click on the 'Description' tab, click on the security group, it will open Security Group properties in a new tab in your browser Click on the 'Outbound Rules' If there are no rules, click on 'Edit rules', add an outbound rule according to your ELB functional requirement Click on 'Save'
