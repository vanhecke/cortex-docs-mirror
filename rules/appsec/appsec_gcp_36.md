# GCP VM instances have IP Forwarding enabled misconfiguration detected in code
RuleID: APPSEC_GCP_36
Sev: LOW
Cat: Public Exposure
Subcat: VPC VCN VNet
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 87220e37-d092-4d21-81e6-1bc21a2ef5ec
Tags: cortex-cloud; appsec
src: iac-security/public-exposure/appsec-gcp-36

## Impact

The Compute Engine instance cannot forward a packet unless the source IP address of the packet matches the IP address of the instance. GCP will not deliver a packet with a destination IP address different to the IP address of the instance receiving the packet. Both capabilities are required when using instances to help route packets. To enable this source and destination IP check, disable the canIpForward field. The canIpForward field allows an instance to send and receive packets with non-matching destination or source IPs. We recommend the forwarding of data packets be disabled to prevent data loss and information disclosure.

## How to Fix

Resource: google_compute_instance Arguments: can_ip_forward By default set to false. resource "google_compute_instance" "default" { name = "test" machine_type = "n1-standard-1" zone = "us-central1-a" - can_ip_forward = true }
