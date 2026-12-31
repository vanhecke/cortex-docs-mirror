# Package Explorer
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/package-explorer, xdr-api/aspm-cicd-and-application-security/package-explorer, cortex-cloud-api/aspm-cicd-and-application-security/package-explorer

APIs for retrieving structured information for a specific package version.

## Get Package Version Details

[only XSIAM]

> Retrieves structured information for a specific package version. Use the optional manager query parameter to filter results by package manager ecosystem. This read-only endpoint does not provide exposure details, remediation actions, or governance execution.\
> \
> \*\*Required license\*\*: Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieves structured information for a specific package version. Use the optional manager query parameter to filter results by package manager ecosystem. This read-only endpoint does not provide exposure details, remediation actions, or governance execution.\
> \
> \*\*Required license\*\*: Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Retrieves structured information for a specific package version. Use the optional manager query parameter to filter results by package manager ecosystem. This read-only endpoint does not provide exposure details, remediation actions, or governance execution.\
> \
> \*\*Required license\*\*: Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Package Explorer`

**GET** `/public_api/appsec/v1/package_explorer/packages/{name}/versions/{version}` (GetPackages)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `manager` (string): Optional. Filters the results to a specific package manager ecosystem (for example, NPM, YARN, MAVEN, or GRADLE). When omitted, results are returned for all ecosystems in which the package version was detected.
Responses:
- 200: OK
  - `PackageExplorerResponse`

Schemas:
- `PackageExplorerResponse` (object)
  - `ecosystem` (string): The package manager ecosystem where this package is used (for example, NPM, YARN, MAVEN, or GRADLE). Each result represents an ecosystem where the package version was detected.
  - `name` (string): Name of the package as it appears in the package manager registry.
  - `operational_risk` (string): The assessed operational risk level of the package version (for example, LOW, MEDIUM, or HIGH). Returns `null` if no assessment is available.
  - `package_type` ()
    - allOf:
      - `PackageType`
  - `used_in` (): Usage counts showing where this package version is used, including code repositories, runtime environments, and deployed artifacts within the ecosystem.
    - allOf:
      - `UsedInCounts`
    - (): Usage counts showing where this package version is used, including code repositories, runtime environments, and deployed artifacts within the ecosystem.
  - `version` (string): The version of the package.
  - `vulnerabilities` (): Number of known vulnerabilities for this package version by severity level.
    - allOf:
      - `VulnerabilityCounts`
    - (): Number of known vulnerabilities for this package version by severity level.
- `PackageType` (string, enum: OSS, OS): Type of the package. OSS indicates an open-source software package; OS indicates an operating system package.
  - (string, enum: OSS, OS): Type of the package. OSS indicates an open-source software package; OS indicates an operating system package.
- `UsedInCounts` (object)
  - `code` (number double): Number of code repositories that include this package.
  - `deploy` (number double): Number of deployed artifacts or images that include this package.
  - `runtime` (number double): Number of runtime environments where this package is detected.
- `VulnerabilityCounts` (object)
  - `critical` (number double): Number of critical-severity vulnerabilities associated with this package version.
  - `high` (number double): Number of high-severity vulnerabilities associated with this package version.
  - `info` (number double): Number of informational vulnerabilities associated with this package version.
  - `low` (number double): Number of low-severity vulnerabilities associated with this package version.
  - `medium` (number double): Number of medium-severity vulnerabilities associated with this package version.
