# Vulnerable Compute Resource with Config Access to Sensitive Data
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: AZURE_VIRTUAL_MACHINE; EC2_INSTANCE; GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0002 (TA0002)
Tech: T1651 (T1651)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/vulnerable-compute-resource-with-config-access-to-sensitive-data

## Description

Identifies vulnerable compute resources that have configuration permissions on assets containing sensitive data. If an adversary exploits the compute resource, its standing permissions could be used to alter access policies, encryption settings, or other controls protecting sensitive data. Remediate the compute resource vulnerabilities and restrict configuration permissions to the minimum actions and destination scope required by the workload. The issue lists the top 10 high or critical vulnerabilities ranked by severity and CVSS score, plus the total count.

## Remediation

Manual steps: EC2 Instance - Review and restrict the EC2 instance's access permissions: Sign in to the AWS Management Console and open EC2. Select the instance {entity}, open the Security tab, and note its attached IAM role. Open the IAM role and review every attached and inline policy that grants access to sensitive destination assets. Confirm which access permissions and destination resources are required by the workload. Remove unnecessary permissions and narrow each policy's resource scope to the minimum required resources. Save the policy changes, test the workload, and verify that the instance retains only the required access to sensitive destination assets. Azure Virtual Machine - Review and restrict the Azure virtual machine's access permissions: Sign in to the Azure Portal and open Virtual machines. Select the virtual machine {entity}, then open Identity and note its system-assigned and user-assigned managed identities. Open Access control (IAM) on the sensitive destination assets and review role assignments for those identities. Confirm which access permissions and resource scopes are required by the workload. Remove unnecessary role assignments or replace broad roles with a least-privileged built-in or custom role. Save the changes, test the workload, and verify that the virtual machine retains only the required access to sensitive destination assets. Google Compute Engine VM Instance - Review and restrict the Compute Engine VM's access permissions: Sign in to the Google Cloud Console and open Compute Engine > VM instances. Select the VM instance {entity} and note the attached service account under API and identity management. Open IAM & Admin, then IAM and review roles granted to that service account on sensitive destination assets and their parent resources. Confirm which access permissions and resource scopes are required by the workload. Remove unnecessary role bindings or replace broad roles with a least-privileged predefined or custom role. Save the changes, test the workload, and verify that the VM retains only the required access to sensitive destination assets.
