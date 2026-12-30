# BitBucket repository webhook SSL verification is disabled

ID: appsec/appsec_cicd_37
Severity: Low
Tags: cortex-cloud, appsec

SSL Verification is disabled for a repository webhook, which instructs Bitbucket to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.
