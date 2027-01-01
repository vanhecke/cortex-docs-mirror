# AMQP Password detected in code
RuleID: APPSEC_SECRET_165
Sev: MEDIUM
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-165

## Impact

The AMQP Password grants High Risk access to the message queuing system. Exposure enables unauthorized parties to read sensitive messages, insert malicious commands, or cause service disruption by deleting or purging queues.

## How to Fix

[shared B0249]
