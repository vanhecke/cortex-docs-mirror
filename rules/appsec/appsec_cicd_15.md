# Throttling is not enabled in SCM

ID: appsec/appsec_cicd_15
Severity: Low
Tags: cortex-cloud, appsec

Throttling is a technique used to limit the number of requests done by a user in a certain period. GitLab offers an inherent throttling mechanism in its self-managed instances to limit the number of requests sent to its API. However this setting is not applied on the instance. An attacker with access to GitLab can abuse its API to find sensitive files, to check the accessibility of administrative pages, or to overload the instance resources.

## Response

GitLab self-managed instances offer three options to limit requests: Unauthenticated requests Authenticated API requests Authenticated web requests There are two options for setting limits:
