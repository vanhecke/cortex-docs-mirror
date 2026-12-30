# AWS Config must record all possible resources

ID: posture/detection-rules-aws-config-must-record-all-possible-resources
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Config's failure to record all possible resources allows attackers to evade detection of malicious activity or misconfigurations. This misconfiguration leaves a gap in the audit trail, hindering incident response and compliance efforts. The AWS Config service maintains an inventory and history of resource configurations. Disabling recording for certain resources prevents complete visibility into changes made to your environment. Attackers could exploit this lack of visibility to deploy malware, modify sensitive data, or gain unauthorized access without triggering alerts. An incomplete audit trail due to this misconfiguration limits the ability to detect and respond to security incidents effectively. Comprehensive resource recording is crucial for compliance auditing, ensuring a complete and accurate record of all configuration changes. This minimizes risk by providing a full picture of the environment's state. To mitigate this, ensure 'aws:resourceTypes' in AWS Config is set to include all desired resource types. Regularly review and update this setting to accommodate changes in your infrastructure. Implement robust monitoring and alerting to detect any unexpected changes to the recorded resources.

## Response

Manual steps: AWS Config Service Configuration Recorder - Manual remediation steps: Login to the AWS and navigate to the 'Config' service Change to the respective region and in the navigation pane, click on 'Settings' Review the 'All resources' and Check the 2 options (3.a and 3.b) a Record all resources supported in this region b Include global resources (e.g., AWS IAM resources)
