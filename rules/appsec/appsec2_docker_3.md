# Dockerfile certificate validation is disabled with wget misconfiguration detected in code
RuleID: APPSEC2_DOCKER_3
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec2-docker-3

## Impact

Using wget with the --no-check-certificate option tells wget to bypass SSL certificate verification when fetching content over HTTPS. When you use the --no-check-certificate option, you're telling wget to ignore validating the SSL certificate of the server it's connecting to. This makes the connection susceptible to man-in-the-middle (MitM) attacks. In a MitM attack, an attacker can intercept the traffic between wget and the server, possibly altering the content or redirecting to a malicious source.

## How to Fix

RUN wget --no-check-certificate https://example.com/somepackage.tar.gz -O /tmp/somepackage.tar.gz + RUN wget https://example.com/somepackage.tar.gz -O /tmp/somepackage.tar.gz
