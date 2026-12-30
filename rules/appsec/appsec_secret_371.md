# GitLab Runner Registration Token detected in code

ID: appsec/appsec_secret_371
Severity: Critical
Tags: cortex-cloud, appsec

GitLab Runner registration tokens are used to register new runners with GitLab CI/CD. If exposed, attackers could register malicious runners to your GitLab instance, potentially executing unauthorized code in your CI/CD pipelines, stealing secrets, or compromising your build artifacts. Reset the token immediately and audit runner registrations.

## Response

Reset the GitLab Runner registration token immediately. Review and remove any unauthorized runners. Implement IP restrictions and use project-specific tokens where possible.
