# GCP Cloud Armor policy not configured with cve-canary rule misconfiguration detected in code
RuleID: APPSEC_GCP_73
Sev: MEDIUM
Cat: Public Exposure
Subcat: Ingress Controls
FW: Terraform, Terraform Plan
Prov: GCP
MappedRule: 67f7e9ec-ff60-4a77-98f0-a102a1352fda
Tags: cortex-cloud; appsec
src: iac-security/monitoring/appsec-gcp-73

## Impact

Using a vulnerable version of Apache Log4j library might enable attackers to exploit a Lookup mechanism that supports making requests using special syntax in a format string which can potentially lead to a risky code execution, data leakage and more. Set your Cloud Armor to prevent executing such mechanism using the rule definition below. Learn more around CVE-2021-44228

## How to Fix

Resource: google_compute_security_policy resource "google_compute_security_policy" "example" { name = "example" rule { action = "deny(403)" priority = 1 match { expr { expression = "evaluatePreconfiguredExpr('cve-canary')" } } } }
