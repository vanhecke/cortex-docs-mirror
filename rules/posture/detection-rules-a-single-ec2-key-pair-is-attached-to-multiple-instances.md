# A Single EC2 Key Pair is Attached to Multiple Instances

ID: posture/detection-rules-a-single-ec2-key-pair-is-attached-to-multiple-instances
Severity: Medium
Type: Detection
MITRE: T1021.004 (T1021.004) (T1021.004)
Tactics: TA0008 (TA0008) (TA0008)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies EC2 key pairs that are attached to multiple instances. Sharing a single key pair across multiple instances increases the blast radius in the event of a key compromise. If the private key is leaked or stolen, an adversary would gain SSH access to all instances using this key pair, enabling lateral movement across the environment. Best practice recommends using unique key pairs per instance to limit the impact of a credential compromise and improve auditability.

## Response

AWS: EC2 Key Pair - Replace the shared key pair with unique key pairs per instance
