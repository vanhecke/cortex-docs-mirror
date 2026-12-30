# GCP VM instance configured with default service account

ID: posture/detection-rules-gcp-vm-instance-configured-with-default-service-account
Severity: Medium
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP VM instances using the default service account present a significant security risk. Using the default service account grants attackers broad project-level access if the VM is compromised. The default Compute Engine service account possesses the 'Editor' role, providing extensive privileges within the Google Cloud Project. Failing to use a custom service account with restricted permissions allows attackers to potentially escalate privileges, exfiltrate data, or deploy malicious software. This misconfiguration exposes the entire project to compromise. Exploiting this misconfiguration can lead to complete project takeover. Attackers could gain full control of all resources, leading to data breaches, service disruptions, and financial losses. Restricting service account permissions is crucial for mitigating lateral movement and limiting the blast radius of a potential compromise. To remediate this, create and use custom service accounts for each Virtual Machine instance. Grant only the necessary permissions to these accounts using the principle of least privilege. Regularly review and update these permissions to ensure they remain appropriate and minimize risk.

## Response

Log in to GCP Console Navigate to 'Compute Engine' and click on 'VM instances' Search for the alerted instance and click on the instance name To make a change first we have to stop the instance; click on 'STOP' from the top menu Click on 'EDIT' and Go to section 'Service account' From the dropdown select a non-default service account Click on 'Save' Click on 'START/RESUME' from the top menu
