# GCP VM instance OS login overrides Project metadata OS login configuration

ID: posture/detection-rules-gcp-vm-instance-os-login-overrides-project-metadata-os-login-configuration
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Compute Engine instances with OS Login disabled, despite project-level OS Login being enabled, represent a security misconfiguration. This bypasses centralized key management and increases the risk of unauthorized access. OS Login provides a centralized mechanism for managing SSH keys, linking them to IAM users. Disabling OS Login on individual instances, while project-level settings mandate it, allows bypassing this control. Attackers could exploit this to maintain persistent access even if their IAM user credentials are revoked, since instance-level SSH keys are unaffected. The impact of this misconfiguration is the loss of centralized control over access to GCP VMs. This could lead to unauthorized access, data breaches, and lateral movement within the GCP environment. Centralized key management via OS Login is crucial for incident response and reducing the blast radius of compromised credentials. To mitigate this, ensure OS Login is enabled on all GCP VMs. Regularly review instance configurations to identify and remediate any deviations from the project's OS Login settings.

## Response

Login to GCP Portal Go to Computer Engine (Left Panel) Go to the VM instances Select the alerted VM instance Click on the 'EDIT' button Go to 'Custom metadata' Remove the metadata entry where the key is 'enable-oslogin' and the value is 'FALSE' or 'false' or 0.(For more information on adding boolean values, refer: https://cloud.google.com/compute/docs/metadata/setting-custom-metadata#boolean) Click on 'Save' to apply the changes
