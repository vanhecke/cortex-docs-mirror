# GitLab deploy keys assigned with write permissions

ID: appsec/appsec_cicd_27
Severity: Low
Tags: cortex-cloud, appsec

Deploy keys created on GitLab projects are assigned with write permissions. An attacker that obtains access to a deploy key with write permissions has excessive abilities on the project, such as editing the code of its repository.
