# Branch protection not enforced on administrators
RuleID: APPSEC_CICD_33
Sev: LOW
Cat: Flow Control Mechanism
Tags: cortex-cloud; appsec
src: ci-cd-security/flow-control-mechanism/appsec-cicd-33

## Impact

Branch protection rules are not enforced on administrators in an actively used repository. These are a mechanism to enforce a set of requirements before code can be pushed to a repository branch. These rules can apply to organization and repository administrators or to exclude them. Despite the fact that administrators can modify branch protection rules, it is recommended to apply it to them, to assist with restricting push of unreviewed code to a branch. An actively used repository has at least two contributors, over 50 commits, and was updated in the last 90 days.

## Recommended Solution - Buildtime

To enforce branch protection on administrators: Browse to the repository settings. Under Branches, edit the rule that applies to the repository default branch. Check the Include Administrators setting.
