# GCP VM instance serial port output logging is enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000859
FType: GCP VM instance serial port output logging is enabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-serial-port-output-logging-is-enabled

## Description

Enabling serial port output logging on GCP VMs exposes sensitive data. This misconfiguration allows unauthorized access to console logs, potentially revealing credentials or other confidential information. The serial console, unlike other GCP services, lacks IP-based access controls. Enabling logging retains console output even after the instance is terminated, increasing the risk of data exposure. Attackers could exploit this to gain unauthorized access to sensitive data logged to the serial port. Compromised serial port logs could lead to account takeover, data breaches, and significant operational disruptions. Disabling this feature ensures that sensitive data from the console is not persistently stored and accessible to malicious actors. Proactive logging management and access control are crucial for minimizing the attack surface. To mitigate this risk, disable serial port output logging for GCP VM to avoid leakage of potentially sensitive data.

## Remediation

Manual steps: Google Compute Engine VM Instance - Manual remediation steps: To disable serial port output logging on existing GCP VM instance, follow the below URL: https://cloud.google.com/compute/docs/troubleshooting/viewing-serial-port-output#enable-stackdriver
