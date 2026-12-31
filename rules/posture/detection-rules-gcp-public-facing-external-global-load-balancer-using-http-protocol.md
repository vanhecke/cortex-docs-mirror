# GCP public-facing (external) global load balancer using HTTP protocol
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_LOAD_BALANCER_GLOBAL_FORWARDING_RULE
Clouds: GCP
FID: 60001468
FType: GCP public-facing (external) global load balancer using HTTP protocol
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-public-facing-external-global-load-balancer-using-http-protocol

## Description

Publicly accessible GCP Global Load Balancers configured with the HTTP protocol present a significant security risk. Unencrypted communication exposes sensitive data transmitted between clients and the load balancer to eavesdropping and manipulation by attackers. GCP global load balancers route traffic to backend instances. Using HTTP instead of HTTPS for external load balancers omits encryption, increasing the risk of data breaches through man-in-the-middle attacks or other interception techniques. Attackers can easily intercept and modify data, potentially compromising user credentials, sensitive business information, or application data. The impact of this misconfiguration includes data breaches, loss of confidentiality and integrity, reputational damage, and potential legal ramifications. Employing HTTPS ensures data confidentiality and integrity, safeguarding against unauthorized access and manipulation. Enforcing HTTPS is crucial for maintaining data security and compliance with industry best practices. To mitigate this risk, all external-facing GCP global load balancers must use HTTPS. Configure the load balancer to redirect HTTP traffic to HTTPS, ensuring all communication is encrypted. Regularly review and update the load balancer configuration to maintain the HTTPS setting and ensure all certificates are valid and up-to-date.

## Remediation

Manual steps: Google Cloud Load Balancer Global Forwarding Rule - Manual remediation steps: Login to the GCP console Navigate to 'Network Service' and then 'Load Balancing' Click on the 'FRONTENDS' tab Identify the frontend that is using the reported forwarding rule. Click on the load balancer name associated with the frontend identified above Click 'Edit' Go to 'Frontend configuration' Delete the frontend rule that allows HTTP protocol. Add new frontend rule(s) as required. Make sure to use HTTPS protocol instead of HTTP for new rules. Click 'Update' Click 'UPDATE LOAD BALANCER' in the pop-up.
