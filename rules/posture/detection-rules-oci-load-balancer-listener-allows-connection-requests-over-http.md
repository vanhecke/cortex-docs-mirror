# OCI Load balancer listener allows connection requests over HTTP
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_LOAD_BALANCER
Clouds: OCI
FID: 60000940
FType: OCI Load balancer listener allows connection requests over HTTP
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-load-balancer-listener-allows-connection-requests-over-http

## Description

Unsecured HTTP access on OCI Load Balancers exposes sensitive data to interception and unauthorized access. Using HTTP instead of HTTPS leaves data transmitted in plaintext, vulnerable to eavesdropping and manipulation. OCI Load Balancers allow configuring listeners to accept connections via HTTP, HTTPS, HTTP/2, or TCP. However, relying solely on HTTP creates a significant security risk. Attackers can intercept unencrypted traffic, potentially stealing sensitive data or injecting malicious code. This misconfiguration allows for man-in-the-middle attacks and compromises data confidentiality and integrity. The impact of this misconfiguration is the exposure of sensitive data transmitted through the load balancer to attackers. Data breaches, unauthorized access, and reputational damage can result. Enforcing HTTPS or HTTP/2 ensures data is encrypted during transit, protecting it from interception and tampering. This enhances data security and compliance with industry best practices. To mitigate this, configure all OCI Load Balancer listeners to exclusively accept connections over HTTPS, HTTP/2, or TCP. This requires updating the listener's configuration within the OCI console to only allow encrypted communication protocols. Regularly review and audit load balancer configurations to ensure continued compliance and prevent future misconfigurations.

## Remediation

To remediate we have 2 options: Update existing Load balancer listener to redirect HTTP traffic to HTTPS by creating Rule set. Delete existing listener associated and Create new listener protocol other than HTTP. To redirect Load balancer HTTP traffic to HTTPS, follow: Log in to OCI console Open Networking -> Load Balancers Click on the reported load balancer and select 'Policies' tab Go to the 'Rule Sets' and then click on 'Create Rule Set' button Choose name for Rule set and select 'Specify URL Redirect Rules' In Redirect to section: Set 'Protocol' to HTTPS and 'Port' to 443; choose other parameters as per your requirement. Click on 'Submit' To create new listener with protocol other than HTTP, follow: Log in to OCI console Open Networking -> Load Balancers Click on the reported load balancer and select 'Listeners' tab Then click on 'Create listener' button In Create Listener dailog, Select other parameters and 'Protocol' other than HTTP as per your requirement. Click on 'Create listener' To delete existing listener, follow: https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managinglisteners_topic-Deleting_Listeners.htm
