# Neo4j credentials detected in code
RuleID: APPSEC_SECRET_202
Sev: HIGH
Cat: Database Credentials
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-202

## Impact

Neo4j Credentials grant Critical Risk access to the graph database. Exposure enables attackers to read, modify, or delete sensitive data, including the graph structure which may reveal sensitive relationships.

## How to Fix

[shared B0249]
