# AWS Transit Gateway auto accept vpc attachment is enabled

ID: posture/detection-rules-aws-transit-gateway-auto-accept-vpc-attachment-is-enabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Transit Gateways with auto-accept enabled for VPC attachments pose a significant security risk. This misconfiguration allows unauthorized VPCs to connect to the Transit Gateway without explicit approval. The Transit Gateway service's 'AutoAcceptSharedAttachments' setting controls automatic acceptance of VPC attachment requests. Disabling this setting ensures that all VPC attachment requests are reviewed and approved manually, preventing unauthorized access to the Transit Gateway and the resources it connects. Failure to disable this setting allows malicious actors to attach compromised VPCs, potentially leading to data breaches or lateral movement within the AWS environment. The impact of this misconfiguration is the potential for unauthorized access to resources connected to the Transit Gateway, leading to data exfiltration, service disruption, or complete account compromise. Explicitly authorizing VPC attachments provides granular control and ensures only trusted VPCs can connect, enhancing security posture. To mitigate this risk, disable the 'AutoAcceptSharedAttachments' setting on all Transit Gateways. Implement a process for reviewing and approving VPC attachment requests, ensuring only authorized accounts can connect. Regularly audit Transit Gateway configurations to detect and remediate any unintended auto-accept settings.

## Response

Manual steps: EC2 Transit Gateway - Manual remediation steps: To modify a transit gateway Auto accept shared attachments: Open the Amazon VPC console at https://console.aws.amazon.com/vpc/. On the navigation pane, choose Transit Gateways. Choose the transit gateway to modify. Under the 'Actions' dropdown, choose the 'Modify transit gateway' option. On the 'Modify transit gateway' page, uncheck the 'Auto accept shared attachments' checkbox under the 'Configure cross-account sharing options' section. Click 'Modify transit gateway' to update the changes.
