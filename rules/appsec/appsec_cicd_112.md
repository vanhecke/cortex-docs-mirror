# CircleCI pipeline commands transmit data over an unencrypted channel
RuleID: APPSEC_CICD_112
Sev: MEDIUM
Cat: Data Protection
Tags: cortex-cloud; appsec
src: ci-cd-security/data-protection/appsec-cicd-112

## Impact

Pipeline commands transmitting data over an unencrypted layer such as HTTP allow attackers to perform a man-in-the-middle attack to intercept, tamper with and/or steal information, to possibly run code in the build system and to reach the production environment.
