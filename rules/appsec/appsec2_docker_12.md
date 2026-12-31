# Dockerfile configuration disables strict SSL for NPM misconfiguration detected in code
RuleID: APPSEC2_DOCKER_12
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec2-docker-12

## Impact

Setting the npm_config_strict_ssl environment variable to false within Dockerfiles is insecure. By doing so, you are instructing NPM (Node Package Manager) to bypass SSL certificate verification when interacting with registries or other network-based operations. Disabling strict SSL for NPM can leave the container and its underlying applications susceptible to man-in-the-middle (MitM) attacks. In these attacks, malicious actors can intercept, modify, or eavesdrop on the traffic between the Node.js application and the NPM registry or other servers, leading to potential code injections or data leaks.

## How to Fix

- ENV npm_config_strict_ssl=false + ENV npm_config_strict_ssl=true
