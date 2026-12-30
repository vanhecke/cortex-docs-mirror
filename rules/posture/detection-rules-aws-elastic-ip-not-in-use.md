# AWS Elastic IP not in use

ID: posture/detection-rules-aws-elastic-ip-not-in-use
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unused Elastic IP (EIP) addresses in an AWS account incur unnecessary charges and represent a potential security risk. These IPs, while not actively associated with any resource, still consume billing resources. AWS Elastic IPs are designed for dynamic IP assignment to resources like EC2 instances. Leaving EIPs unassociated increases the attack surface by potentially exposing unused IPs to malicious actors. An attacker could attempt to scan or exploit these IPs, leading to unauthorized access or resource compromise. The impact of this misconfiguration is direct financial loss through unnecessary billing charges. Furthermore, the presence of unused EIPs expands the attack surface, increasing the likelihood of a successful security breach. Efficient resource management and cost optimization are paramount. To mitigate this, regularly review and disassociate unused EIPs. Implement automated processes to identify and disassociate EIPs not associated with running resources. Consider using tagging strategies to track EIP usage and simplify identification of unused addresses.

## Response

Manual steps: EC2 Elastic Address - Manual remediation steps: Log in to the AWS Console In the console, select the specific region from the region drop-down on the top right corner, for which the alert is generated. Navigate to the VPC dashboard Go to 'Elastic IPs', from the left panel Select the reported Elastic IP If Elastic IP is not required; release IP by selecting 'Release Elastic IP address' from the 'Actions' dropdown. If Elastic IP is required; associate IP by selecting 'Associate Elastic IP address' from the 'Actions' dropdown.
