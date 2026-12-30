# GCP Cloud DNS has DNSSEC disabled misconfiguration detected in code

ID: appsec/appsec_gcp_16
Severity: Medium
Tags: cortex-cloud, appsec

DNSSEC is a feature of the Domain Name System that authenticates responses to domain name lookups. DNSSEC prevents attackers from manipulating or poisoning the responses to DNS requests. We recommend you ensure DNSSEC is enabled in: any public DNS zone, the top level domain registry, and in the local DNS resolvers. If visibility is set to private, then DNSSEC cannot be set, and this rule will pass.

## Response

Resource: google_dns_managed_zone Arguments: dnssec_config (Optional) DNSSEC configuration Structure is documented below. resource "google_dns_managed_zone" "example" { description = "Company Domain name" dns_name = "example.com." + dnssec_config { # forces replacement + kind = "dns#managedZoneDnsSecConfig" # forces replacement + non_existence = "nsec3" # forces replacement + state = "on" # forces replacement", }
