# OCI Network Load Balancer not configured with backend set

ID: posture/detection-rules-oci-network-load-balancer-not-configured-with-backend-set
Severity: Informational
Type: Detection
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

OCI Network Load Balancers lacking a configured backend set are vulnerable to service disruptions. This misconfiguration prevents the load balancer from distributing incoming traffic and monitoring backend server health. Network Load Balancers rely on backend sets, which define load balancing and health check policies, and specify backend servers. Without a backend set, incoming traffic cannot be routed, rendering the load balancer ineffective. Attackers could exploit this by overwhelming a single, unmanaged backend server, causing a denial-of-service condition for the entire application. The impact of this misconfiguration is complete service unavailability. Properly configured backend sets are essential for high availability, ensuring traffic distribution and monitoring of backend servers, thereby maintaining service reliability and preventing single points of failure. To mitigate this, ensure each Network Load Balancer has at least one backend set configured. Define appropriate load balancing and health check policies within the backend set, and specify healthy backend servers. Regularly review and update backend sets to reflect changes in server infrastructure and application needs.

## Response

To configure the OCI Network Load Balancers with backend sets, refer to the following documentation: https://docs.oracle.com/en-us/iaas/Content/Balance/Tasks/managingbackendsets_topic-Creating_Backend_Sets.htm#top
