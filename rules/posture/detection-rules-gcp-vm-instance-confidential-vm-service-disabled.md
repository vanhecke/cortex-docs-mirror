# GCP VM instance Confidential VM service disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000885
FType: GCP VM instance Confidential VM service disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-confidential-vm-service-disabled

## Description

GCP VM instances that have Confidential VM service disabled offer enhanced security by encrypting in-memory data using hardware-based encryption, protecting against data breaches even if the virtual machine is compromised. Disabling this service leaves sensitive data vulnerable to unauthorized access. The Confidential VM service is a GCP feature enabling hardware-based encryption of virtual machine memory. Disabling this setting removes this crucial layer of protection. An attacker gaining access to a compromised virtual machine could directly access sensitive data in memory without this encryption. The impact of this misconfiguration is the exposure of sensitive data residing in the virtual machine's memory to unauthorized access. Enabling Confidential VM service provides an additional layer of security even if the VM is compromised, protecting sensitive data at rest and in transit and significantly reducing the risk of data breaches. To mitigate this risk, ensure that the Confidential VM service is enabled on all GCP Virtual Machines handling sensitive data. Regularly review and audit VM configurations to identify and remediate any instances where this service is inadvertently disabled. Implement monitoring to detect changes in this setting and alert on any unexpected modifications.

## Remediation

Confidential VM services cannot be enabled for existing VM instances. A new VM should be created to enable confidential VM services on the instance. To create a new VM instance with confidential VM services enabled, please refer to the steps below: Login to the GCP console Under 'Compute Engine', navigate to the 'VM instances' (Left Panel) Click on 'Create instance' Navigate to 'Security' section, Click Enable under 'Confidential VM service'. In the Enable Confidential Computing dialog, review the list of settings updated when you enable the service, and then click 'Enable'. Review other settings for the VM instance. Click 'Create'. Note: For the list of supported VM configurations for confidential VM services, please refer to the URL given below: https://cloud.google.com/confidential-computing/confidential-vm/docs/supported-configurations
