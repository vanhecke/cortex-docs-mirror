# Auto-merge configured in pipeline

ID: appsec/appsec_cicd_118
Severity: Medium
Tags: cortex-cloud, appsec

Auto-merge logic in pipelines is usually executed when conditions that check for minor changes in the code are met. These conditions may contain flaws, allowing attackers with "write" access to take advantage of them in order to bypass pull request reviews and to merge malicious code to protected branches.

## Response

We recommend removing auto-merge logic from pipelines.
