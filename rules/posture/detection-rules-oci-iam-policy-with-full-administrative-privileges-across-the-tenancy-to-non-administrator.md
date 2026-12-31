# OCI IAM policy with full administrative privileges across the tenancy to non Administrator
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_IAM_POLICY
Clouds: OCI
FID: 60000635
FType: OCI IAM policy with full administrative privileges across the tenancy to non Administrator
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-iam-policy-with-full-administrative-privileges-across-the-tenancy-to-non-administrator

## Description

Excessive administrative privileges granted to non-administrator users via OCI IAM policies pose a significant security risk. This misconfiguration allows unauthorized individuals to perform actions such as creating and deleting resources, altering configurations, and potentially compromising sensitive data. The OCI IAM service manages user access and permissions. Granting Admin privileges to non-administrators contradicts the principle of least privilege, significantly increasing the attack surface. An attacker gaining access to such an account could completely control the tenancy, leading to data breaches, service disruptions, and financial loss. The impact of this misconfiguration could be catastrophic, ranging from data exfiltration to complete tenancy compromise. Following the principle of least privilege ensures that only necessary permissions are granted, minimizing the impact of a compromised account. This best practice reduces the potential for damage from malicious actors or accidental misconfigurations. To mitigate this risk, implement least privilege access controls. Grant only the minimum necessary permissions to each user, group, or service. Regularly review and audit IAM policies to identify and remove unnecessary privileges. Employ robust monitoring and alerting to detect suspicious activity.

## Remediation

Manual steps: OCI IAM Policy - Manual remediation steps: Log in to the OCI Console. Open the navigation menu, go to 'Identity & Security'. Under the 'Identity' service, click on 'Policies'. In the compartment filter, select the root compartment (or the compartment where the policy resides). Locate and click the reported policy to view its statements. Edit the policy statements and remove any statements that grant manage all-resources or similar full administrative privileges to groups other than Administrators or to any service. Review the policy changes and click Save Changes.
