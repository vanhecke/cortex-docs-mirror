# Clerk Secret Key detected in code
RuleID: APPSEC_SECRET_374
Sev: CRITICAL
Cat: Secrets
FW: Git
Tags: cortex-cloud; appsec
src: secrets-security/appsec-secret-374

## Impact

Clerk Secret Keys provide backend access to your Clerk authentication system. Exposed keys could allow attackers to bypass authentication, access user data, manipulate user sessions, or create unauthorized accounts. This represents a critical security breach. Rotate immediately and audit all authentication events.

## How to Fix

Rotate the Clerk Secret Key immediately. Review authentication logs for suspicious activity. Implement IP whitelisting and use separate keys for different environments.
