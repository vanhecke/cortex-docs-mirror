# GCP VM instances have serial port access enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000143
FType: GCP VM instances have serial port access enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instances-have-serial-port-access-enabled

## Description

GCP Virtual Machine instances with serial port access enabled pose a significant security risk. Serial port access, also known as the serial console, lacks IP-based access controls, allowing connections from any IP address. The serial console provides direct command-line access to a Virtual Machine. Enabling it without proper restrictions exposes the instance to unauthorized access from untrusted IPs. Attackers could leverage this to gain control of the Virtual Machine, potentially leading to data breaches, lateral movement within the environment, or complete system compromise. A misconfiguration of this nature exposes the Virtual Machine to unauthorized access and potential compromise. Disabling the serial console ensures that only authorized personnel with physical access to the machine can connect. This mitigates the risk of unauthorized remote access and protects sensitive data. To remediate this misconfiguration, disable the serial port access on all GCP Virtual Machine instances. Regularly review and audit instance configurations to identify and address any accidental re-enablement of serial port access. Implement strong access controls for physical console access, where necessary.

## Remediation

Login to GCP Portal Go to Computer Engine (Left Panel) Go to VM instances From the list of VMs, choose the reported VM Click on Edit Under Remote access section, Uncheck 'Enable connecting to serial ports' Click on Save button
