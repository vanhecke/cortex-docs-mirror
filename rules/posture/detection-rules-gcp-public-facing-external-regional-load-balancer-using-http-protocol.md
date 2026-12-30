# GCP public-facing (external) regional load balancer using HTTP protocol

ID: posture/detection-rules-gcp-public-facing-external-regional-load-balancer-using-http-protocol
Severity: High
Type: Detection
MITRE: T1530 (T1530) (T1530)
Tactics: TA0009 (TA0009) (TA0009)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Publicly accessible GCP Regional Load Balancers configured with the HTTP protocol present a significant security risk. Data transmitted via HTTP is unencrypted, leaving it vulnerable to interception and manipulation by attackers. GCP regional load balancers route inbound traffic to backend instances. Using HTTP for external-facing load balancers exposes all communication to eavesdropping and man-in-the-middle attacks. Sensitive data such as credentials becomes readily accessible to malicious actors, leading to data breaches and potential regulatory fines. The lack of encryption significantly weakens the confidentiality and integrity of the data. A misconfiguration of this nature results in compromised data confidentiality and integrity, potentially exposing sensitive information to unauthorized access. Implementing HTTPS ensures data encryption, protecting against eavesdropping and data tampering. This best practice is crucial for maintaining the security and privacy of applications and data. To mitigate this risk, configure all public-facing regional load balancers to use HTTPS. This requires obtaining and configuring an SSL/TLS certificate for the load balancer. Regularly review and update certificates to avoid expiration and maintain the security posture.

## Response

Manual steps: Google Cloud Load Balancer Regional Forwarding Rule - Manual remediation steps: Login to the GCP console Navigate to 'Network Service' and then 'Load Balancing' Click on the 'FRONTENDS' tab Identify the frontend that is using the reported forwarding rule. Click on the load balancer name associated with the frontend identified above Click 'Edit' Go to 'Frontend configuration' Delete the frontend rule that allows HTTP protocol. Add new frontend rule(s) as required. Make sure to use HTTPS protocol instead of HTTP for new rules. Click 'Update' Click 'UPDATE LOAD BALANCER' in the pop-up.
