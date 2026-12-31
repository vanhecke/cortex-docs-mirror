# Potential dependency confusion in an Azure repository due to package name or scope available in regi
RuleID: APPSEC_CICD_290
Sev: HIGH
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-290

## Impact

Attackers can discover internal package names by scanning public repositories and artifacts. Then they can upload malicious packages with names identical to an organization's internal package names and scopes, hoping that improper package fetching configuration will cause internal clients to fetch the malicious package rather than the legitimate internal package with the same name. This is known as a Dependency Confusion attack.
