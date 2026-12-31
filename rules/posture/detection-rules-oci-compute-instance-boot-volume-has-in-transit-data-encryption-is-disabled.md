# OCI Compute Instance boot volume has in-transit data encryption is disabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPUTE_INSTANCE
Clouds: OCI
FID: 60000478
FType: OCI Compute Instance boot volume has in-transit data encryption is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-compute-instance-boot-volume-has-in-transit-data-encryption-is-disabled

## Description

Insecure communication channels for Oracle Cloud Infrastructure (OCI) Compute Instance boot volumes expose sensitive data to interception. Disabling in-transit encryption for boot volumes allows attackers to eavesdrop on network traffic, potentially capturing sensitive data transmitted to and from the instance. OCI Compute Instances utilize boot volumes to store operating system and application data. Disabling in-transit encryption for these volumes exposes this data during communication with the storage service. An attacker could exploit this misconfiguration by intercepting network traffic, leading to data breaches and potential unauthorized access. The impact of this misconfiguration is the exposure of sensitive data stored on the boot volume, resulting in potential data breaches, regulatory non-compliance, and reputational damage. Enabling in-transit encryption ensures data confidentiality, protecting sensitive information even if network traffic is intercepted. To mitigate this risk, ensure in-transit encryption is enabled for all OCI Compute Instance boot volumes. Regularly audit and monitor the encryption settings of your compute instances to promptly identify and remediate any misconfigurations. Implement strong access controls and network segmentation to further enhance security.

## Remediation

Log in to the OCI Console. In the top search bar, enter the name or OCID or the name of the Compute instance reported in the alert. From the search results, select the Compute instance. On the top right, under 'Actions' > 'More Actions' click on 'Edit'. Go to 'Advanced options' and toggle the 'Use in-transit encryption' button. Click Save Changes. Note: You may need to detach and re-attach the boot volume or restart the instance for encryption changes to take effect. Some encryption options may only be set at creation time; if the option is unavailable, consider creating a new boot volume with in-transit encryption enabled and migrating your data.
