# GCP VM instance using a default service account with Cloud Platform access scope
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000417
FType: GCP VM instance using a default service account with Cloud Platform access scope
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-using-a-default-service-account-with-cloud-platform-access-scope

## Description

GCP VM instances employing the default service account with 'cloud-platform' access scope present a significant security risk. These instances possess excessive privileges, increasing the potential for unauthorized access and data breaches. The default service account, 'Compute Engine default service account', coupled with the 'cloud-platform' scope, grants VMs extensive access to GCP resources. This broad access enables attackers who compromise a VM to potentially escalate privileges and access sensitive data or other resources. Failure to restrict access elevates the impact of a successful compromise. A misconfiguration allowing broad access significantly increases the blast radius of a successful attack. An attacker gaining control of a compromised VM with 'cloud-platform' scope could access and manipulate any GCP resource, leading to data exfiltration, service disruption, or complete account takeover. Restricting access aligns with the principle of least privilege, minimizing the potential damage from a security incident. Remediate this risk by assigning VMs custom service accounts with only the necessary permissions. Define a clear set of required permissions for each service account and regularly review and update these permissions. Use the IAM (Identity and Access Management) functionality to manage access carefully. Employ least privilege, only granting necessary roles to specific service accounts assigned to Virtual Machines.

## Remediation

Manual steps: Google Compute Engine VM Instance - Manual remediation steps: Log in to the GCP portal Go to Compute Engine Choose VM instances Click on the reported VM instance for which you want to change the service account If the instance is not stopped, click the 'Stop' button. Wait for the instance to be stopped Next, click the 'Edit' button Scroll down to the 'Service Account' section, From the drop-down menu, select the desired service account. Ensure 'Allow full access to all Cloud APIs' is not selected or 'Cloud Platform' under 'Set access for each API' is not enabled Click the 'Save' button and then click 'START' to start the VM instance.
