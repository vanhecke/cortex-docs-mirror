# Force push to default branch is allowed in GitLab

ID: appsec/appsec_cicd_82
Severity: Low
Tags: cortex-cloud, appsec

User accounts with Write permissions can force push to a default branch of an actively used repository and overwrite the commit history. If the repository is not stored on another source, a malicious user account can permanently delete the entire git history of the repository. An actively used repository has at least two contributors, over 50 commits, and was updated in the last 90 days.
