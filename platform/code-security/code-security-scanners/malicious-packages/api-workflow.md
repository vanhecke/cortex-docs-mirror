# API Workflow
> Check packages for malicious status through the public API.
Applies to: APPSEC
Other versions: APPSEC `../../../application-security-posture-management-aspm/applications/import-applications-from-a-csv-file/api-workflow.md`; APPSEC `../../../application-security-posture-management-aspm/unified-application-security-policies/api-workflow.md`; APPSEC `../../../software-supply-chain-security/risk-and-remediation/malicious-packages/api-workflow.md`; APPSEC `../../../software-supply-chain-security/visibililty-and-inventory/package-explorer/api-workflow.md`
src: application-security/code-security/code-security-scanners/malicious-packages/api-workflow

#### When to use the API

Use the public API to check packages for malicious status from external consumers and automation, for example, to evaluate a dependency set outside the tenant.\
NOTE: The Cortex CLI consumes these same public endpoints because it runs outside the Kubernetes cluster and cannot reach the internal endpoints.

#### Supported operations

| Operation | Method | Endpoint | Description |
|---|---|---|---|
| Check packages (boolean) | POST | `public_api/appsec/v1/packages/malicious` | Returns, for each submitted package, whether it is malicious. |
| Query packages (full details) | POST | `public_api/appsec/v1/packages/malicious/query` | Returns full malicious package details — Malware ID, affected versions, summary, and advisory link — for confirmed malicious packages. |

For detailed information on Malicious Package APIs, refer to [Cortex API Overview](../../../readme~k8s.md).
