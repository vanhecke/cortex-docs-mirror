# AWS Elastic Load Balancer (ELB) not in use

ID: posture/detection-rules-aws-elastic-load-balancer-elb-not-in-use
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unused AWS Elastic Load Balancers (ELBs) incur unnecessary costs and present a potential security risk. An ELB that is not actively serving traffic represents a misconfiguration, potentially exposing unused resources to attackers. AWS Elastic Load Balancers distribute incoming traffic across multiple instances. A misconfigured or unused ELB remains a potential attack vector, even if not actively routing traffic. Attackers could potentially exploit any misconfigurations within the ELB's settings, leading to a compromise of associated resources or data breaches. Leaving unused ELBs running increases your attack surface and operational costs. The impact of this misconfiguration includes unnecessary financial expenses and increased security risk. Removing unused ELBs reduces your attack surface, improves security posture, and optimizes cloud spending. Best practices dictate removing unused resources to maintain a secure and cost-effective cloud environment. To mitigate this, regularly review your ELB usage. Identify and terminate any ELBs not associated with active instances. Implement automated processes to detect and remove unused ELBs. Consider using cost optimization tools to identify such unused resources.

## Response

Manual steps: AWS Classic Load Balancer - Manual remediation steps: To check and remove ELB that has no registered instances, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 dashboard In the navigation pane, under 'LOAD BALANCING', click on 'Load Balancers' Select reported Elastic Load Balancer In 'Details' section, check If the selected load balancer 'Status' is '0 of 0 instances in service'. It means that there are no registered instances and the ELB can be safely removed. Click the 'Actions' dropdown from the ELB dashboard top menu, Select 'Delete loadbalacer' In the 'Delete Load Balancer' pop-up dialog, type confirm in the 'Type confirm to agree' and click 'Delete'
