# Project service hook SSL verification is disabled

ID: appsec/appsec_cicd_182
Severity: Low
Tags: cortex-cloud, appsec

SSL Verification is disabled for a project service hook, which instructs Azure Repos to not verify the identity of the remote server. The lack of verification enables attackers to perform a Man In The Middle attack, and to expose the transmitted data.

## Response

To enable SSL Verification for a service hook: In Azure Repos, browse to Project Settings. Under Service hooks, select the relevant webhook. Uncheck the Accept untrusted SSL certificates setting.
