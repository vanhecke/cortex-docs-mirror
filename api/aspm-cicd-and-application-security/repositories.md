# Repositories
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/repositories, xdr-api/aspm-cicd-and-application-security/repositories, cortex-cloud-api/aspm-cicd-and-application-security/repositories

APIs for retrieving and updating repositories, scan configurations, and branches

## Get repositories

[only XSIAM]

> Get details on all repositories integrated with Cortex Cloud Application Security, providing detailed information and insights into repository artifacts, configurations, and dependencies.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get details on all repositories integrated with Cortex Cloud Application Security, providing detailed information and insights into repository artifacts, configurations, and dependencies.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get details on all repositories integrated with Cortex Cloud Application Security, providing detailed information and insights into repository artifacts, configurations, and dependencies.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Repositories`

**GET** `/public_api/appsec/v1/repositories` (GetRepositoryAssets)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `source` (array of `IntegrationType`); `search` (string); `offset` (number); `limit` (number)
Responses:
- 200: Ok
  - (array of `Omit_Repository.assetId_`)

Schemas:
- `IntegrationType` (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
  - (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
- `Omit_Repository.assetId_` ()
  - `Pick_Repository.Exclude_keyofRepository.assetId__`
- `Branch` (object)
  - `diskSize` (number double)
  - `firstScanDate` (string): Timestamp of the first scan performed
  - `id` (string): Branch ID
  - `isPrimary` (boolean): Indicates whether or not the branch is the primary branch
  - `lastApiCallDate` (string)
  - `lastCloneDate` (string)
  - `lastCloneSha` (string)
  - `lastScanDate` (string): Timestamp of the last scan execution
  - `name` (string): Branch name
  - `repositoryId` (string): Repository ID
- `PRScanning` (object): Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
  - Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
  - `blockOnError` (boolean, required)
  - `isEnabled` (boolean, required): Indicates whether the PR scan is enabled
- `Pick_Repository.Exclude_keyofRepository.assetId__` (object) RepositoryResponse.
  - `creationDate` (string)
  - `defaultBranch` (string)
  - `description` (string): Description describing the repository
  - `diskSize` (number double)
  - `externalId` (string)
  - `id` (string): Repository ID
  - `integrationId` (string)
  - `isArchived` (boolean): Whether the repository is archived
  - `isBillable` (boolean): Whether the repository is billable
  - `isForked` (boolean): Whether the repository is forked
  - `isPublic` (boolean): Whether the repository is public
  - `isSelected` (boolean): Whether the repository is selected
  - `lastScanDate` (string)
  - `name` (string): The name of the repository in the version control system (VCS)
  - `observationTime` (number double): The date the repository was last updated
  - `organizationId` (string)
  - `owner` (string): Repository owner
  - `projectId` (string)
  - `scanConfiguration` (`ScanConfiguration`)
  - `scannedBranch` (string)
  - `scannedBranches` (array of `Branch`)
  - `source` (`IntegrationType`)
  - `status` (`RepositoryStatus`)
  - `url` (string): URL of the repository
- `RepositoryStatus` (object)
  - (any key: `RepositoryStatusDetails`)
  - `apiRead` (`RepositoryStatusDetails`, required)
  - `apiWrite` (`RepositoryStatusDetails`, required)
  - `clone` (`RepositoryStatusDetails`, required)
  - `connection` (`RepositoryStatusDetails`, required)
  - `token` (`RepositoryStatusDetails`, required)
  - `webhookSubscription` (`RepositoryStatusDetails`, required)
- `RepositoryStatusDetails` (object)
  - `reason` (string)
  - `status` (`StatusValue`, required)
- `ScanConfiguration` (object): The configuration of an Application Security code scanner
  - The configuration of an Application Security code scanner
  - `excludedPaths` (array of string)
  - `prScanning` (`PRScanning`)
  - `scanners` (`ScannerTypes`)
  - `taggingBot` (`TaggingBot`)
- `ScannerConfig` (object): Scanner configuration
  - Scanner configuration
  - `isEnabled` (boolean, required): Indicates whether this scanner is enabled
  - `scanOptions` (object)
    - (any key: boolean)
- `ScannerTypes` (object): Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans
  - Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans
  - `GIT_HISTORY` (`ScannerConfig`, required)
  - `IAC` (`ScannerConfig`, required)
  - `SCA` (`ScannerConfig`, required)
  - `SECRETS` (`ScannerConfig`, required)
- `StatusValue` (string, enum: INVALID, VALID)
  - (string, enum: INVALID, VALID)
- `TaggingBot` (object)
  - `tagModuleBlocks` (boolean, required)
  - `tagResourceBlocks` (boolean, required)

## Get a repository

[only XSIAM]

> Get details on the Application Security repository specified by its asset ID.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get details on the Application Security repository specified by its asset ID.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get details on the Application Security repository specified by its asset ID.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Repositories`

**GET** `/public_api/appsec/v1/repositories/{assetId}` (GetRepositoryAssetByAssetId)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `assetId` (string, required): Asset ID
Responses:
- 200: Ok
  - `Omit_Repository.assetId_`

Schemas:
- `Omit_Repository.assetId_` ()
  - `Pick_Repository.Exclude_keyofRepository.assetId__`
- `Branch` (object)
  - `diskSize` (number double)
  - `firstScanDate` (string): Timestamp of the first scan performed
  - `id` (string): Branch ID
  - `isPrimary` (boolean): Indicates whether or not the branch is the primary branch
  - `lastApiCallDate` (string)
  - `lastCloneDate` (string)
  - `lastCloneSha` (string)
  - `lastScanDate` (string): Timestamp of the last scan execution
  - `name` (string): Branch name
  - `repositoryId` (string): Repository ID
- `IntegrationType` (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
  - (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
- `PRScanning` (object): Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
  - Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
  - `blockOnError` (boolean, required)
  - `isEnabled` (boolean, required): Indicates whether the PR scan is enabled
- `Pick_Repository.Exclude_keyofRepository.assetId__` (object) RepositoryResponse.
  - `creationDate` (string)
  - `defaultBranch` (string)
  - `description` (string): Description describing the repository
  - `diskSize` (number double)
  - `externalId` (string)
  - `id` (string): Repository ID
  - `integrationId` (string)
  - `isArchived` (boolean): Whether the repository is archived
  - `isBillable` (boolean): Whether the repository is billable
  - `isForked` (boolean): Whether the repository is forked
  - `isPublic` (boolean): Whether the repository is public
  - `isSelected` (boolean): Whether the repository is selected
  - `lastScanDate` (string)
  - `name` (string): The name of the repository in the version control system (VCS)
  - `observationTime` (number double): The date the repository was last updated
  - `organizationId` (string)
  - `owner` (string): Repository owner
  - `projectId` (string)
  - `scanConfiguration` (`ScanConfiguration`)
  - `scannedBranch` (string)
  - `scannedBranches` (array of `Branch`)
  - `source` (`IntegrationType`)
  - `status` (`RepositoryStatus`)
  - `url` (string): URL of the repository
- `RepositoryStatus` (object)
  - (any key: `RepositoryStatusDetails`)
  - `apiRead` (`RepositoryStatusDetails`, required)
  - `apiWrite` (`RepositoryStatusDetails`, required)
  - `clone` (`RepositoryStatusDetails`, required)
  - `connection` (`RepositoryStatusDetails`, required)
  - `token` (`RepositoryStatusDetails`, required)
  - `webhookSubscription` (`RepositoryStatusDetails`, required)
- `RepositoryStatusDetails` (object)
  - `reason` (string)
  - `status` (`StatusValue`, required)
- `ScanConfiguration` (object): The configuration of an Application Security code scanner
  - The configuration of an Application Security code scanner
  - `excludedPaths` (array of string)
  - `prScanning` (`PRScanning`)
  - `scanners` (`ScannerTypes`)
  - `taggingBot` (`TaggingBot`)
- `ScannerConfig` (object): Scanner configuration
  - Scanner configuration
  - `isEnabled` (boolean, required): Indicates whether this scanner is enabled
  - `scanOptions` (object)
    - (any key: boolean)
- `ScannerTypes` (object): Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans
  - Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans
  - `GIT_HISTORY` (`ScannerConfig`, required)
  - `IAC` (`ScannerConfig`, required)
  - `SCA` (`ScannerConfig`, required)
  - `SECRETS` (`ScannerConfig`, required)
- `StatusValue` (string, enum: INVALID, VALID)
  - (string, enum: INVALID, VALID)
- `TaggingBot` (object)
  - `tagModuleBlocks` (boolean, required)
  - `tagResourceBlocks` (boolean, required)

## Get a repository scan configuration

[only XSIAM]

> Get the details of an Application Security scan configuration.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get the details of an Application Security scan configuration.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get the details of an Application Security scan configuration.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Repositories`

**GET** `/public_api/appsec/v1/repositories/{assetId}/scan-configuration` (GetAssetScanConfiguration)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `assetId` (string, required)
Responses:
- 200: Ok
  - `ScanConfiguration`

Schemas:
- `ScanConfiguration` (object): The configuration of an Application Security code scanner
  - The configuration of an Application Security code scanner
  - `excludedPaths` (array of string)
  - `prScanning` (`PRScanning`)
  - `scanners` (`ScannerTypes`)
  - `taggingBot` (`TaggingBot`)
- `PRScanning` (object): Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
  - Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. The scan results are based on default enforcement thresholds.
  - `blockOnError` (boolean, required)
  - `isEnabled` (boolean, required): Indicates whether the PR scan is enabled
- `ScannerConfig` (object): Scanner configuration
  - Scanner configuration
  - `isEnabled` (boolean, required): Indicates whether this scanner is enabled
  - `scanOptions` (object)
    - (any key: boolean)
- `ScannerTypes` (object): Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans
  - Details on each type of scanner: Branch periodic scans, CI scans, IaC scans, Secrets scans
  - `GIT_HISTORY` (`ScannerConfig`, required)
  - `IAC` (`ScannerConfig`, required)
  - `SCA` (`ScannerConfig`, required)
  - `SECRETS` (`ScannerConfig`, required)
- `TaggingBot` (object)
  - `tagModuleBlocks` (boolean, required)
  - `tagResourceBlocks` (boolean, required)

## Update a repository scan configuration

[only XSIAM]

> Update the configuration of an Application Security scan.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update the configuration of an Application Security scan.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Update the configuration of an Application Security scan.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Repositories`

**PUT** `/public_api/appsec/v1/repositories/{assetId}/scan-configuration` (UpdateAssetScanConfiguration)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `assetId` (string, required): The unique asset ID of the repository.
Request body (application/json, required):
- `excludedPaths` (array of string): A list of file or directory paths to exclude from scanning. Paths are relative to the repository root and support wildcard patterns. - **Exclude directories:** Enter folder names to exclude all files inside, such as `node_modules/`, `tests/`, `dist/`. - **Exclude files by pattern:** Use wildcards — `*` for any number of characters, `?` for a single character. For example, `.*.log` excludes all log files, `*.min.js` excludes all minified JavaScript files. - **Use a comma-separated list:** Separate multiple exclusions with commas. For example, `node_modules/, dist/, docs/`. - **Avoid leading slashes:** Use `dist/`, not `/dist/`.
- `prScanning` (object): Pull Request (PR) scan settings. PR scans are triggered by version control system events (GitHub, GitLab, Bitbucket, Azure Repos) or webhooks.
  - `blockOnError` (boolean, required): When `true`, pull requests (PRs) automatically fail on a scan error. This prevents security risks and misconfigurations from being merged into the codebase.
  - `isEnabled` (boolean, required): When `true`, security scans automatically trigger on a pull request (PR) to identify potential security risks or misconfigurations before the code is merged.
- `scanners` (object): Scanner settings to update
  - `IAC` (object): Configure the Infrastructure as Code (IaC) scanner to detect security risks and compliance violations in your IaC templates before deployment.
    - `isEnabled` (boolean, required): When `true`, enables this scanner to run on the repository.
  - `SCA` (object): Configure the Software Composition Analysis (SCA) scanner to identify known vulnerabilities in your open-source dependencies.
    - `isEnabled` (boolean, required): When `true`, enables this scanner to run on the repository.
  - `SECRETS` (object): Configure the Secrets scanner to identify hardcoded credentials, such as API keys, access tokens, private keys, and passwords, embedded in source code, configuration files, and Git history.
    - `isEnabled` (boolean, required): When `true`, enables this scanner to run on the repository.
    - `scanOptions` (object): Scanner-specific options for the Secrets scanner. These options control additional scanning behaviors.
      - `gitHistory` (boolean): When `true`, enables Git history scanning to automatically detect secrets still present in the repository's past commits. By identifying these exposed credentials, you can proactively address risks and prevent potential data breaches.
      - `secretValidation` (boolean): When `true`, enables secrets validation to check a detected secret's activity status via public APIs. This allows you to prioritize and address only active, exposed secrets. Secrets validation scanning is available through the Cortex tenant and IDE extensions.
- `taggingBot` (object): Configuration for the tagging bot. When enabled, automatically appends a unique `yor_trace` ID to resource and module blocks when a pull request is opened. This identifier enables precise code-to-cloud tracing throughout the software development lifecycle.
  - `tagModuleBlocks` (boolean, required): When `true`, the tagging bot automatically appends a unique `yor_trace` ID to IaC module blocks when a pull request is opened.
  - `tagResourceBlocks` (boolean, required): When `true`, the tagging bot automatically appends a unique yor_trace ID to IaC resource blocks when a pull request is opened.
Responses:
- 204: No content. Indicates that the Scan configuration updated successfully.

## Get AppSec repository branches

[only XSIAM]

> Get the details of the Application Security repository branches.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Get the details of the Application Security repository branches.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Get the details of the Application Security repository branches.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Repositories`

**GET** `/public_api/appsec/v1/repositories/{assetId}/branches` (GetScannedBranches)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `assetId` (string, required)
Responses:
- 200: Ok
  - (array of `Branch`)

Schemas:
- `Branch` (object)
  - `diskSize` (number double)
  - `firstScanDate` (string): Timestamp of the first scan performed
  - `id` (string): Branch ID
  - `isPrimary` (boolean): Indicates whether or not the branch is the primary branch
  - `lastApiCallDate` (string)
  - `lastCloneDate` (string)
  - `lastCloneSha` (string)
  - `lastScanDate` (string): Timestamp of the last scan execution
  - `name` (string): Branch name
  - `repositoryId` (string): Repository ID

## Update an AppSec repository branch

[only XSIAM]

> Update the Application Security repository branch by indicating the primary branch.\
> \
> \*\*Required license:\*\* Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update the Application Security repository branch by indicating the primary branch.\
> \
> \*\*Required license:\*\* Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Update the Application Security repository branch by indicating the primary branch.\
> \
> \*\*Required license:\*\* Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Repositories`

**PUT** `/public_api/appsec/v1/repositories/{assetId}/branches` (SetPersistBranches)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `assetId` (string, required)
Request body (application/json, required):
- `SetPersistBranchesApi`
Responses:
- 204: No content

Schemas:
- `SetPersistBranchesApi` (object)
  - `primaryBranch` (string, required)
  - `selectedBranches` (array of string, required)
