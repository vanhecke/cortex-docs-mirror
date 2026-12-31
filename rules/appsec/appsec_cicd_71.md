# GitLab project job token authorized to access other projects
RuleID: APPSEC_CICD_71
Sev: LOW
Cat: Pipeline Based Access Controls
Tags: cortex-cloud; appsec
src: ci-cd-security/pipeline-based-access-controls/appsec-cicd-71

## Impact

GitLab pipeline jobs are assigned with a token that enables authenticating to specific GitLab API endpoints. https://docs.gitlab.com/ee/ci/jobs/ci_job_token The token is assigned with the same permissions as the user who triggered the pipeline job. The token scope can be limited to the current project only, or to be authorized with access to any private project as the triggering user account. An unlimited token can allow attackers compromising the pipeline job to misuse the permissions granted by the token scope to expand their attack surface by executing further attacks against additional projects.

## Recommended Solution - Buildtime

Limit pipeline job token scope: Browse to the project Settings. Under CI/CD, expand Token Access and enable the Limit CI_JOB_TOKEN access setting.
