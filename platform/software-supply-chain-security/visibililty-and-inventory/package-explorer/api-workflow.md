# API workflow
> Retrieve package intelligence for a specific version through the Package API.
Applies to: APPSEC
Other versions: APPSEC `../../../application-security-posture-management-aspm/applications/import-applications-from-a-csv-file/api-workflow.md`; APPSEC `../../../application-security-posture-management-aspm/unified-application-security-policies/api-workflow.md`; APPSEC `../../../code-security/code-security-scanners/malicious-packages/api-workflow.md`; APPSEC `../../risk-and-remediation/malicious-packages/api-workflow.md`
src: application-security/software-supply-chain-security/visibililty-and-inventory/package-explorer/api-workflow

Use the Package API to retrieve the intelligence Cortex Cloud holds for a specific package and version, for example, to enrich an internal dependency dashboard entry, or to gate a build step on the operational risk and vulnerability counts of a known dependency.

## Supported operation

| Operation | Method | Endpoint | Description |
|---|---|---|---|
| Get package | `GET` | `/public_api/appsec/v1/package_explorer/packages/{name}/versions/{version}` | Retrieve the record for a single package identified by `{name}` and `{version}`. An optional `manager` query parameter disambiguates a package that exists in more than one package manager |

For request and response schemas, see [Package Explorer](../../../../api/aspm-cicd-and-application-security/package-explorer.md).
