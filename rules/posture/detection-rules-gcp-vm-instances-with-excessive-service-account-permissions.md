# GCP VM instances with excessive service account permissions
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000126
FType: GCP VM instances with excessive service account permissions
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instances-with-excessive-service-account-permissions

## Description

GCP VM instances exhibiting service accounts with overly permissive roles pose a significant security risk. These excessive permissions could enable attackers to gain unauthorized access and control over the instances and associated resources. Granting excessive 'roles' beyond 'viewer' or 'reader' access to service accounts increases the potential attack surface. Compromise of a service account with excessive permissions could lead to data breaches, unauthorized resource modification, or complete system takeover. Such misconfigurations could result in data loss, service disruption, and significant financial penalties. Employing the principle of least privilege ensures that only the necessary permissions are granted, limiting the potential damage from a compromised account. This approach significantly reduces the risk and impact of any successful attack. To mitigate this, create appropriate custom service accounts for VM instances. Grant only the minimum required roles to the service accounts, following the principle of least privilege. Regularly review and audit service account permissions, removing unnecessary access as needed.

## Remediation

Note: To change an instance's service account and access scopes, the instance must be temporarily stopped. To stop your instance, read the documentation for Stopping an instance. After changing the service account or access scopes, remember to restart the instance. To change service account of the stopped instance: Login to GCP portal Go to Compute Engine Choose VM instances Click on the reported VM instance for which you want to change the service account If the instance is not stopped, click the Stop button. Wait for the instance to be stopped Next, click the Edit button Scroll down to the Service Account section, From the drop-down menu, select the desired service account Note: To fix this alert either you have to associate service account which has only viewer access or if VM has desired service account and access then dismiss the alert for particular VM instance. Click the Save button
