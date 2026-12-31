# AMQP User Name detected in code
RuleID: APPSEC_SECRET_164
Sev: LOW
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-164

## Impact

The AMQP User Name is a required component for message queue authentication. If the corresponding password is also exposed, an attacker can gain access to message queues and read sensitive messages or configure exchanges/queues.

## How to Fix

[shared B0253]
