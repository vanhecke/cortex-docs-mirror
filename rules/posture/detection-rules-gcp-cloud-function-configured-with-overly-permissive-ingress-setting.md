# GCP Cloud Function configured with overly permissive Ingress setting
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60000631
FType: GCP Cloud Function configured with overly permissive Ingress setting
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-function-configured-with-overly-permissive-ingress-setting

## Description

Overly permissive ingress settings on GCP Cloud Functions allow unauthorized access, exposing sensitive data and potentially leading to function compromise. GCP Cloud Functions' ingress settings control inbound traffic. An open ingress setting allows any IP address to invoke the function. This misconfiguration bypasses network security controls, enabling attackers to directly execute the function's code without authentication, potentially leading to data breaches, denial-of-service, or malicious code execution. The impact of this misconfiguration could be significant, ranging from unauthorized data access and modification to complete function hijacking. Restricting ingress to trusted sources, such as internal VPC networks or a Cloud Load Balancer, significantly improves security posture. This ensures only authorized requests can invoke the Cloud Function. To remediate this risk, configure Cloud Functions with restricted ingress settings. Allow traffic only from specific trusted IP addresses, VPC networks within the same project, or via a Cloud Load Balancer. Regularly review and update these settings to maintain optimal security.

## Remediation

Login to GCP console Navigate to 'Cloud Functions' service (Left Panel) Click on the alerting function Click on 'EDIT' Click on 'Runtime, build, connections and security settings' drop-down to get the detailed view Click on the 'CONNECTIONS' tab In 'Ingress settings', select either 'Allow internal traffic only' or 'Allow internal traffic and traffic from Cloud Load Balancing' Click on 'NEXT' Click on 'DEPLOY'
