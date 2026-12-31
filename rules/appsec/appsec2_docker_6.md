# Dockerfile Node.js certificate validation is disabled with the NODE_TLS_REJECT_UNAUTHORIZED environm
RuleID: APPSEC2_DOCKER_6
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec2-docker-6

## Impact

Setting the NODE_TLS_REJECT_UNAUTHORIZED environment variable to 0 within Dockerfiles for Node.js applications is a security risk. This setting instructs Node.js to bypass SSL/TLS certificate verification for outgoing HTTPS requests. By disabling SSL/TLS certificate verification, Node.js applications are exposed to potential man-in-the-middle (MitM) attacks. Attackers can intercept, modify, or eavesdrop on the traffic between the Node.js application and an external server, potentially leading to data breaches or the injection of malicious code.

## How to Fix

- ENV NODE_TLS_REJECT_UNAUTHORIZED=0 RUN npm install somepackage
