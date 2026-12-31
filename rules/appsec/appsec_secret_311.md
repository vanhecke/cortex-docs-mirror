# Amqp Assignment detected in code
RuleID: APPSEC_SECRET_311
Sev: MEDIUM
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-311

## Impact

The AMQP Credentials Assignment exposes cleartext credentials for the message queuing system. Exposure grants access to the queue, enabling unauthorized parties to read sensitive messages, insert malicious commands, or cause service disruption by deleting or purging queues.

## How to Fix

[shared B0255]
