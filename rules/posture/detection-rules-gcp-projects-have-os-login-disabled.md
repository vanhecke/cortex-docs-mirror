# GCP Projects have OS Login disabled

ID: posture/detection-rules-gcp-projects-have-os-login-disabled
Severity: Informational
Type: Detection
MITRE: T1685.002 (T1685.002) (T1685.002)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP projects with OS Login disabled pose a significant security risk, allowing unauthorized access to virtual machines. OS Login, a Google Cloud service, provides secure access to virtual machines using SSH keys tied to IAM users. Disabling it removes this crucial link between identity and access, hindering centralized key management and incident response. Attackers could exploit this by gaining access to an SSH key without triggering IAM-based alerts. The impact of this misconfiguration includes compromised virtual machines, data breaches, and lateral movement within the GCP environment. Maintaining OS Login ensures that SSH key access is centrally managed and revoking an IAM user's access immediately disables all associated SSH keys, mitigating risks from compromised credentials. To remediate this, enable OS Login on all GCP projects. Regularly review and update IAM permissions to ensure only authorized users have access to 'compute.instances.get' and 'compute.instances.ssh'. Implement strong password policies and multi-factor authentication for IAM users.

## Response

Manual steps: Google Cloud Project Info - Manual remediation steps: Login to GCP Portal Navigate to service 'Computer Engine' (Left Panel) For setting project-level OS login configuration, go to the 'Metadata' section under 'Settings'(from Left Panel) Click on the 'Edit' button If the metadata for 'enable-oslogin' is not set, click on '+Add item' and add metadata entry key as 'enable-oslogin' and the value as 'TRUE'/'true' Click on 'Save' to apply the changes You need to validate if any overriding instance-level metadata is set, Go to the tab 'VM instances', under section 'Virtual machines', For every instance, click on 'Edit' Under Custom metadata, remove any entry with key 'enable-oslogin' and the value 'FALSE'/'false' At the bottom of the 'VM instance details' page, click 'Save' to apply your changes to the instance.
