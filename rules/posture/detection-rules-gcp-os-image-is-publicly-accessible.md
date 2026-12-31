# GCP OS Image is publicly accessible
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_IMAGE
Clouds: GCP
FID: 60001440
FType: GCP OS Image is publicly accessible
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-os-image-is-publicly-accessible

## Description

Publicly accessible GCP OS images pose a significant security risk. Unauthorized access to these images can lead to data breaches and system compromises. GCP OS images are customized operating system images. Publicly accessible images may expose sensitive data and configurations, potentially enabling attackers to gain unauthorized access to your infrastructure. This misconfiguration could result in data theft, malware deployment, or complete system takeover. Untrusted actors could exploit vulnerabilities in the image, leading to significant security incidents. The impact of this misconfiguration includes data loss, reputational damage, and financial penalties. Maintaining the privacy of OS images minimizes the attack surface, thus reducing the risk of unauthorized access and exploitation. Restricting access enhances overall security posture. To mitigate this risk, ensure all custom GCP OS images are set to private access. Regularly review image access settings to identify and remediate any publicly accessible images. Implement strong access controls and regularly update images to address known vulnerabilities.

## Remediation

Manual steps: Google Compute Image - Manual remediation steps: It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allAuthenticatedUsers', follow the below mentioned steps: Login to the GCP console Navigate to 'Compute Engine' and then 'Images' Select the reported image using the check box Click on the 'PERMISSIONS' tab in the right bar Filter for 'allAuthenticatedUsers' Click on the 'Remove principal' button (bin icon) Select 'Remove allAuthenticatedUsers from all roles on this resource. They may still have access via inherited roles.' Click 'Remove'
