# GitHub repository defined in Terraform is not Private
RuleID: APPSEC_GIT_1
Sev: LOW
Cat: Storage
Subcat: Permissions
FW: Terraform, Terraform Plan
Tags: cortex-cloud; appsec
src: secrets-security/appsec-git-1

## Impact

When you create a Cloud repository, you specify whether it's private or public, but you can also change this setting at any time. If your repository is public, anyone can access and fork it. If your repository is private, you can specify who exactly can access your repository and whether they can fork it.

## How to Fix

*GitHub Warning: This may break references to the repository On GitHub.com, navigate to the repository. In the menu bar under the repository name click on Settings In the "Danger Zone" section, click on "Change repository visibility" Choose private Terraform resource "github_repository" "example" { name = "example" description = "My awesome codebase" + visibility = "private" template { owner = "github" repository = "terraform-template-module" include_all_branches = true } }
