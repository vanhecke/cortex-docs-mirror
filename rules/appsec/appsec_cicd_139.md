# Packages insecurely installed through “npm install” command in GitLab CI pipeline
RuleID: APPSEC_CICD_139
Sev: MEDIUM
Cat: Dependency Chains
Tags: cortex-cloud; appsec
src: ci-cd-security/dependency-chains/appsec-cicd-139

## Impact

In common package.json configurations, the "npm install" command updates and installs package versions. "npm install" doesn't check for package integrity, allowing attackers who have gained control of a dependency package to upload a malicious version, which is then downloaded and installed automatically when running "npm install".
