# GCP Cloud Run function is using default service account with editor role
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001492
FType: GCP Cloud Run function is using default service account with editor role
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-run-function-is-using-default-service-account-with-editor-role

## Description

Cloud Run functions using the default service account with the 'roles/editor' role represent a significant security misconfiguration. This allows the function excessive permissions, increasing the risk of unauthorized access and data breaches. Cloud Run functions leverage service accounts for authentication. The default service account, automatically created, inherits the 'roles/editor' role by default unless explicitly modified. This broad access enables the function to perform virtually any action within the project, including modifying or deleting resources. An attacker compromising this function gains extensive control. Exploiting this misconfiguration could lead to complete project compromise, data exfiltration, or malicious code execution. Restricting permissions to only what's absolutely necessary minimizes the blast radius of a potential compromise, significantly enhancing the overall security posture. To mitigate this risk, explicitly grant only the necessary permissions to the Cloud Run service account. Create a custom service account with a restrictive role, granting only the permissions required for the function's specific task. Regularly review and audit service account permissions to ensure they remain appropriately configured and aligned with least privilege principles.

## Remediation

Login to the GCP console Navigate to the 'Cloud Run functions' service Click on the name of the cloud run function on which alert is generated Click 'Edit & deploy new revision' at top Navigate to 'Security' tab Under 'Service account' dropdown, select an appropriate service account. Select the 'Serve this revision immediately' checkbox below Click 'Deploy' at bottom
