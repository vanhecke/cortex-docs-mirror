# Data Sources
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/data-sources, xdr-api/aspm-cicd-and-application-security/data-sources, cortex-cloud-api/aspm-cicd-and-application-security/data-sources

APIs for managing integrations

## Get all Data Sources

[only XSIAM]

> Retrieve a list of all data source instances configured in your Cortex environment. You can filter the results by data source type and category.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieve a list of all data source instances configured in your Cortex environment. You can filter the results by data source type and category.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Retrieve a list of all data source instances configured in your Cortex environment. You can filter the results by data source type and category.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Data Sources`

**GET** `/public_api/appsec/v1/data_source_instances` (GetDataSourceInstances)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Query parameters: `type` (`UrlIntegrationType`): Type of data source instance to retrieve.; `type_category` (`UrlIntegrationTypeCategory`): Category of data source instances to retrieve.
Responses:
- 200: Ok
  - allOf:
    - `Integration`
    - `repositoriesCount` (number double, required): Total number of repositories associated with this data source instance.

Schemas:
- `UrlIntegrationType` (string, enum: github, github-enterprise, gitlab, gitlab-self-managed, azure-repos, cortex-cli, bitbucket, bitbucket-datacenter, aws-code-commit, hcp-tfc-run-tasks, hcp-tfe-run-tasks, sonar-qube, veracode, semgrep, circle-ci-cd, jenkins-server, aws-code-build, circle-ci, github-actions, jenkins, collector, snyk, jfrog)
  - (string, enum: github, github-enterprise, gitlab, gitlab-self-managed, azure-repos, cortex-cli, bitbucket, bitbucket-datacenter, aws-code-commit, hcp-tfc-run-tasks, hcp-tfe-run-tasks, sonar-qube, veracode, semgrep, circle-ci-cd, jenkins-server, aws-code-build, circle-ci, github-actions, jenkins, collector, snyk, jfrog)
- `UrlIntegrationTypeCategory` (string, enum: external-vendor-integrations, vcs-integrations, ci-cd-scanning-integrations, cli-integrations)
  - (string, enum: external-vendor-integrations, vcs-integrations, ci-cd-scanning-integrations, cli-integrations)
- `Integration` (object): Integration details
  - Integration details
  - `creationDate` (string, required): Date and time when the data source instance was created.
  - `domain` (`IntegrationDomain`)
  - `id` (string, required): Unique identifier (ID) of the data source instance.
  - `instanceVersion` (string): Version of the data source instance configuration.
  - `lastUpdateDate` (string, required): Date and time when the data source instance was last updated.
  - `scanTypes` (object)
    - (any key: `scanType`)
  - `selectionType` (`SelectionType`)
  - `selfSignedCertificate` (string): PEM-encoded self-signed certificate used for secure communication with the data source.
  - `state` (array of string): Integration state
  - `status` (`IntegrationStatus`)
  - `statusDetails` (object)
    - (any key: `IntegrationStatusDetails`)
  - `tenantId` (string): Tenant ID that owns this data source instance.
  - `transporter` (`Transporter`)
  - `type` (`IntegrationType`, required)
  - `typeCategory` (`TypeCategory`)
  - `uniqueIdentifier` (string): Unique identifier of the integration
- `IntegrationDomain` (object): Domain configuration specifying the hostname and protocol for the data source instance
  - Domain configuration specifying the hostname and protocol for the data source instance
  - `hostname` (string, required): Hostname or domain name of the external data source.
  - `protocol` (`IntegrationProtocol`, required)
- `IntegrationProtocol` (string, enum: http, https): Communication protocol used to connect to the data source.
  - (string, enum: http, https): Communication protocol used to connect to the data source.
- `IntegrationStatus` (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
  - (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
- `IntegrationStatusDetails` (object): Detailed status information for a specific component of the data source instance.
  - Detailed status information for a specific component of the data source instance.
  - `error` (string): Error code or identifier if the component is in an error state.
  - `message` (string): Human-readable message providing additional context about the status.
  - `status` (`StatusValue`, required)
  - `timestamp` (string): ISO 8601 timestamp indicating when the status was last evaluated.
- `IntegrationType` (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
  - (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
- `SelectionType` (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
  - (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
- `StatusValue` (string, enum: INVALID, VALID)
  - (string, enum: INVALID, VALID)
- `Transporter` (object): Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - `brokerDeviceId` (string, required): Unique identifier of the broker device used for the transporter connection.
  - `connectionName` (string, required): Name of the transporter connection.
- `TypeCategory` (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
  - (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
- `scanType` (object): Configuration for a specific scan type within a data source instance.
  - Configuration for a specific scan type within a data source instance.
  - `isEnabled` (boolean, required): Indicates whether this scan type is enabled for the data source instance.

## Create AppSec Data Sources

[only XSIAM]

> Create a new data source instance to connect an external system to your Cortex environment.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Create a new data source instance to connect an external system to your Cortex environment.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Create a new data source instance to connect an external system to your Cortex environment.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Data Sources`

**POST** `/public_api/appsec/v1/data_source_instances` (CreateDataSourceInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateIntegrationBody`
Responses:
- 200: Ok
  - `Integration`
- 422: Validation error.
  - `details` (object): Detailed validation error information, keyed by field path.
    - (any key: object)
      - `message` (string)
  - `errorCode` (string): Error code identifying the type of validation failure.
  - `message` (string): Human-readable message describing the validation error.

Schemas:
- `CreateIntegrationBody` (object): Define the integration configuration
  - Define the integration configuration
  - `credentials` (`Partial_IntegrationCredentials_`)
  - `domain` (`IntegrationDomain`)
  - `selfSignedCertificate` (string): PEM-encoded self-signed certificate for secure communication.
  - `transporter` (`Transporter`)
  - `type` (`IntegrationType`, required)
  - `uniqueProperties` (`Record_string.unknown_`)
- `Integration` (object): Integration details
  - Integration details
  - `creationDate` (string, required): Date and time when the data source instance was created.
  - `domain` (`IntegrationDomain`)
  - `id` (string, required): Unique identifier (ID) of the data source instance.
  - `instanceVersion` (string): Version of the data source instance configuration.
  - `lastUpdateDate` (string, required): Date and time when the data source instance was last updated.
  - `scanTypes` (object)
    - (any key: `scanType`)
  - `selectionType` (`SelectionType`)
  - `selfSignedCertificate` (string): PEM-encoded self-signed certificate used for secure communication with the data source.
  - `state` (array of string): Integration state
  - `status` (`IntegrationStatus`)
  - `statusDetails` (object)
    - (any key: `IntegrationStatusDetails`)
  - `tenantId` (string): Tenant ID that owns this data source instance.
  - `transporter` (`Transporter`)
  - `type` (`IntegrationType`, required)
  - `typeCategory` (`TypeCategory`)
  - `uniqueIdentifier` (string): Unique identifier of the integration
- `IntegrationCredentialsType` (string, enum: OAUTH, PAT): Type of authentication method used for the data source connection.
  - (string, enum: OAUTH, PAT): Type of authentication method used for the data source connection.
- `IntegrationDomain` (object): Domain configuration specifying the hostname and protocol for the data source instance
  - Domain configuration specifying the hostname and protocol for the data source instance
  - `hostname` (string, required): Hostname or domain name of the external data source.
  - `protocol` (`IntegrationProtocol`, required)
- `IntegrationProtocol` (string, enum: http, https): Communication protocol used to connect to the data source.
  - (string, enum: http, https): Communication protocol used to connect to the data source.
- `IntegrationStatus` (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
  - (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
- `IntegrationStatusDetails` (object): Detailed status information for a specific component of the data source instance.
  - Detailed status information for a specific component of the data source instance.
  - `error` (string): Error code or identifier if the component is in an error state.
  - `message` (string): Human-readable message providing additional context about the status.
  - `status` (`StatusValue`, required)
  - `timestamp` (string): ISO 8601 timestamp indicating when the status was last evaluated.
- `IntegrationType` (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
  - (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
- `Partial_IntegrationCredentials_` (object): Authentication credentials required to connect to the external data source. All properties are optional to support different authentication methods.
  - Authentication credentials required to connect to the external data source. All properties are optional to support different authentication methods.
  - `clientId` (string): Client ID for OAuth-based authentication with the data source.
  - `clientSecret` (string): Client secret for OAuth-based authentication with the data source.
  - `password` (string): Password for basic authentication with the data source.
  - `refreshToken` (string): Refresh token used to obtain a new authentication token when the current one expires.
  - `token` (string): Authentication token, such as a personal access token (PAT), used to authenticate with the data source.
  - `type` (`IntegrationCredentialsType`)
  - `username` (string): Username for basic authentication with the data source.
  - `webhookAuthKey` (string): Authentication key used to validate incoming webhook requests from the data source.
  - `webhookAuthKeyId` (string): Webhook authentication key ID used for webhook-based integrations.
- `Record_string.unknown_` (object): A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
  - (object): A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
- `SelectionType` (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
  - (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
- `StatusValue` (string, enum: INVALID, VALID)
  - (string, enum: INVALID, VALID)
- `Transporter` (object): Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - `brokerDeviceId` (string, required): Unique identifier of the broker device used for the transporter connection.
  - `connectionName` (string, required): Name of the transporter connection.
- `TypeCategory` (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
  - (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
- `scanType` (object): Configuration for a specific scan type within a data source instance.
  - Configuration for a specific scan type within a data source instance.
  - `isEnabled` (boolean, required): Indicates whether this scan type is enabled for the data source instance.

## Get an AppSec Data Source

[only XSIAM]

> Retrieve the details of a specific data source instance identified by its ID.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Retrieve the details of a specific data source instance identified by its ID.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Retrieve the details of a specific data source instance identified by its ID.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Data Sources`

**GET** `/public_api/appsec/v1/data_source_instances/{id}` (GetDataSourceInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string, required): Unique ID of the data source instance to retrieve. You can retrieve this value from the `id` field in the response of [Get all Data Sources](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/data-sources#get-public_api-appsec-v1-data_source_instances) or [Create Appsec Data Sources](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/data-sources#post-public_api-appsec-v1-data_source_instances) endpoint.
Responses:
- 200: Ok
  - `Integration`
- 404: Not Found
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable message describing the error.

Schemas:
- `Integration` (object): Integration details
  - Integration details
  - `creationDate` (string, required): Date and time when the data source instance was created.
  - `domain` (`IntegrationDomain`)
  - `id` (string, required): Unique identifier (ID) of the data source instance.
  - `instanceVersion` (string): Version of the data source instance configuration.
  - `lastUpdateDate` (string, required): Date and time when the data source instance was last updated.
  - `scanTypes` (object)
    - (any key: `scanType`)
  - `selectionType` (`SelectionType`)
  - `selfSignedCertificate` (string): PEM-encoded self-signed certificate used for secure communication with the data source.
  - `state` (array of string): Integration state
  - `status` (`IntegrationStatus`)
  - `statusDetails` (object)
    - (any key: `IntegrationStatusDetails`)
  - `tenantId` (string): Tenant ID that owns this data source instance.
  - `transporter` (`Transporter`)
  - `type` (`IntegrationType`, required)
  - `typeCategory` (`TypeCategory`)
  - `uniqueIdentifier` (string): Unique identifier of the integration
- `IntegrationDomain` (object): Domain configuration specifying the hostname and protocol for the data source instance
  - Domain configuration specifying the hostname and protocol for the data source instance
  - `hostname` (string, required): Hostname or domain name of the external data source.
  - `protocol` (`IntegrationProtocol`, required)
- `IntegrationProtocol` (string, enum: http, https): Communication protocol used to connect to the data source.
  - (string, enum: http, https): Communication protocol used to connect to the data source.
- `IntegrationStatus` (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
  - (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
- `IntegrationStatusDetails` (object): Detailed status information for a specific component of the data source instance.
  - Detailed status information for a specific component of the data source instance.
  - `error` (string): Error code or identifier if the component is in an error state.
  - `message` (string): Human-readable message providing additional context about the status.
  - `status` (`StatusValue`, required)
  - `timestamp` (string): ISO 8601 timestamp indicating when the status was last evaluated.
- `IntegrationType` (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
  - (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
- `SelectionType` (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
  - (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
- `StatusValue` (string, enum: INVALID, VALID)
  - (string, enum: INVALID, VALID)
- `Transporter` (object): Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - `brokerDeviceId` (string, required): Unique identifier of the broker device used for the transporter connection.
  - `connectionName` (string, required): Name of the transporter connection.
- `TypeCategory` (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
  - (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
- `scanType` (object): Configuration for a specific scan type within a data source instance.
  - Configuration for a specific scan type within a data source instance.
  - `isEnabled` (boolean, required): Indicates whether this scan type is enabled for the data source instance.

## Update an AppSec Data Source

[only XSIAM]

> Update the configuration of an existing data source instance.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Update the configuration of an existing data source instance.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Update the configuration of an existing data source instance.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Data Sources`

**PUT** `/public_api/appsec/v1/data_source_instances/{id}` (UpdateDataSourceInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string, required): Unique ID of the data source instance to update. You can retrieve this value from the `id` field in the response of [Get all Data Sources](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/data-sources#get-public_api-appsec-v1-data_source_instances) or [Create Appsec Data Sources](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/data-sources#post-public_api-appsec-v1-data_source_instances) endpoint.
Request body (application/json, required):
- `UpdateIntegrationPublicBody`
Responses:
- 200: Ok
  - `Integration`
- 500: Internal Server Error
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable message describing the error.

Schemas:
- `UpdateIntegrationPublicBody` (object): Define the integration details
  - Define the integration details
  - `externalProjects` (array of `ExternalProjectInput`)
  - `selectionType` (`SelectionType`)
  - `state` (array of string): To update the integration for specific repositories, specify them here in the following format: `"state":"["org1"/"repo_name1", "org2"/"repo_name2"]`
  - `uniqueProperties` (`Record_string.unknown_`)
- `Integration` (object): Integration details
  - Integration details
  - `creationDate` (string, required): Date and time when the data source instance was created.
  - `domain` (`IntegrationDomain`)
  - `id` (string, required): Unique identifier (ID) of the data source instance.
  - `instanceVersion` (string): Version of the data source instance configuration.
  - `lastUpdateDate` (string, required): Date and time when the data source instance was last updated.
  - `scanTypes` (object)
    - (any key: `scanType`)
  - `selectionType` (`SelectionType`)
  - `selfSignedCertificate` (string): PEM-encoded self-signed certificate used for secure communication with the data source.
  - `state` (array of string): Integration state
  - `status` (`IntegrationStatus`)
  - `statusDetails` (object)
    - (any key: `IntegrationStatusDetails`)
  - `tenantId` (string): Tenant ID that owns this data source instance.
  - `transporter` (`Transporter`)
  - `type` (`IntegrationType`, required)
  - `typeCategory` (`TypeCategory`)
  - `uniqueIdentifier` (string): Unique identifier of the integration
- `ExternalProjectInput` (object)
  - `branchName` (string, required): Name of the branch
  - `externalBranchName` (string, required): Name of the external branch
  - `externalId` (string, required): External ID
  - `externalProjectId` (string, required): External project ID
  - `repoId` (string, required): Repository ID
- `IntegrationDomain` (object): Domain configuration specifying the hostname and protocol for the data source instance
  - Domain configuration specifying the hostname and protocol for the data source instance
  - `hostname` (string, required): Hostname or domain name of the external data source.
  - `protocol` (`IntegrationProtocol`, required)
- `IntegrationProtocol` (string, enum: http, https): Communication protocol used to connect to the data source.
  - (string, enum: http, https): Communication protocol used to connect to the data source.
- `IntegrationStatus` (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
  - (string, enum: COMPLETED, CONNECTED, DESTROYING, DISABLED, ERROR, PENDING, TEMPORARY, TRANSPORTER_CONNECTION_DISABLED, WARNING): Current connection status of the data source instance. - `COMPLETED` — The data source instance setup is complete and operational. - `CONNECTED` — The data source instance is actively connected. - `DESTROYING` — The data source instance is being removed. - `DISABLED` — The data source instance is disabled and not actively scanning. - `ERROR` — The data source instance encountered an error and requires attention. - `PENDING` — The data source instance is being set up and is not yet active. - `TEMPORARY` — The data source instance is in a temporary state during configuration. - `TRANSPORTER_CONNECTION_DISABLED` — The transporter connection for this data source instance is disabled. - `WARNING` — The data source instance is operational but has warnings that may require attention.
- `IntegrationStatusDetails` (object): Detailed status information for a specific component of the data source instance.
  - Detailed status information for a specific component of the data source instance.
  - `error` (string): Error code or identifier if the component is in an error state.
  - `message` (string): Human-readable message providing additional context about the status.
  - `status` (`StatusValue`, required)
  - `timestamp` (string): ISO 8601 timestamp indicating when the status was last evaluated.
- `IntegrationType` (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
  - (string, enum: COLLECTOR): Type of the data source instance, indicating the external system it connects to.
- `Record_string.unknown_` (object): A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
  - (object): A flexible key-value map for specifying additional properties. Keys are strings and values can be of any type.
- `SelectionType` (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
  - (string, enum: CURRENT_STATE, CURRENT_STATE_AND_FUTURE, CURRENT_STATE_PENDING, MANUAL_SELECTION): Defines how repositories are selected for scanning within a data source instance.
- `StatusValue` (string, enum: INVALID, VALID)
  - (string, enum: INVALID, VALID)
- `Transporter` (object): Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - Transporter configuration for establishing secure communication between an on-premises or private data source and Cortex.
  - `brokerDeviceId` (string, required): Unique identifier of the broker device used for the transporter connection.
  - `connectionName` (string, required): Name of the transporter connection.
- `TypeCategory` (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
  - (string, enum: DEFAULT, EXTERNAL_VENDOR_INTEGRATIONS): Category classification of the data source instance type. - `DEFAULT` — Standard data source instances such as VCS, CI/CD, and CLI integrations. - `EXTERNAL_VENDOR_INTEGRATIONS` — Third-party external vendor integrations.
- `scanType` (object): Configuration for a specific scan type within a data source instance.
  - Configuration for a specific scan type within a data source instance.
  - `isEnabled` (boolean, required): Indicates whether this scan type is enabled for the data source instance.

## Delete an AppSec Data Source

[only XSIAM]

> Delete the specified data source instance from your Cortex environment.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Delete the specified data source instance from your Cortex environment.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Delete the specified data source instance from your Cortex environment.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Data Sources`

**DELETE** `/public_api/appsec/v1/data_source_instances/{id}` (DeleteDataSourceInstance)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Path parameters: `id` (string, required): Unique ID of the data source instance to delete.
Responses:
- 204: No content

## 3rd Party AppSec Collector

[only XSIAM]

> Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector.\
> \
> The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies.\
> \
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.\
> \
> \### Prerequisites\
> 1\. \*\*Permissions\*\*: The following Cortex Cloud user roles or RBAC permissions are required:\
>     \- \*\*User roles:\*\*\
>         \- Cortex Cloud Instance Administrator\
>         \- AppSec Administrator\
>     \- \*\*RBAC:\*\*\
>         \- \*\*View/Edit\*\* permissions for \*\*Data Sources\*\* configurations are required when not using a dedicated user role.\
> 2\. \*\*Repository Identification\*\*: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters:\
>     \- \`repository\_id\`— The repository asset ID. This is the \`id\` field (SHA-256 hash format) returned by the \[Get repositories]\(https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint.\
>     \- \`repository\_url\` — The repository URL (for example, \`https://github.com/owner/repo\`).\
>     \-  Either \`repository\_id\` or \`repository\_url\` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error.\
> 3\. \*\*SARIF specifications:\*\* The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. \
> \
> Field | Required | Description\
> \---------|----------|---------\
>  \`version\` | Yes | Must be "2.1.0"\
>  \`tool.driver.name\` | Yes | Analysis tool name\
>  \`driver.rules\` or \`extensions\[].rules\` | Yes | At least one rule definition\
>  \`results\[].ruleId\`| Yes | Must match a defined rule \`id\`\
>  \`results\[].message.text\`| Yes | Finding description\
>  \`results\[].locations\[].physicalLocation.artifactLocation.uri\`| Yes | File path\
>  \`results\[].locations\[].physicalLocation.region.startLine\` | Yes | Line number\
>  \`results\[].level\`| Yes | \`error\` \\| \`warning\` \\| \`note\` \\| \`none\`. Defaults to \`High\`\
> \
> \
> \
> \### Limitations\
> \- \*\*Maximum file size\*\*: \*\*10 MB\*\* per request.\
> \- \*\*SARIF version\*\*: Only SARIF \*\*v2.1.0\*\* is supported. Files with invalid formats or schema will return a 400 error.

[/only]

[only XDR]

> Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector.\
> \
> The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies.\
> \
> \
> \> #### Required license:\
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.\
> \
> \### Prerequisites\
> 1\. \*\*Permissions\*\*: The following Cortex Cloud user roles or RBAC permissions are required:\
>     \- \*\*User roles:\*\*\
>         \- Cortex Cloud Instance Administrator\
>         \- AppSec Administrator\
>     \- \*\*RBAC:\*\*\
>         \- \*\*View/Edit\*\* permissions for \*\*Data Sources\*\* configurations are required when not using a dedicated user role.\
> 2\. \*\*Repository Identification\*\*: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters:\
>     \- \`repository\_id\`— The repository asset ID. This is the \`id\` field (SHA-256 hash format) returned by the \[Get repositories]\(https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint.\
>     \- \`repository\_url\` — The repository URL (for example, \`https://github.com/owner/repo\`).\
>     \-  Either \`repository\_id\` or \`repository\_url\` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error.\
> 3\. \*\*SARIF specifications:\*\* The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. \
> \
> Field | Required | Description\
> \---------|----------|---------\
>  \`version\` | Yes | Must be "2.1.0"\
>  \`tool.driver.name\` | Yes | Analysis tool name\
>  \`driver.rules\` or \`extensions\[].rules\` | Yes | At least one rule definition\
>  \`results\[].ruleId\`| Yes | Must match a defined rule \`id\`\
>  \`results\[].message.text\`| Yes | Finding description\
>  \`results\[].locations\[].physicalLocation.artifactLocation.uri\`| Yes | File path\
>  \`results\[].locations\[].physicalLocation.region.startLine\` | Yes | Line number\
>  \`results\[].level\`| Yes | \`error\` \\| \`warning\` \\| \`note\` \\| \`none\`. Defaults to \`High\`\
> \
> \
> \
> \### Limitations\
> \- \*\*Maximum file size\*\*: \*\*10 MB\*\* per request.\
> \- \*\*SARIF version\*\*: Only SARIF \*\*v2.1.0\*\* is supported. Files with invalid formats or schema will return a 400 error.

[/only]

[only CLOUD]

> Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector.\
> \
> The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies.\
> \
> \
> \> #### Required license:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.\
> \
> \### Prerequisites\
> 1\. \*\*Permissions\*\*: The following Cortex Cloud user roles or RBAC permissions are required:\
>     \- \*\*User roles:\*\*\
>         \- Cortex Cloud Instance Administrator\
>         \- AppSec Administrator\
>     \- \*\*RBAC:\*\*\
>         \- \*\*View/Edit\*\* permissions for \*\*Data Sources\*\* configurations are required when not using a dedicated user role.\
> 2\. \*\*Repository Identification\*\*: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters:\
>     \- \`repository\_id\`— The repository asset ID. This is the \`id\` field (SHA-256 hash format) returned by the \[Get repositories]\(https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint.\
>     \- \`repository\_url\` — The repository URL (for example, \`https://github.com/owner/repo\`).\
>     \-  Either \`repository\_id\` or \`repository\_url\` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error.\
> 3\. \*\*SARIF specifications:\*\* The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. \
> \
> Field | Required | Description\
> \---------|----------|---------\
>  \`version\` | Yes | Must be "2.1.0"\
>  \`tool.driver.name\` | Yes | Analysis tool name\
>  \`driver.rules\` or \`extensions\[].rules\` | Yes | At least one rule definition\
>  \`results\[].ruleId\`| Yes | Must match a defined rule \`id\`\
>  \`results\[].message.text\`| Yes | Finding description\
>  \`results\[].locations\[].physicalLocation.artifactLocation.uri\`| Yes | File path\
>  \`results\[].locations\[].physicalLocation.region.startLine\` | Yes | Line number\
>  \`results\[].level\`| Yes | \`error\` \\| \`warning\` \\| \`note\` \\| \`none\`. Defaults to \`High\`\
> \
> \
> \
> \### Limitations\
> \- \*\*Maximum file size\*\*: \*\*10 MB\*\* per request.\
> \- \*\*SARIF version\*\*: Only SARIF \*\*v2.1.0\*\* is supported. Files with invalid formats or schema will return a 400 error.

[/only]

Server: `https://api-yourfqdn`

Tag `Data Sources`

[only XSIAM]

**POST** `/public_api/appsec/v1/collectors/{collectorId}` (uploadSarifFindings)
Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector. The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies. > #### Required license: > > Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus. ### Prerequisites 1. **Permissions**: The following Cortex Cloud user roles or RBAC permissions are required: - **User roles:** - Cortex Cloud Instance Administrator - AppSec Administrator - **RBAC:** - **View/Edit** permissions for **Data Sources** configurations are required when not using a dedicated user role. 2. **Repository Identification**: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters: - `repository_id`— The repository asset ID. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. - `repository_url` — The repository URL (for example, `https://github.com/owner/repo`). - Either `repository_id` or `repository_url` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error. 3. **SARIF specifications:** The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. Field | Required | Description ---------|----------|--------- `version` | Yes | Must be "2.1.0" `tool.driver.name` | Yes | Analysis tool name `driver.rules` or `extensions[].rules` | Yes | At least one rule definition `results[].ruleId`| Yes | Must match a defined rule `id` `results[].message.text`| Yes | Finding description `results[].locations[].physicalLocation.artifactLocation.uri`| Yes | File path `results[].locations[].physicalLocation.region.startLine` | Yes | Line number `results[].level`| Yes | `error` \| `warning` \| `note` \| `none`. Defaults to `High` ### Limitations - **Maximum file size**: **10 MB** per request. - **SARIF version**: Only SARIF **v2.1.0** is supported. Files with invalid formats or schema will return a 400 error.
Query parameters: `repository_id` (string, required): The asset ID of the target repository. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/1ZrobAtcwfCDWAJAWeuj/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. At least one of repository_url or repository_id must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.; `repository_url` (string, required): The URL of the target repository. At least one of `repository_url` or `repository_id` must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.; `branch` (string): Optional. Branch name to associate findings with. Defaults to the repository's default branch when omitted.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): A SARIF v2.1.0 document that contains SAST scan results. The file must strictly adhere to the SARIF v2.1.0 specification. The maximum file size is 10 MB. For an example, see **Request sample**.:
Responses:
- 201: Returned when the SARIF file is accepted and the ingestion process has started.
  - `message` (string): Human-readable result message including the number of findings to be ingested.
  - `status` (string, enum: INGESTED, PARTIALLY_VALID): Ingestion status.
- 400: Bad Request
  - Error response for validation failures or bad requests.
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable error message.
  - `status` (string): Status of the request (for example, `INVALID`, `INGESTED_FAILED`).
- 403: Forbidden The API key lacks required permissions. Required role: Instance Admin, AppSec Admin, or Data Sources edit permission.
  - `reply` (object)
    - `err_code` (integer): Error code identifying the type of error.
    - `err_extra` (string)
    - `err_msg` (string): Human-readable error message.
- 404: Not Found
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable error message.
- 503: Service Unavailable. Returned when the collector is disabled.

[/only]

[only XDR]

**POST** `/public_api/appsec/v1/collectors/{collectorId}` (uploadSarifFindings)
Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector. The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies. > #### Required license: > > Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on. ### Prerequisites 1. **Permissions**: The following Cortex Cloud user roles or RBAC permissions are required: - **User roles:** - Cortex Cloud Instance Administrator - AppSec Administrator - **RBAC:** - **View/Edit** permissions for **Data Sources** configurations are required when not using a dedicated user role. 2. **Repository Identification**: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters: - `repository_id`— The repository asset ID. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. - `repository_url` — The repository URL (for example, `https://github.com/owner/repo`). - Either `repository_id` or `repository_url` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error. 3. **SARIF specifications:** The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. Field | Required | Description ---------|----------|--------- `version` | Yes | Must be "2.1.0" `tool.driver.name` | Yes | Analysis tool name `driver.rules` or `extensions[].rules` | Yes | At least one rule definition `results[].ruleId`| Yes | Must match a defined rule `id` `results[].message.text`| Yes | Finding description `results[].locations[].physicalLocation.artifactLocation.uri`| Yes | File path `results[].locations[].physicalLocation.region.startLine` | Yes | Line number `results[].level`| Yes | `error` \| `warning` \| `note` \| `none`. Defaults to `High` ### Limitations - **Maximum file size**: **10 MB** per request. - **SARIF version**: Only SARIF **v2.1.0** is supported. Files with invalid formats or schema will return a 400 error.
Query parameters: `repository_id` (string, required): The asset ID of the target repository. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/FK89utN7l3ilSek2DmU5/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. At least one of repository_url or repository_id must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.; `repository_url` (string, required): The URL of the target repository. At least one of `repository_url` or `repository_id` must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.; `branch` (string): Optional. Branch name to associate findings with. Defaults to the repository's default branch when omitted.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): A SARIF v2.1.0 document that contains SAST scan results. The file must strictly adhere to the SARIF v2.1.0 specification. The maximum file size is 10 MB. For an example, see **Request sample**.:
Responses:
- 201: Returned when the SARIF file is accepted and the ingestion process has started.
  - `message` (string): Human-readable result message including the number of findings to be ingested.
  - `status` (string, enum: INGESTED, PARTIALLY_VALID): Ingestion status.
- 400: Bad Request
  - Error response for validation failures or bad requests.
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable error message.
  - `status` (string): Status of the request (for example, `INVALID`, `INGESTED_FAILED`).
- 403: Forbidden The API key lacks required permissions. Required role: Instance Admin, AppSec Admin, or Data Sources edit permission.
  - `reply` (object)
    - `err_code` (integer): Error code identifying the type of error.
    - `err_extra` (string)
    - `err_msg` (string): Human-readable error message.
- 404: Not Found
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable error message.
- 503: Service Unavailable. Returned when the collector is disabled.

[/only]

[only CLOUD]

**POST** `/public_api/appsec/v1/collectors/{collectorId}` (uploadSarifFindings)
Upload SAST findings from third-party security tools to Cortex Cloud Application Security using the Collector API. This endpoint is used specifically for ingesting scan results, not for creating or configuring a generic collector. The Collector API accepts scan results in SARIF v2.1.0 format. Once uploaded, the SARIF file is parsed to create code findings. These findings can then be elevated to issues, either manually or automatically, depending on your configured policies. > #### Required license: > > Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on. ### Prerequisites 1. **Permissions**: The following Cortex Cloud user roles or RBAC permissions are required: - **User roles:** - Cortex Cloud Instance Administrator - AppSec Administrator - **RBAC:** - **View/Edit** permissions for **Data Sources** configurations are required when not using a dedicated user role. 2. **Repository Identification**: The repository must already be onboarded in Cortex Cloud before SARIF findings for that repository can be uploaded. To identify the target repository, you must provide at least one of the following query parameters: - `repository_id`— The repository asset ID. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. - `repository_url` — The repository URL (for example, `https://github.com/owner/repo`). - Either `repository_id` or `repository_url` must be provided. Both can be provided simultaneously. If neither is provided, the request returns a 400 error. 3. **SARIF specifications:** The following table outlines the mandatory and optional JSON fields required to successfully validate and ingest SAST findings. Field | Required | Description ---------|----------|--------- `version` | Yes | Must be "2.1.0" `tool.driver.name` | Yes | Analysis tool name `driver.rules` or `extensions[].rules` | Yes | At least one rule definition `results[].ruleId`| Yes | Must match a defined rule `id` `results[].message.text`| Yes | Finding description `results[].locations[].physicalLocation.artifactLocation.uri`| Yes | File path `results[].locations[].physicalLocation.region.startLine` | Yes | Line number `results[].level`| Yes | `error` \| `warning` \| `note` \| `none`. Defaults to `High` ### Limitations - **Maximum file size**: **10 MB** per request. - **SARIF version**: Only SARIF **v2.1.0** is supported. Files with invalid formats or schema will return a 400 error.
Query parameters: `repository_id` (string, required): The asset ID of the target repository. This is the `id` field (SHA-256 hash format) returned by the [Get repositories](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/repositories#GetRepositoryAssets) endpoint. At least one of repository_url or repository_id must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.; `repository_url` (string, required): The URL of the target repository. At least one of `repository_url` or `repository_id` must be provided. Both may be included. If neither is supplied, the request returns a 400 Bad Request.; `branch` (string): Optional. Branch name to associate findings with. Defaults to the repository's default branch when omitted.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required): A SARIF v2.1.0 document that contains SAST scan results. The file must strictly adhere to the SARIF v2.1.0 specification. The maximum file size is 10 MB. For an example, see **Request sample**.:
Responses:
- 201: Returned when the SARIF file is accepted and the ingestion process has started.
  - `message` (string): Human-readable result message including the number of findings to be ingested.
  - `status` (string, enum: INGESTED, PARTIALLY_VALID): Ingestion status.
- 400: Bad Request
  - Error response for validation failures or bad requests.
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable error message.
  - `status` (string): Status of the request (for example, `INVALID`, `INGESTED_FAILED`).
- 403: Forbidden The API key lacks required permissions. Required role: Instance Admin, AppSec Admin, or Data Sources edit permission.
  - `reply` (object)
    - `err_code` (integer): Error code identifying the type of error.
    - `err_extra` (string)
    - `err_msg` (string): Human-readable error message.
- 404: Not Found
  - `errorCode` (string): Error code identifying the type of error.
  - `message` (string): Human-readable error message.
- 503: Service Unavailable. Returned when the collector is disabled.

[/only]
