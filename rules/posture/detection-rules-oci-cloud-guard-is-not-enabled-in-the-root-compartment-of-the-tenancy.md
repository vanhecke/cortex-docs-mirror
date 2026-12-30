# OCI Cloud Guard is not enabled in the root compartment of the tenancy

ID: posture/detection-rules-oci-cloud-guard-is-not-enabled-in-the-root-compartment-of-the-tenancy
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Cloud Guard's absence in the root tenancy compartment leaves the entire OCI environment vulnerable to undetected misconfigurations and malicious activities. OCI Cloud Guard provides crucial security monitoring and automated response capabilities across the tenancy. Disabling it prevents detection of misconfigurations such as publicly accessible storage or overly permissive security lists, leading to data breaches or unauthorized access. Attackers could exploit these undetected vulnerabilities to gain a foothold in the environment. The impact of this misconfiguration ranges from compromised data and systems to significant financial losses and reputational damage. Enabling Cloud Guard at the root compartment ensures comprehensive visibility and automated remediation of security issues across all resources within the tenancy, minimizing the attack surface. To mitigate this, immediately enable OCI Cloud Guard in the root compartment. Configure the default detectors and responders for comprehensive monitoring and automated responses to security threats. Regularly review and update Cloud Guard's settings to adapt to evolving security needs and threats.

## Response

Manual steps: OCI CloudGuard Configuration - Manual remediation steps: To enable the OCI Cloud Guard setting, refer to the following documentation: https://docs.oracle.com/en-us/iaas/cloud-guard/using/part-start.htm#cg-access-enable
