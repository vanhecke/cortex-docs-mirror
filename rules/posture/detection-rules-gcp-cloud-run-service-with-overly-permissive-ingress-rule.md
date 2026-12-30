# GCP Cloud Run service with overly permissive ingress rule

ID: posture/detection-rules-gcp-cloud-run-service-with-overly-permissive-ingress-rule
Severity: Medium
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Unrestricted ingress settings on GCP Cloud Run services expose applications to unauthorized access. This misconfiguration allows any IP address to access the service, bypassing intended security controls. Cloud Run's ingress settings determine which traffic can access a service. An overly permissive rule, such as allowing all internet traffic ('allTraffic'), exposes the application to attacks like unauthorized data access, denial-of-service, and code injection. Untrusted IP addresses can easily connect, potentially compromising sensitive data or disrupting service availability. The impact of this misconfiguration includes data breaches, service disruptions, and reputational damage. Restricting ingress to trusted sources like load balancers or internal networks significantly improves security posture by enforcing a controlled access layer and reducing the attack surface. This best practice prevents unauthorized access and protects sensitive information. Mitigation involves configuring Cloud Run services with restricted ingress rules. Specify allowed IP ranges or utilize Cloud Load Balancing for controlled external access. For internal-only access, restrict ingress to internal networks. Regularly review and update ingress rules to reflect evolving security needs and minimize risk.

## Response

Manual steps: Google Cloud Run Service - Manual remediation steps: Login to GCP console Navigate to service 'Cloud Run' Click on the alerted service, go to tab 'Networking' Under section 'Ingress', select a ingress type other than 'All' Click on 'SAVE'
