# NPM package downloaded from git without commit hash reference

ID: appsec/appsec_cicd_313
Severity: Medium
Tags: cortex-cloud, appsec

NPM packages can be installed using a URL of a git repository, which may contain a reference to a branch, tag or commit hash. Without using a commit hash reference, the integrity of the downloaded package cannot be guaranteed. This can result in developers or build servers downloading a different version of the package than intended, potentially containing malicious code. This could expose both the development and production environments to risks.

## Response

Pin the package URL: Uninstall the downloaded NPM package: Execute npm uninstall <package>. Reinstall the package with a commit hash reference: Run npm install <github_url>. For more information refer to https://docs.npmjs.com/cli/v10/commands/npm-install#description
