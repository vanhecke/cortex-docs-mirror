# Dockerfile certificate validation is disabled with curl misconfiguration detected in code
RuleID: APPSEC2_DOCKER_2
Sev: HIGH
Cat: Public Exposure
Subcat: Encryption And Protocols
FW: DOCKER
Prov: OTHER
Tags: cortex-cloud; appsec
src: iac-security/compute/appsec2-docker-2

## Impact

This rule checks for the use of either the --insecure option or the -k shorthand with curl. Both these flags tell curl to skip verifying the server's certificate when making a request over HTTPS. Bypasses SSL Verification: By using either --insecure or -k, you're telling curl to not validate the SSL certificate of the server it's connecting to. This makes the request vulnerable to man-in-the-middle (MitM) attacks, where an attacker can intercept and possibly modify the traffic between curl and the server.

## How to Fix

Don't use the --insecure flag. - RUN curl --insecure https://example.com/somepackage.tar.gz | tar xz + RUN curl https://example.com/somepackage.tar.gz | tar xz
