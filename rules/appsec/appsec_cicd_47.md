# LDAP is configured to use an unencrypted channel

ID: appsec/appsec_cicd_47
Severity: Medium
Tags: cortex-cloud, appsec

The LDAP protocol is used in the Jenkins instance for the authentication of users. This instance is communicating with the remote LDAP server over an unencrypted channel. This allows attackers to perform a Man In The Middle attack and intercept the LDAP traffic, which may lead to bypassing the authentication mechanism and gaining control over the Jenkins instance.

## Response

Encrypt all LDAP data in transit flowing to and from the Jenkins instance, by using the secure LDAPS protocol.
