# Third-Party Vendor with Config Access to Sensitive Data
Sev: Medium
Type: Detection
Cat: DATA
Module: DSPM
Assets: AWS_THIRD_PARTY_VENDOR_ACCOUNT; AZURE_THIRD_PARTY_VENDOR_ACCOUNT; GCP_THIRD_PARTY_VENDOR_ACCOUNT
Clouds: AWS; AZURE; GCP
GenFinding: no
Tactic: TA0002 (TA0002)
Tech: T1651 (T1651)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/third-party-vendor-with-config-access-to-sensitive-data

## Description

Identifies third-party vendor identities that have configuration permissions on assets containing sensitive data. Compromise of a third-party vendor identity could allow an attacker to alter security controls, access policies, encryption settings, or other configuration governing the sensitive destination. Config access should be limited to the minimum actions and resource scope required for the workload.

## Remediation

Manual steps: AWS Third Party Vendor Account - Review and restrict the third-party vendor's access permissions: Sign in to the AWS Management Console and open IAM. Locate the IAM roles or cross-account trusts in your account that grant access to the third-party vendor {entity}. Review every attached and inline policy that grants access to sensitive data assets. Confirm which access permissions and destination resources are required by the vendor integration. Remove unnecessary permissions and narrow each policy's resource scope to the minimum required resources. Save the policy changes, verify the vendor integration still functions, and confirm that the vendor retains only the required access to sensitive data assets. Azure Third Party Vendor Account - Review and restrict the third-party vendor's access permissions: Sign in to the Azure Portal and open Microsoft Entra ID. Locate the enterprise application or service principal associated with the third-party vendor {entity}. Open Access control (IAM) on the relevant sensitive data assets and review role assignments for the vendor's identity. Confirm which access permissions and resource scopes are required by the vendor integration. Remove unnecessary role assignments or replace broad roles with a least-privileged built-in or custom role. Save the changes, verify the vendor integration still functions, and confirm that the vendor retains only the required access to sensitive data assets. GCP Third Party Vendor Account - Review and restrict the third-party vendor's access permissions: Sign in to the Google Cloud Console and open IAM & Admin > IAM. Locate the service account or external identity associated with the third-party vendor {entity}. Review roles granted to that identity on sensitive data assets and their parent resources. Confirm which access permissions and resource scopes are required by the vendor integration. Remove unnecessary role bindings or replace broad roles with a least-privileged predefined or custom role. Save the changes, verify the vendor integration still functions, and confirm that the vendor retains only the required access to sensitive data assets.
