# Service account with Kerberos pre-auth disabled

ID: posture/detection-rules-service-account-with-kerberos-pre-auth-disabled
Severity: Medium
Type: Detection
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Identifies service accounts with Kerberos pre-authentication disabled. This exposes the service account to offline password-cracking attacks (e.g. AS-REP roasting).

## Response

Enable Kerberos pre-authentication for this service account. In Active Directory Users and Computers, open the account properties, go to the Account tab, and uncheck 'Do not require Kerberos preauthentication'. After enabling pre-auth, rotate the account password as it may have already been compromised.
