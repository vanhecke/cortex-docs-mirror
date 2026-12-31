# GCP Cloud Function HTTP trigger is not secured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60000632
FType: GCP Cloud Function HTTP trigger is not secured
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-function-http-trigger-is-not-secured

## Description

Insecure GCP Cloud Functions with HTTP triggers expose applications to potential attacks. These functions, if not configured to require HTTPS, are vulnerable to man-in-the-middle attacks and eavesdropping, compromising sensitive data transmitted during execution. GCP Cloud Functions utilize HTTP triggers to initiate execution based on incoming HTTP requests. Without enforcing HTTPS, data transmitted to and from the function is sent in plain text, making it susceptible to interception. Attackers could exploit this misconfiguration to steal credentials, manipulate data, or inject malicious code. The impact of this misconfiguration includes data breaches, unauthorized access to sensitive information, and potential service disruptions. Requiring HTTPS ensures data confidentiality and integrity, protecting against various attack vectors. Implementing HTTPS is a crucial security best practice for any publicly accessible service. To mitigate this risk, ensure all GCP Cloud Functions with HTTP triggers are configured to require HTTPS. This involves explicitly setting the 'Require HTTPS' option during function deployment. Regularly review and audit function configurations to maintain this security posture.

## Remediation

Login to GCP console Navigate to 'Cloud Functions' service (Left Panel) Click on the alerting function Click on 'EDIT' Under section 'Trigger', click on 'EDIT' Select the checkbox against the field 'Require HTTPS' Click on 'SAVE' Click on 'NEXT' Click on 'DEPLOY'
