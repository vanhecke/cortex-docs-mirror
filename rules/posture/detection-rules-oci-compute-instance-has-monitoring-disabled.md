# OCI Compute Instance has monitoring disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPUTE_INSTANCE
Clouds: OCI
FID: 60000486
FType: OCI Compute Instance has monitoring disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-compute-instance-has-monitoring-disabled

## Description

Unmonitored OCI Compute Instances pose a significant security risk, as their activity cannot be tracked, leading to undetected breaches or misconfigurations. These instances lack crucial visibility into their operational status, resource utilization, and potential security compromises. The OCI Compute Instance service allows users to enable or disable monitoring for their instances. Disabling monitoring prevents the collection of performance metrics and security-related logs, hindering the detection of malicious activities. Attackers could exploit this lack of visibility to perform unauthorized actions, including data exfiltration or installing malware, without triggering alerts. The impact of this misconfiguration is substantial, resulting in delayed incident response and increased exposure to threats. Without monitoring, identifying and remediating security incidents or performance issues becomes significantly more difficult and time-consuming, potentially leading to data loss, financial losses, and reputational damage. Enabling monitoring is crucial for maintaining a robust security posture and ensuring operational resilience. To mitigate this risk, ensure that monitoring is enabled for all OCI Compute Instances. Regularly review the monitoring configuration of all instances and promptly remediate any instances found with monitoring disabled.

## Remediation

Manual steps: OCI Compute Instance - Manual remediation steps: Log in to the OCI Console. In the navigation menu, go to Compute, then click Instances. Select the compute instance reported in the alert. In the Monitoring page, go to Metrics section. Click Enable monitoring. (If monitoring is not enabled (and the instance uses a supported image), then a button is available to enable monitoring.). Follow the prompts to enable monitoring for the instance. Reference: https://docs.cloud.oracle.com/en-us/iaas/Content/Compute/Tasks/enablingmonitoring.htm
