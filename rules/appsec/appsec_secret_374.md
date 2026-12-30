# Clerk Secret Key detected in code

ID: appsec/appsec_secret_374
Severity: Critical
Tags: cortex-cloud, appsec

Clerk Secret Keys provide backend access to your Clerk authentication system. Exposed keys could allow attackers to bypass authentication, access user data, manipulate user sessions, or create unauthorized accounts. This represents a critical security breach. Rotate immediately and audit all authentication events.

## Response

Rotate the Clerk Secret Key immediately. Review authentication logs for suspicious activity. Implement IP whitelisting and use separate keys for different environments.
