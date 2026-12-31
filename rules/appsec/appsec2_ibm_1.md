# IBM Cloud Application Load Balancer for VPC has public access enabled in Terraform misconfiguration
RuleID: APPSEC2_IBM_1
Sev: MEDIUM
Cat: Public Exposure
Subcat: Load Balancing
FW: Terraform, Terraform Plan
Prov: IBM
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec2-ibm-1

## Impact

This rule detects whether a Virtual Private Cloud (VPC) load balancer has public access disabled, which helps mitigate the risk of unauthorized external access. Publicly accessible load balancers can potentially expose the VPC to external threats and malicious traffic. By ensuring the load balancer is private, access is restricted to internal network traffic, reducing the surface area for potential attacks and enhancing overall security within the VPC.

## How to Fix

Resource: ibm_is_lb Arguments: type Ensure all ibm_is_lb resources are configured with the type parameter set to private, preventing public access. In this example, the type attribute is set to private in the ibm_is_lb resource to make the load balancer accessible only within the VPC. This configuration ensures that the load balancer is private. resource "ibm_is_lb" "example" { ... + type = "private" }
