# Code To Cloud Coverage
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/code-to-cloud-coverage, xdr-api/aspm-cicd-and-application-security/code-to-cloud-coverage, cortex-cloud-api/aspm-cicd-and-application-security/code-to-cloud-coverage

API for retrieving code-to-cloud coverage ratio for the requested view.

## Get Code-to-Cloud Coverage Ratio

[only XSIAM]

> Returns the Code-to-Cloud coverage ratio, which measures the percentage of your assets that have a traceable lineage between code and cloud. This is the same value shown on the Code to Cloud dashboard.\
> \
> Set \`direction\` to choose which way lineage is traced, and \`type\` to choose which kind of asset to trace:\
> \
> \| \`direction\` | Traces |\
> \|---|---|\
> \| \`code\_to\_cloud\` | Repositories → their deployed cloud assets |\
> \| \`cloud\_to\_code\` | Cloud assets → their source repositories |\
> \
> \| \`type\` | Traces |\
> \|---|---|\
> \| \`artifact\` | Repositories → the cloud images built from them |\
> \| \`infrastructure\` | IaC resources → the cloud assets deployed from them |\
> \
> \#### Required license\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Returns the Code-to-Cloud coverage ratio, which measures the percentage of your assets that have a traceable lineage between code and cloud. This is the same value shown on the Code to Cloud dashboard.\
> \
> Set \`direction\` to choose which way lineage is traced, and \`type\` to choose which kind of asset to trace:\
> \
> \| \`direction\` | Traces |\
> \|---|---|\
> \| \`code\_to\_cloud\` | Repositories → their deployed cloud assets |\
> \| \`cloud\_to\_code\` | Cloud assets → their source repositories |\
> \
> \| \`type\` | Traces |\
> \|---|---|\
> \| \`artifact\` | Repositories → the cloud images built from them |\
> \| \`infrastructure\` | IaC resources → the cloud assets deployed from them |\
> \
> \#### Required license\
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Returns the Code-to-Cloud coverage ratio, which measures the percentage of your assets that have a traceable lineage between code and cloud. This is the same value shown on the Code to Cloud dashboard.\
> \
> Set \`direction\` to choose which way lineage is traced, and \`type\` to choose which kind of asset to trace:\
> \
> \| \`direction\` | Traces |\
> \|---|---|\
> \| \`code\_to\_cloud\` | Repositories → their deployed cloud assets |\
> \| \`cloud\_to\_code\` | Cloud assets → their source repositories |\
> \
> \| \`type\` | Traces |\
> \|---|---|\
> \| \`artifact\` | Repositories → the cloud images built from them |\
> \| \`infrastructure\` | IaC resources → the cloud assets deployed from them |\
> \
> \#### Required license\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Code to Cloud Coverage`

**GET** `/public_api/appsec/v1/code-to-cloud/coverage` (GetCoverage)
Query parameters: `direction` (`CodeToCloudDirection`, required); `type` (`CodeToCloudDashboardType`, required); `only_onboarded` (boolean, default `false`): If `true`, only onboarded repositories are included in the calculation. Only applies when direction is `code_to_cloud` and type is `artifact`; ignored otherwise.; `application` (string): Limit the calculation to a single application, by name.; `provider` (string): Limit the calculation to a single provider, by name .
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `CoveragePublicApiResponse`

Schemas:
- `CodeToCloudDirection` (string, enum: code_to_cloud, cloud_to_code): The direction to trace lineage
  - (string, enum: code_to_cloud, cloud_to_code): The direction to trace lineage
- `CodeToCloudDashboardType` (string, enum: artifact, infrastructure): The asset type to calculate coverage
  - (string, enum: artifact, infrastructure): The asset type to calculate coverage
- `CoveragePublicApiResponse` (object): Returns the coverage ratio for the requested `direction` and `type`.
  - Returns the coverage ratio for the requested `direction` and `type`.
  - `coverage` (number double): The coverage ratio, as a decimal between `0` and `1`. Multiply by 100 to get the percentage shown on the Code to Cloud dashboard. Returns `0` if there isn't enough data to calculate coverage.
