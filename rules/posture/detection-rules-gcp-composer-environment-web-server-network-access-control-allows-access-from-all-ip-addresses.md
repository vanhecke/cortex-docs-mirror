# GCP Composer environment web server network access control allows access from all IP addresses
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_COMPOSER_ENVIRONMENT
Clouds: GCP
FID: 60000856
FType: GCP Composer environment web server network access control allows access from all IP addresses
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-composer-environment-web-server-network-access-control-allows-access-from-all-ip-addresses

## Description

Unrestricted network access to Google Cloud Composer environment web servers poses a significant security risk. The web server's default configuration allows connections from all public IP addresses. GCP Composer environments utilize Airflow, a workflow orchestration platform, whose web server's network access control is misconfigured by default to permit access from any IP address. This open access exposes the environment to unauthorized access attempts, including brute-force attacks targeting administrator credentials. Successful compromise could lead to data breaches and further network exploitation. Such a misconfiguration could result in unauthorized access to sensitive data processed by Airflow workflows, potentially impacting business operations and compliance. Restricting access to only trusted IP addresses reduces the attack surface and mitigates the risk of unauthorized access. Implement network access controls to allow only trusted IP addresses to access the Composer environment's web server. Regularly review and update the allowed IP address list, removing any that are no longer needed.

## Remediation

Manual steps: Google Cloud Composer Environment - Manual remediation steps: To configure web server network access of an existing Cloud Composer 1 and Cloud Composer 2 environments, follow the steps given below: Login to the GCP console Navigate to the 'Composer' service (Left Panel) Click on the alerting composer environment Click on the 'ENVIRONMENT CONFIGURATION' tab Under 'Network configuration', click on the 'EDIT' button for the 'Web server access control' setting Select 'Allow access only from specific IP addresses' Add the desired IPs and IP ranges to be allowed. Click the 'Save' button. To configure web server network access of a new Cloud Composer 1 environment, please refer to the URLs given below: https://cloud.google.com/composer/docs/how-to/managing/creating#web-server-access To configure web server network access of a new Cloud Composer 2 environment, please refer to the URLs given below: https://cloud.google.com/composer/docs/composer-2/create-environments#web-server-access Note: Cloud Composer 1 is nearing the end of support. The creation of new Cloud Composer 1 environments might be restricted. Further, updates to the existing Cloud Composer 1 environment may be restricted. In such cases, it is recommended to migrate to Cloud Composer 2. To migrate to Cloud Composer 2, please refer to the URLs given below and configure web server network access to limit the access for the new environment: https://cloud.google.com/composer/docs/migrate-composer-2-snapshots-af-2
