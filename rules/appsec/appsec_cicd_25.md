# Access to resources on the GitLab server from GitLab services is not restricted

ID: appsec/appsec_cicd_25
Severity: Low
Tags: cortex-cloud, appsec

The self-managed system is vulnerable to exploitation through its webhook functionality. User accounts can create webhooks that are executed from the system's own server. Malicious users may abuse this mechanism to send requests to services hosted on the local server or to internal network addresses accessible from it. Such activity could lead to unauthorized data exposure or manipulation of internal services.

## Response

Secure the self-managed GitLab server from malicious webhooks through the console or GitLab API.
