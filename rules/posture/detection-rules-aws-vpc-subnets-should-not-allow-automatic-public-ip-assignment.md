# AWS VPC subnets should not allow automatic public IP assignment
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_SUBNET
Clouds: AWS
FID: 60000037
FType: AWS VPC subnets should not allow automatic public IP assignment
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-vpc-subnets-should-not-allow-automatic-public-ip-assignment

## Description

AWS VPC subnets with automatic public IP assignment pose a significant security risk, enabling unauthorized internet access to instances launched within them. The AWS VPC subnet setting "Assign a public IP address" controls whether instances launched in a subnet automatically receive a public IP address. Enabling this setting exposes instances to the internet without explicit configuration, increasing the attack surface and bypassing security controls like security groups. Attackers could exploit this misconfiguration to gain unauthorized access to sensitive data or resources. Such misconfiguration directly impacts the confidentiality, integrity, and availability of resources within the affected subnet. Disabling automatic public IP assignment ensures that only explicitly assigned public IPs are used, enabling better control over network access and reducing the risk of unintended exposure. This best practice aligns with the principle of least privilege. To mitigate this risk, ensure that the "Assign a public IP address" setting is disabled for all VPC subnets. Regularly review and audit subnet configurations to identify and remediate any instances where this setting is enabled. Utilize infrastructure-as-code (IaC) to enforce this setting during subnet creation. Employ network segmentation to further isolate resources.

## Remediation

Manual steps: EC2 Subnet - Manual remediation steps: Sign into the AWS console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to the 'VPC' service. In the navigation pane, click on 'Subnets'. Select the identified Subnet and choose the option 'Modify auto-assign IP settings' under the Subnet Actions. Disable the 'Auto-Assign IP' option and save it.
