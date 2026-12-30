# OCI Load Balancer not configured with inbound rules or listeners

ID: posture/detection-rules-oci-load-balancer-not-configured-with-inbound-rules-or-listeners
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Load Balancers lacking inbound rules or listeners are ineffective, preventing incoming traffic routing and rendering them useless. Oracle Cloud Infrastructure (OCI) Load Balancers require properly configured inbound rules and listeners to function correctly. Without these, the load balancer cannot accept incoming connections, creating a significant security risk. Attackers could exploit this misconfiguration to prevent legitimate access to services or to launch further attacks targeting other systems. The impact of this misconfiguration is the complete unavailability of the services behind the load balancer. This leads to service disruption and potential data loss. Establishing inbound rules and listeners ensures only authorized traffic reaches the protected services, thus enhancing overall security posture. To mitigate this, ensure each Load Balancer has at least one listener defined and associated inbound security rules within its subnet’s security list. These rules should explicitly permit only necessary traffic based on source IP address, port, and protocol. Regularly review and update these rules to reflect changing application needs and security requirements.

## Response

To configure the OCI Load Balancers with inbound rules and listeners, refer to the following documentation: https://docs.cloud.oracle.com/iaas/Content/Security/Reference/configuration_tasks.htm#lb-enable-traffic
