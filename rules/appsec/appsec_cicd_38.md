# Jenkins credentials stored with global scope

ID: appsec/appsec_cicd_38
Severity: High
Tags: cortex-cloud, appsec

By default, Jenkins credentials are stored under the global scope. Global scope credentials are accessible by all Jenkins jobs, which increases the risk of credential theft by executing a malicious job in the instance.

## Response

Avoid setting credentials with global scope. Instead, limit the scope of credentials so that the credentials are only accessible on jobs where they are required.
