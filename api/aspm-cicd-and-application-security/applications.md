# Applications
Applies to: XSIAM
Other versions: CLOUD `applications~cloud.md`; XDR `applications~xdr.md`
src: xsiam-api/aspm-cicd-and-application-security/applications

APIs for managing applications

## Get an application configuration

> Retrieves the application configuration settings.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application/configuration` (GetApplicationSettingsConfiguration)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `ApplicationConfigurationSettings`

Schemas:
- `ApplicationConfigurationSettings` (object)
  - `areSbomIssuesConsideredNew` (boolean): Indicates if findings from Software Bill of Materials (SBOM) scans are treated as brand-new issues for tracking and compliance purposes.
  - `keepApplicationRefresh` (boolean): Indicates if the system is configured to automatically and periodically refresh the application's metadata and asset data.
  - `sla` (object): Contains the Service Level Agreement (SLA) configurations, defining the resolution timeframes for various severity levels.
    - `CRITICAL` (object): Defines the SLA target days for issues classified as CRITICAL severity.
      - `targetDays` (integer): The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
    - `HIGH` (object): Defines the SLA target days for issues classified as HIGH severity.
      - `targetDays` (integer): The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
    - `LOW` (object): Defines the SLA target days for issues classified as LOW severity.
      - `targetDays` (integer): The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
    - `MEDIUM` (object): Defines the SLA target days for issues classified as MEDIUM severity.
      - `targetDays` (integer): The number of calendar days set as the target for resolving issues of this specific severity level. A value of **0** indicates the SLA is waived or not enforced.
    - `approaching` (object): Defines the early warning threshold that triggers notifications before an SLA is officially breached.
      - `targetDays` (integer): The number of calendar days set as the target for defining the 'approaching' window.

## Get applications

> Retrieves a list of all application assets using pagination.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application` (GetApplications)
Query parameters: `page` (number double): Page number of the results to retrieve for pagination.; `pageSize` (number double): Number of records returned per page.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `BasicPaginatedResponse_ExtendedFields-Array_`

Schemas:
- `BasicPaginatedResponse_ExtendedFields-Array_` (object)
  - `data` (array of `ExtendedFields`, required)
  - `hasNext` (boolean, required): Indicates whether additional results are available beyond the current page.
- `ApplicationAssetSelection` (object): Define the logic for how specific technical assets must be linked to this application.
  - Define the logic for how specific technical assets must be linked to this application.
  - `assetIds` (array of string): A list of unique identifiers representing the assets to be included.
  - `filter` (`ApplicationAssetSelectionFilter`)
  - `section` (`ApplicationBuilderStartSection`, required)
  - `selectionType` (`ApplicationAssetSelectionType`, required)
- `ApplicationAssetSelectionFilter` (): Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
  - anyOf:
    - `ManualAndRunCriteriaApplicationAssetSelectionFilter`
    - `ApplicationAssetSelectionFilterValues`
    - (string)
  - (): Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
- `ApplicationAssetSelectionFilterValues` (object): Defines the set of values used to evaluate the asset selection filter.
  - Defines the set of values used to evaluate the asset selection filter.
  - `filterType` (`FilterType`)
  - `values` (object, required): Container for filter values used to match application assets.
    - `orgUnifyFilter` (object): Defines unification rules applied at the organization level.
      - `name` (string, required): Name of the organization used for asset unification.
      - `providers` (`Provider`, required)
    - `orgUrl` (string): Organization URL used to filter assets belonging to a specific organization.
    - `projectUnifyFilter` (object): Defines unification rules applied at the project level.
      - `name` (string, required): Name of the project used for asset unification.
      - `providers` (`Provider`, required)
    - `projectUrl` (string): Project URL used to filter assets belonging to a specific project.
    - `repositoryId` (string): Unique identifier of the repository used to filter assets.
    - `repositoryUnifyFilter` (object): Defines unification rules applied at the repository level.
      - `name` (string, required): Name of the repository used for asset unification.
      - `providers` (`Provider`, required)
- `ApplicationAssetSelectionType` (string, enum: filter, assetIds): Method to select application assets.
  - (string, enum: filter, assetIds): Method to select application assets.
- `ApplicationBuilderStartSection` (string, enum: code, run): Identifies the functional section to which the asset selection applies.
  - (string, enum: code, run): Identifies the functional section to which the asset selection applies.
- `ApplicationEnrichStatus` (string, enum: IN_PROGRESS, NOT_IN_PROGRESS): Indicates whether asset enrichment is currently in progress.
  - (string, enum: IN_PROGRESS, NOT_IN_PROGRESS): Indicates whether asset enrichment is currently in progress.
- `ApplicationExposure` (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
  - (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
- `ApplicationStatus` (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
  - (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
- `ApplicationType` (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
  - (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
- `BuildProvider` (string, enum: CIRCLE_CI, JENKINS, GITLAB_CI, AZURE_PIPELINES, GITHUB_ACTIONS): Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
  - (string, enum: CIRCLE_CI, JENKINS, GITLAB_CI, AZURE_PIPELINES, GITHUB_ACTIONS): Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
- `BusinessCriticality` (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
  - (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
- `CodeFilterType` (string, enum: REPOSITORY, ORGANIZATION, CODE): Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
  - (string, enum: REPOSITORY, ORGANIZATION, CODE): Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
- `CodeProvider` (string, enum: GITLAB, GITHUB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT): Source code management (SCM) or code hosting provider. **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
  - (string, enum: GITLAB, GITHUB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT): Source code management (SCM) or code hosting provider. **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
- `Compliance` (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
  - (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
- `CreationType` (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
  - (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
- `DataClassification` (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
  - (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
- `DataGovernance` (string, enum: PII, PCI, Financial, PHI, Sensitive): Type of data governance applied to the asset.
  - (string, enum: PII, PCI, Financial, PHI, Sensitive): Type of data governance applied to the asset.
- `DeployProvider` (string, enum: ACR, ECR, GAR, JFrog, Docker): Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
  - (string, enum: ACR, ECR, GAR, JFrog, Docker): Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
- `DeploymentType` (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
  - (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
- `Exposures` (string, enum: DeployedToProduction, SensitiveData, ExternalAccessible): Represents the risks the system identifies on assets.
  - (string, enum: DeployedToProduction, SensitiveData, ExternalAccessible): Represents the risks the system identifies on assets.
- `ExtendedFields` (object): Exposure attributes associated with the asset.
  - Exposure attributes associated with the asset.
  - `applicationExposure` (`ApplicationExposure`)
  - `assetsCount` (number double): Total number of assets included in the response.
  - `businessCriticality` (`BusinessCriticality`)
  - `businessOwner` (array of string): Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
  - `businessUnit` (string): Business unit responsible for the asset.
  - `category` (string, enum: Business Application): The category of the asset.
  - `compliance` (`Compliance`)
  - `config` (object): Configuration settings associated with the application.
    - `assetSelection` (`ApplicationAssetSelection`)
    - `exposedToInternetOverride` (boolean): Allows to manually override the application's internet exposure status. When set to `true`, the Business Application is explicitly marked as external or internet-facing, overriding automated detection.
    - `lastRefreshDate` (string date-time): Date and time when the application data was last refreshed.
    - `unifyAcrossProviders` (boolean): Controls whether matching applications are deduplicated and consolidated across different providers. * When `true`, matching assets or projects originating from different providers (for example, matching repository or project names found in both GitHub and GitLab, or infrastructure resources across AWS and Azure) that share identical identifiers at the chosen grouping level are merged into a single multi-provider Business Application. * When `false`, separate Business Applications are created for each distinct provider even if they share the same project or repository name. **Note:** Enabling `unifyAcrossProviders` automatically enforces and locks `unifyWithinProvider` to `true`, as merging across providers requires unification within each individual provider first.
    - `unifyWithinProvider` (boolean): Controls whether matching applications are deduplicated and consolidated within the same provider. When `true`: **Code Criteria**: Repositories or projects within the same VCS provider (for example, within GitLab or within GitHub) that share identical names at the selected group-by level (such as repository, project/subgroup, or organization) are consolidated into a single Business Application rather than generating individual applications for each match. **Cloud Criteria**: Matching assets across multiple cloud accounts belonging to the same cloud provider (for example, across multiple AWS accounts within an organization) are unified into a single application instead of partitioning applications strictly by cloud account boundary.
  - `coverage` (number double): Security coverage percentage across the application assets.
  - `creationType` (`CreationType`)
  - `criteria` (array of string): Identifiers of the criteria that associate assets with the application.
  - `criteriaId` (string): A unique identifier of the criteria.
  - `criteriaName` (string): Name of the criteria.
  - `dataClassification` (`DataClassification`)
  - `dataGovernance` (`DataGovernance`)
  - `deletedAt` (string date-time): Date and time when the configuration was deleted.
  - `deploymentType` (array of `DeploymentType`)
  - `description` (string): Description providing additional details about the asset.
  - `devopsItOwners` (array of string): Identifies the DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
  - `enrichStatus` (`ApplicationEnrichStatus`)
  - `exposures` (array of `Exposures`)
  - `hasManualOverrides` (boolean): Indicates whether assets were manually added to or removed from the application.
  - `id` (string): Unique identifier of the resource.
  - `name` (string): Name of the application asset.
  - `notificationLink` (string): Specifies the external notification channel for the application, such as a Slack or Microsoft Teams channel.
  - `risk` (number double): Calculated risk score associated with the criteria or asset.
  - `securityChampionOwners` (array of string): Identifies the security champion(s) responsible for the application. Each value is a user email address or team identifier.
  - `status` (`ApplicationStatus`)
  - `strongId` (string): Globally unique, immutable identifier for the resource.
  - `ticketingLink` (string): Specifies the external ticketing or project management link for the application, such as a Jira project.
  - `type` (array of `ApplicationType`)
  - `updatedAt` (string date-time): Date and time when the configuration was last updated.
  - `vpEngOwners` (array of string): Identifies the Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
- `FilterType` (): The asset attribute used to filter assets from the selected provider.
  - anyOf:
    - `CodeFilterType`
    - `RunFilterType`
  - (): The asset attribute used to filter assets from the selected provider.
- `ManualAndRunCriteriaApplicationAssetSelectionFilter` (object)
  - `accountId` (string)
  - `filterType` (`FilterType`, required)
  - `provider` (`Provider`)
  - `values` (array of string, required): If the filterType is `REPOSITORY`, enter the repository ID as the value. If the filterType is `ORGANIZATION`, enter the organization URL of the provider.
- `Provider` ()
  - anyOf:
    - `BuildProvider`
    - `CodeProvider`
    - `RunProvider`
    - `DeployProvider`
- `RunFilterType` (string, enum: K8S_NAMESPACE, K8S_CLUSTER, ORGANIZATION, RESOURCE_TAG, VPC, ACCOUNT) Run Type Filter.: Specifies the available values for the run type filter. Allowed values: `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
  - (string, enum: K8S_NAMESPACE, K8S_CLUSTER, ORGANIZATION, RESOURCE_TAG, VPC, ACCOUNT): Specifies the available values for the run type filter. Allowed values: `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
- `RunProvider` (string, enum: GCP, AWS, AZURE): Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`
  - (string, enum: GCP, AWS, AZURE): Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`

## Create an application

> Creates a new application asset based on the provided details, such as name, criticality, and asset selection.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**POST** `/public_api/appsec/v1/application` (CreateApplication)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CreateApplicationRequest`
Responses:
- 200: Ok
  - `CrudResponse`
- 404: Not Found
  - `errorCode` (string): Displays the error code.
  - `message` (string): Displays the error message.
- 409: Conflict. Occurs when an application with the specified name already exists. **Resolution** Provide a unique name for the application.
  - `errorCode` (string): Displays the error code.
  - `message` (string): Displays the error message.
- 500: Internal Server Error. Occurs when the server encounters an unexpected condition that prevents it from fulfilling the request. **Resolution** This is a server-side issue. No action is required from you. If the problem persists, try again later.
  - `errorCode` (string, default `InternalServerError`)
  - `message` (string, default `Internal Server Error`)

Schemas:
- `CreateApplicationRequest` (object)
  - `applicationExposure` (`ApplicationExposure`)
  - `assetSelection` (`ApplicationAssetSelection`, required)
  - `businessCriticality` (`BusinessCriticality`)
  - `businessOwner` (array of string): Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
  - `businessUnit` (string): Business unit responsible for the asset.
  - `category` (`Category`)
  - `compliance` (array of `Compliance`)
  - `creationType` (`CreationType`, required)
  - `dataClassification` (`DataClassification`)
  - `deploymentType` (array of `DeploymentType`)
  - `description` (string): Description providing additional details about the application.
  - `devopsItOwners` (array of string): DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
  - `name` (string, required): Name of the Business Application.
  - `notificationLink` (string): External link to the application's notification channel, such as a Slack or Microsoft Teams channel.
  - `securityChampionOwners` (array of string): Security champion(s) responsible for the application. Each value is a user email address or team identifier.
  - `status` (`ApplicationStatus`)
  - `tags` (object): Free-form key/value labels. Maximum of 7 tags per application.
  - `ticketingLink` (string): External ticketing or project management link for the application, such as a Jira project.
  - `type` (array of `ApplicationType`)
  - `vpEngOwners` (array of string): Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
- `CrudResponse` (object)
  - `applicationId` (string): Displays the Asset ID of the application.
  - `errorMessage` (string): Human-readable error detail. Present only when the operation did not succeed.
  - `status` (boolean, default `true`): Displays the status of the application. `status: true` indicates that the update was successful. `status: false` indicates that the request was a no-op because no updatable fields were supplied.
- `ApplicationAssetSelection` (object): Define the logic for how specific technical assets must be linked to this application.
  - Define the logic for how specific technical assets must be linked to this application.
  - `assetIds` (array of string): A list of unique identifiers representing the assets to be included.
  - `filter` (`ApplicationAssetSelectionFilter`)
  - `section` (`ApplicationBuilderStartSection`, required)
  - `selectionType` (`ApplicationAssetSelectionType`, required)
- `ApplicationAssetSelectionFilter` (): Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
  - anyOf:
    - `ManualAndRunCriteriaApplicationAssetSelectionFilter`
    - `ApplicationAssetSelectionFilterValues`
    - (string)
  - (): Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
- `ApplicationAssetSelectionFilterValues` (object): Defines the set of values used to evaluate the asset selection filter.
  - Defines the set of values used to evaluate the asset selection filter.
  - `filterType` (`FilterType`)
  - `values` (object, required): Container for filter values used to match application assets.
    - `orgUnifyFilter` (object): Defines unification rules applied at the organization level.
      - `name` (string, required): Name of the organization used for asset unification.
      - `providers` (`Provider`, required)
    - `orgUrl` (string): Organization URL used to filter assets belonging to a specific organization.
    - `projectUnifyFilter` (object): Defines unification rules applied at the project level.
      - `name` (string, required): Name of the project used for asset unification.
      - `providers` (`Provider`, required)
    - `projectUrl` (string): Project URL used to filter assets belonging to a specific project.
    - `repositoryId` (string): Unique identifier of the repository used to filter assets.
    - `repositoryUnifyFilter` (object): Defines unification rules applied at the repository level.
      - `name` (string, required): Name of the repository used for asset unification.
      - `providers` (`Provider`, required)
- `ApplicationAssetSelectionType` (string, enum: filter, assetIds): Method to select application assets.
  - (string, enum: filter, assetIds): Method to select application assets.
- `ApplicationBuilderStartSection` (string, enum: code, run): Identifies the functional section to which the asset selection applies.
  - (string, enum: code, run): Identifies the functional section to which the asset selection applies.
- `ApplicationExposure` (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
  - (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
- `ApplicationStatus` (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
  - (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
- `ApplicationType` (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
  - (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
- `BuildProvider` (string, enum: CIRCLE_CI, JENKINS, GITLAB_CI, AZURE_PIPELINES, GITHUB_ACTIONS): Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
  - (string, enum: CIRCLE_CI, JENKINS, GITLAB_CI, AZURE_PIPELINES, GITHUB_ACTIONS): Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
- `BusinessCriticality` (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
  - (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
- `Category` (string, enum: Business Application)
  - (string, enum: Business Application)
- `CodeFilterType` (string, enum: REPOSITORY, ORGANIZATION, CODE): Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
  - (string, enum: REPOSITORY, ORGANIZATION, CODE): Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
- `CodeProvider` (string, enum: GITLAB, GITHUB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT): Source code management (SCM) or code hosting provider. **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
  - (string, enum: GITLAB, GITHUB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT): Source code management (SCM) or code hosting provider. **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
- `Compliance` (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
  - (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
- `CreationType` (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
  - (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
- `DataClassification` (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
  - (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
- `DeployProvider` (string, enum: ACR, ECR, GAR, JFrog, Docker): Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
  - (string, enum: ACR, ECR, GAR, JFrog, Docker): Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
- `DeploymentType` (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
  - (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
- `FilterType` (): The asset attribute used to filter assets from the selected provider.
  - anyOf:
    - `CodeFilterType`
    - `RunFilterType`
  - (): The asset attribute used to filter assets from the selected provider.
- `ManualAndRunCriteriaApplicationAssetSelectionFilter` (object)
  - `accountId` (string)
  - `filterType` (`FilterType`, required)
  - `provider` (`Provider`)
  - `values` (array of string, required): If the filterType is `REPOSITORY`, enter the repository ID as the value. If the filterType is `ORGANIZATION`, enter the organization URL of the provider.
- `Provider` ()
  - anyOf:
    - `BuildProvider`
    - `CodeProvider`
    - `RunProvider`
    - `DeployProvider`
- `RunFilterType` (string, enum: K8S_NAMESPACE, K8S_CLUSTER, ORGANIZATION, RESOURCE_TAG, VPC, ACCOUNT) Run Type Filter.: Specifies the available values for the run type filter. Allowed values: `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
  - (string, enum: K8S_NAMESPACE, K8S_CLUSTER, ORGANIZATION, RESOURCE_TAG, VPC, ACCOUNT): Specifies the available values for the run type filter. Allowed values: `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
- `RunProvider` (string, enum: GCP, AWS, AZURE): Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`
  - (string, enum: GCP, AWS, AZURE): Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`

## Get an application

> Retrieves the metadata for a specific Business Application asset using its unique ID.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application/{applicationId}` (GetApplication)
Path parameters: `applicationId` (string, required): Unique ID of the Application
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `GetApplicationResponse`

Schemas:
- `GetApplicationResponse` (): Full application metadata (ExtendedFields) plus the resolved assetSelectionValues.
  - allOf:
    - `ExtendedFields`
    - `assetSelectionValues` (`AssetSelectionValues`)
  - (): Full application metadata (ExtendedFields) plus the resolved assetSelectionValues.
- `ApplicationAssetSelection` (object): Define the logic for how specific technical assets must be linked to this application.
  - Define the logic for how specific technical assets must be linked to this application.
  - `assetIds` (array of string): A list of unique identifiers representing the assets to be included.
  - `filter` (`ApplicationAssetSelectionFilter`)
  - `section` (`ApplicationBuilderStartSection`, required)
  - `selectionType` (`ApplicationAssetSelectionType`, required)
- `ApplicationAssetSelectionFilter` (): Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
  - anyOf:
    - `ManualAndRunCriteriaApplicationAssetSelectionFilter`
    - `ApplicationAssetSelectionFilterValues`
    - (string)
  - (): Defines filter criteria to dynamically select application assets. This field supports one of the supported application asset selection filter types.
- `ApplicationAssetSelectionFilterValues` (object): Defines the set of values used to evaluate the asset selection filter.
  - Defines the set of values used to evaluate the asset selection filter.
  - `filterType` (`FilterType`)
  - `values` (object, required): Container for filter values used to match application assets.
    - `orgUnifyFilter` (object): Defines unification rules applied at the organization level.
      - `name` (string, required): Name of the organization used for asset unification.
      - `providers` (`Provider`, required)
    - `orgUrl` (string): Organization URL used to filter assets belonging to a specific organization.
    - `projectUnifyFilter` (object): Defines unification rules applied at the project level.
      - `name` (string, required): Name of the project used for asset unification.
      - `providers` (`Provider`, required)
    - `projectUrl` (string): Project URL used to filter assets belonging to a specific project.
    - `repositoryId` (string): Unique identifier of the repository used to filter assets.
    - `repositoryUnifyFilter` (object): Defines unification rules applied at the repository level.
      - `name` (string, required): Name of the repository used for asset unification.
      - `providers` (`Provider`, required)
- `ApplicationAssetSelectionType` (string, enum: filter, assetIds): Method to select application assets.
  - (string, enum: filter, assetIds): Method to select application assets.
- `ApplicationBuilderStartSection` (string, enum: code, run): Identifies the functional section to which the asset selection applies.
  - (string, enum: code, run): Identifies the functional section to which the asset selection applies.
- `ApplicationEnrichStatus` (string, enum: IN_PROGRESS, NOT_IN_PROGRESS): Indicates whether asset enrichment is currently in progress.
  - (string, enum: IN_PROGRESS, NOT_IN_PROGRESS): Indicates whether asset enrichment is currently in progress.
- `ApplicationExposure` (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
  - (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
- `ApplicationStatus` (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
  - (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
- `ApplicationType` (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
  - (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
- `AssetSelectionValues` (): The resolved asset-selection filter values for the application. The shape of this field depends on the filter type used in `assetSelection.filter.filterType`: `string[]` for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER; `{key, value}[]` for RESOURCE_TAG; `{clusterId, namespace}[]` for K8S_NAMESPACE.
  - anyOf:
    - (array of string): Used for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER filter types. Each string is a URL or identifier value.
    - Used for RESOURCE_TAG filter type. Each object is a `{key, value}` tag pair.
    - `key` (string, required)
    - `value` (string, required)
    - Used for K8S_NAMESPACE filter type. Each object identifies a specific namespace within a cluster.
    - `clusterId` (string, required)
    - `namespace` (string, required)
  - (): The resolved asset-selection filter values for the application. The shape of this field depends on the filter type used in `assetSelection.filter.filterType`: `string[]` for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER; `{key, value}[]` for RESOURCE_TAG; `{clusterId, namespace}[]` for K8S_NAMESPACE.
- `BuildProvider` (string, enum: CIRCLE_CI, JENKINS, GITLAB_CI, AZURE_PIPELINES, GITHUB_ACTIONS): Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
  - (string, enum: CIRCLE_CI, JENKINS, GITLAB_CI, AZURE_PIPELINES, GITHUB_ACTIONS): Build system or CI provider used for the asset. **Allowed values:** `CIRCLE_CI` `JENKINS` `GITLAB_CI` `AZURE_PIPELINES` `GITHUB_ACTIONS`
- `BusinessCriticality` (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
  - (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
- `CodeFilterType` (string, enum: REPOSITORY, ORGANIZATION, CODE): Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
  - (string, enum: REPOSITORY, ORGANIZATION, CODE): Specifies the available values for the code type filter. Allowed values:`REPOSITORY`, `ORGANIZATION`, `CODE`.
- `CodeProvider` (string, enum: GITLAB, GITHUB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT): Source code management (SCM) or code hosting provider. **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
  - (string, enum: GITLAB, GITHUB, BITBUCKET, AZURE_REPOS, AWS_CODE_COMMIT): Source code management (SCM) or code hosting provider. **Allowed values**: `GITLAB`, `GITHUB`, `BITBUCKET`, `AZURE_REPOS`, `AWS_CODE_COMMIT`
- `Compliance` (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
  - (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
- `CreationType` (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
  - (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
- `DataClassification` (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
  - (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
- `DataGovernance` (string, enum: PII, PCI, Financial, PHI, Sensitive): Type of data governance applied to the asset.
  - (string, enum: PII, PCI, Financial, PHI, Sensitive): Type of data governance applied to the asset.
- `DeployProvider` (string, enum: ACR, ECR, GAR, JFrog, Docker): Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
  - (string, enum: ACR, ECR, GAR, JFrog, Docker): Deployment platform or system used to deploy the application or asset. **Allowed values:** `ACR` `ECR` `GAR` `JFrog` `Docker`
- `DeploymentType` (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
  - (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
- `Exposures` (string, enum: DeployedToProduction, SensitiveData, ExternalAccessible): Represents the risks the system identifies on assets.
  - (string, enum: DeployedToProduction, SensitiveData, ExternalAccessible): Represents the risks the system identifies on assets.
- `ExtendedFields` (object): Exposure attributes associated with the asset.
  - Exposure attributes associated with the asset.
  - `applicationExposure` (`ApplicationExposure`)
  - `assetsCount` (number double): Total number of assets included in the response.
  - `businessCriticality` (`BusinessCriticality`)
  - `businessOwner` (array of string): Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
  - `businessUnit` (string): Business unit responsible for the asset.
  - `category` (string, enum: Business Application): The category of the asset.
  - `compliance` (`Compliance`)
  - `config` (object): Configuration settings associated with the application.
    - `assetSelection` (`ApplicationAssetSelection`)
    - `exposedToInternetOverride` (boolean): Allows to manually override the application's internet exposure status. When set to `true`, the Business Application is explicitly marked as external or internet-facing, overriding automated detection.
    - `lastRefreshDate` (string date-time): Date and time when the application data was last refreshed.
    - `unifyAcrossProviders` (boolean): Controls whether matching applications are deduplicated and consolidated across different providers. * When `true`, matching assets or projects originating from different providers (for example, matching repository or project names found in both GitHub and GitLab, or infrastructure resources across AWS and Azure) that share identical identifiers at the chosen grouping level are merged into a single multi-provider Business Application. * When `false`, separate Business Applications are created for each distinct provider even if they share the same project or repository name. **Note:** Enabling `unifyAcrossProviders` automatically enforces and locks `unifyWithinProvider` to `true`, as merging across providers requires unification within each individual provider first.
    - `unifyWithinProvider` (boolean): Controls whether matching applications are deduplicated and consolidated within the same provider. When `true`: **Code Criteria**: Repositories or projects within the same VCS provider (for example, within GitLab or within GitHub) that share identical names at the selected group-by level (such as repository, project/subgroup, or organization) are consolidated into a single Business Application rather than generating individual applications for each match. **Cloud Criteria**: Matching assets across multiple cloud accounts belonging to the same cloud provider (for example, across multiple AWS accounts within an organization) are unified into a single application instead of partitioning applications strictly by cloud account boundary.
  - `coverage` (number double): Security coverage percentage across the application assets.
  - `creationType` (`CreationType`)
  - `criteria` (array of string): Identifiers of the criteria that associate assets with the application.
  - `criteriaId` (string): A unique identifier of the criteria.
  - `criteriaName` (string): Name of the criteria.
  - `dataClassification` (`DataClassification`)
  - `dataGovernance` (`DataGovernance`)
  - `deletedAt` (string date-time): Date and time when the configuration was deleted.
  - `deploymentType` (array of `DeploymentType`)
  - `description` (string): Description providing additional details about the asset.
  - `devopsItOwners` (array of string): Identifies the DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
  - `enrichStatus` (`ApplicationEnrichStatus`)
  - `exposures` (array of `Exposures`)
  - `hasManualOverrides` (boolean): Indicates whether assets were manually added to or removed from the application.
  - `id` (string): Unique identifier of the resource.
  - `name` (string): Name of the application asset.
  - `notificationLink` (string): Specifies the external notification channel for the application, such as a Slack or Microsoft Teams channel.
  - `risk` (number double): Calculated risk score associated with the criteria or asset.
  - `securityChampionOwners` (array of string): Identifies the security champion(s) responsible for the application. Each value is a user email address or team identifier.
  - `status` (`ApplicationStatus`)
  - `strongId` (string): Globally unique, immutable identifier for the resource.
  - `ticketingLink` (string): Specifies the external ticketing or project management link for the application, such as a Jira project.
  - `type` (array of `ApplicationType`)
  - `updatedAt` (string date-time): Date and time when the configuration was last updated.
  - `vpEngOwners` (array of string): Identifies the Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
- `FilterType` (): The asset attribute used to filter assets from the selected provider.
  - anyOf:
    - `CodeFilterType`
    - `RunFilterType`
  - (): The asset attribute used to filter assets from the selected provider.
- `ManualAndRunCriteriaApplicationAssetSelectionFilter` (object)
  - `accountId` (string)
  - `filterType` (`FilterType`, required)
  - `provider` (`Provider`)
  - `values` (array of string, required): If the filterType is `REPOSITORY`, enter the repository ID as the value. If the filterType is `ORGANIZATION`, enter the organization URL of the provider.
- `Provider` ()
  - anyOf:
    - `BuildProvider`
    - `CodeProvider`
    - `RunProvider`
    - `DeployProvider`
- `RunFilterType` (string, enum: K8S_NAMESPACE, K8S_CLUSTER, ORGANIZATION, RESOURCE_TAG, VPC, ACCOUNT) Run Type Filter.: Specifies the available values for the run type filter. Allowed values: `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
  - (string, enum: K8S_NAMESPACE, K8S_CLUSTER, ORGANIZATION, RESOURCE_TAG, VPC, ACCOUNT): Specifies the available values for the run type filter. Allowed values: `K8S_NAMESPACE`, `K8S_CLUSTER`, `ORGANIZATION`, `RESOURCE_TAG`, `VPC`, or `ACCOUNT`.
- `RunProvider` (string, enum: GCP, AWS, AZURE): Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`
  - (string, enum: GCP, AWS, AZURE): Runtime or execution environment provider for the application or asset. **Allowed Values**: `GCP`, `AWS`, `AZURE`

## Update an application

> Updates the attributes of an existing application asset identified by its unique ID. Only the fields included in the request are updated; omitted fields or fields set to undefined remain unchanged.\
> \
> If the request does not include any updatable fields, the endpoint performs no update.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**PUT** `/public_api/appsec/v1/application/{applicationId}` (UpdateApplication)
Path parameters: `applicationId` (string, required): Unique ID of the Application
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `UpdateApplicationRequest`
Responses:
- 200: Ok
  - `CrudResponse`

Schemas:
- `UpdateApplicationRequest` (object): Body for updating an existing application. Every field is optional, only the fields present are modified (partial update); omitted fields are left unchanged.
  - Body for updating an existing application. Every field is optional, only the fields present are modified (partial update); omitted fields are left unchanged.
  - `applicationExposure` (`ApplicationExposure`)
  - `assetSelectionValues` (): Resolved asset-selection values. Updating this field re-resolves the selection criteria and re-triggers the application workflow.
    - allOf:
      - `AssetSelectionValues`
    - (): Resolved asset-selection values. Updating this field re-resolves the selection criteria and re-triggers the application workflow.
  - `businessCriticality` (`BusinessCriticality`)
  - `businessOwner` (array of string): Business owners responsible for the asset. Specified as an array of user email addresses or team identifiers.
  - `businessUnit` (string): Business unit responsible for the asset.
  - `compliance` (array of `Compliance`)
  - `creationType` (): Ignored during updates. Accepted for backward compatibility, but not persisted. This field is immutable after creation.
    - allOf:
      - `CreationType`
    - (): Ignored during updates. Accepted for backward compatibility, but not persisted. This field is immutable after creation.
  - `dataClassification` (`DataClassification`)
  - `deploymentType` (array of `DeploymentType`)
  - `description` (string): Description providing additional details about the asset.
  - `devopsItOwners` (array of string): DevOps or IT owner(s) responsible for the application. Each value is a user email address or team identifier.
  - `notificationLink` (string): External link to the application's notification channel, such as a Slack or Microsoft Teams channel.
  - `observationTime` (number double): Ignored during updates. Accepted for backward compatibility and type validation, but not persisted.
  - `securityChampionOwners` (array of string): Security champion(s) responsible for the application. Each value is a user email address or team identifier.
  - `status` (`ApplicationStatus`)
  - `tags` (object): Free-form key/value labels. Max 7 tags. Replaces the tag set when provided.
  - `ticketingLink` (string): External ticketing or project management link for the application, such as a Jira project.
  - `type` (array of `ApplicationType`)
  - `vpEngOwners` (array of string): Vice President(s) of Engineering or other engineering leaders responsible for the application. Each value is a user email address or team identifier.
- `CrudResponse` (object)
  - `applicationId` (string): Displays the Asset ID of the application.
  - `errorMessage` (string): Human-readable error detail. Present only when the operation did not succeed.
  - `status` (boolean, default `true`): Displays the status of the application. `status: true` indicates that the update was successful. `status: false` indicates that the request was a no-op because no updatable fields were supplied.
- `ApplicationExposure` (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
  - (string, enum: EXTERNAL, INTERNAL, UNKNOWN): Specifies whether the application can be accessed from the public internet or is restricted to internal environments: - `EXTERNAL`: The application (or any underlying runtime asset associated with it) is accessible from the public internet. It represents an internet-facing asset exposed to external traffic. - `INTERNAL`: The application is internal-only. It is deployed within private networks/VPCs and is not directly accessible from the public internet. - `UNKNOWN`: The default state. It indicates that network exposure has not been explicitly determined or configured, or that insufficient code-to-cloud/network telemetry exists to classify the exposure.
- `ApplicationStatus` (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
  - (string, enum: SUNSET, ACTIVE, DEMO, DORMANT, IN_DEVELOPMENT): Custom defined lifecycle status of the application. Influences finding severity, policy enforcement, and SLA calculations. - `ACTIVE` is the default. - `SUNSET` indicates the application is being phased out (issues are more tolerated). - `DEMO` indicates a non-production demo instance. - `DORMANT` indicates the application is temporarily down. - `IN_DEVELOPMENT` indicates the application is not yet in production.
- `ApplicationType` (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
  - (string, enum: SAAS, MOBILE, AI, DESKTOP, OTHER): Application delivery type. Influences how issue urgency is calculated and how code-to-cloud mapping is performed. An application can have multiple types. `SAAS` is the default.
- `AssetSelectionValues` (): The resolved asset-selection filter values for the application. The shape of this field depends on the filter type used in `assetSelection.filter.filterType`: `string[]` for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER; `{key, value}[]` for RESOURCE_TAG; `{clusterId, namespace}[]` for K8S_NAMESPACE.
  - anyOf:
    - (array of string): Used for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER filter types. Each string is a URL or identifier value.
    - Used for RESOURCE_TAG filter type. Each object is a `{key, value}` tag pair.
    - `key` (string, required)
    - `value` (string, required)
    - Used for K8S_NAMESPACE filter type. Each object identifies a specific namespace within a cluster.
    - `clusterId` (string, required)
    - `namespace` (string, required)
  - (): The resolved asset-selection filter values for the application. The shape of this field depends on the filter type used in `assetSelection.filter.filterType`: `string[]` for ORGANIZATION, REPOSITORY, ACCOUNT, VPC, and K8S_CLUSTER; `{key, value}[]` for RESOURCE_TAG; `{clusterId, namespace}[]` for K8S_NAMESPACE.
- `BusinessCriticality` (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
  - (string, enum: Critical, High, Medium, Low): The operational importance of the asset.
- `Compliance` (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
  - (string, enum: PCI-DSS, ISO 27001, SOX, NIST, GDPR, CCPA, HIPAA, FedRAMP): The compliance status or requirement category for an asset.
- `CreationType` (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
  - (string, enum: Auto, Manual, Import): Defines how the application asset is created. * `Auto` — created automatically by a system-defined criteria. * `Manual` — created explicitly by a user or via the public API. * `Import` — created via CSV bulk import. This field is immutable after creation; it is accepted by the `PUT` schema for backward compatibility but is not persisted on update.
- `DataClassification` (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
  - (string, enum: CONFIDENTIAL, PUBLIC, HIGHLY_SENSITIVE, UNKNOWN): Specifies the application’s data classification.
- `DeploymentType` (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.
  - (string, enum: IAAS, K8S, PAAS, HYBRID, ON_PREMISES, N/A): Specifies how the application is deployed. An application can have multiple deployment types.

## Delete an application

> Deletes a specific application asset identified by its unique ID.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**DELETE** `/public_api/appsec/v1/application/{applicationId}` (DeleteApplicationById)
Path parameters: `applicationId` (string, required): Unique ID of the Application
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - `message` (string, required)

## List addable assets

> Returns assets that can be added to the specified application. Use this endpoint to find assets that are not currently associated with the application and manually add them to improve the application's asset inventory. Use the optional \`filter\` parameter to return specific subsets of assets, such as orphan assets, recently discovered assets, or assets with shared contributors. Results are paginated, with pages starting at \`1\`.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application/{applicationId}/assets/addable` (GetAddableAssets)
Path parameters: `applicationId` (string, required): The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
Query parameters: `page` (number double, default `0`): The page number to return. Pages are numbered starting at 1. If you omit this parameter, the first page is returned.; `pageSize` (number double, maximum 500, default `100`): The number of assets to return on each page.; `filter` (`AddableAssetFilter`): A predefined filter that limits the assets returned. Supported values: - `RecentlyDiscovered`: Returns assets ingested into UAI within the last 7 days. - `OrphanAssets`: Returns assets that are not associated with any application. - `SameContributors`: Returns assets whose contributors overlap with contributors of assets already associated with the application.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: A paginated list of the assets that you can add to the application.
  - `GetManageableAssetsResponse`

Schemas:
- `AddableAssetFilter` (string, enum: RecentlyDiscovered, OrphanAssets, SameContributors): A predefined shortcut that filters the assets that are available to add. - `RecentlyDiscovered` - Returns assets that were discovered recently. - `OrphanAssets` - Returns assets that are not associated with any application. - `SameContributors` - Returns assets that share contributors with the application.
  - (string, enum: RecentlyDiscovered, OrphanAssets, SameContributors): A predefined shortcut that filters the assets that are available to add. - `RecentlyDiscovered` - Returns assets that were discovered recently. - `OrphanAssets` - Returns assets that are not associated with any application. - `SameContributors` - Returns assets that share contributors with the application.
- `GetManageableAssetsResponse` (object): A paginated list of assets that you can add to or remove from the application.
  - A paginated list of assets that you can add to or remove from the application.
  - `currentPage` (number double): The number of the current page. Pages are numbered starting at 1.
  - `items` (array of `ManageableAsset`): The assets on the current page.
  - `pageSize` (number double): The number of assets that are returned on each page.
  - `totalItems` (number double): The total number of assets that match the request.
  - `totalPages` (number double): The total number of pages that are available for the current page size.
- `ManageableAsset` (object): An asset that you can add to or remove from the application.
  - An asset that you can add to or remove from the application.
  - `assetCloudRegion` (string): The cloud region where the asset is located, such as `us-east-1`. The value is empty or `null` when a region does not apply to the asset.
  - `assetId` (string): The unique identifier of the asset. Use this value in the `assetIds` field when you add or remove assets.
  - `assetName` (string): The display name of the asset, or `null` when the asset does not have a name.
  - `assetProvider` (string): The provider that the asset belongs to, such as `AWS`, `GITHUB`, or `OTHER`.
  - `assetTypeCategory` (string): The category of the asset type, such as `Certificate` or `Repository`.
  - `assetTypeClass` (string): The class of the asset type, such as `Identity`, `Code`, or `Compute`.
  - `assetTypeId` (string): The identifier of the asset type, such as `TLS_CERTIFICATE` or `GITHUB_REPOSITORY`.

## List removable assets

> Returns assets that can be removed from the specified application. Use this endpoint to identify assets that are currently associated with the application and are eligible for manual removal. Results are paginated, with pages starting at \`1\`.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application/{applicationId}/assets/removable` (GetRemovableAssets)
Path parameters: `applicationId` (string, required): The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
Query parameters: `page` (number double, default `0`): The page number to return. Pages are numbered starting at 1. If you omit this parameter, the first page is returned.; `pageSize` (number double, maximum 500, default `100`): The number of assets to return on each page.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: A paginated list of the assets that you can remove from the application.
  - `GetManageableAssetsResponse`

Schemas:
- `GetManageableAssetsResponse` (object): A paginated list of assets that you can add to or remove from the application.
  - A paginated list of assets that you can add to or remove from the application.
  - `currentPage` (number double): The number of the current page. Pages are numbered starting at 1.
  - `items` (array of `ManageableAsset`): The assets on the current page.
  - `pageSize` (number double): The number of assets that are returned on each page.
  - `totalItems` (number double): The total number of assets that match the request.
  - `totalPages` (number double): The total number of pages that are available for the current page size.
- `ManageableAsset` (object): An asset that you can add to or remove from the application.
  - An asset that you can add to or remove from the application.
  - `assetCloudRegion` (string): The cloud region where the asset is located, such as `us-east-1`. The value is empty or `null` when a region does not apply to the asset.
  - `assetId` (string): The unique identifier of the asset. Use this value in the `assetIds` field when you add or remove assets.
  - `assetName` (string): The display name of the asset, or `null` when the asset does not have a name.
  - `assetProvider` (string): The provider that the asset belongs to, such as `AWS`, `GITHUB`, or `OTHER`.
  - `assetTypeCategory` (string): The category of the asset type, such as `Certificate` or `Repository`.
  - `assetTypeClass` (string): The class of the asset type, such as `Identity`, `Code`, or `Compute`.
  - `assetTypeId` (string): The identifier of the asset type, such as `TLS_CERTIFICATE` or `GITHUB_REPOSITORY`.

## Add or remove assets

> Adds or removes assets from the specified application. Set the \`operation\` field to \`ADD\` to associate the specified assets with the application, or to \`REMOVE\` to disassociate them. Each request creates a single override action and returns an \`actionId\` that identifies the operation and all affected assets. You can use this \`actionId\` to undo the operation with \*\*Revert asset override action\*\*.\
> \
> To identify assets that can be added, use \*\*List addable assets\*\*. To identify assets that can be removed, use \*\*List removable assets\*\*.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**POST** `/public_api/appsec/v1/application/{applicationId}/assets/override` (OverrideAssets)
Path parameters: `applicationId` (string, required): The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `OverrideAssetsRequest`
Responses:
- 200: The override action completed. The response includes the action identifier and the assets that were processed.
  - `OverrideAssetsResponse`
- 404: The specified application was not found. This endpoint validates the `applicationId` and returns this error when no matching application exists.
  - `errorCode` (string): Error code or message
  - `message` (string): Detailed error message with resolution.
- 422: The request failed validation. For example, the `operation` field is missing, the `operation` value is not one of `ADD` or `REMOVE`, or `assetIds` is empty.
  - `value` (object)
    - `details` (object): Error details
      - `body.operation` (object)
        - `message` (string)
        - `value` (string)
    - `errorCode` (string): Error code
    - `message` (string): Error message

Schemas:
- `OverrideAssetsRequest` (object): The assets to add or remove and the operation to apply.
  - The assets to add or remove and the operation to apply.
  - `assetIds` (array of string, required): The unique identifiers of the assets to add or remove. To find assets that you can add, use List addable assets. To find assets that you can remove, use List removable assets.
  - `filter` (string): An optional filter expression that is stored with the override action, such as `assetProvider=AWS`. The `assetIds` field is always required, even when you provide a filter. The filter is recorded with the action and is returned in the `filter` field of List override actions.
  - `operation` (`OperationType`, required)
- `OverrideAssetsResponse` (object): The result of an add or remove override operation.
  - The result of an add or remove override operation.
  - `actionId` (string): The unique identifier of the override action. Use this value to revert the action with Revert overrides by action ID.
  - `failed` (array of object): The assets that the operation failed to process, together with the reason for each failure.
    - `assetId` (string): The unique identifier of the asset that failed to process.
    - `reason` (string): The reason that the asset failed to process.
  - `processed` (array of string): The unique identifiers of the assets that the operation processed successfully.
  - `success` (boolean): Indicates whether the override operation completed successfully.
- `OperationType` (string, enum: ADD, REMOVE): The type of override operation to apply to the specified assets. - `ADD` - Adds the assets to the application. - `REMOVE` - Removes the assets from the application.
  - (string, enum: ADD, REMOVE): The type of override operation to apply to the specified assets. - `ADD` - Adds the assets to the application. - `REMOVE` - Removes the assets from the application.

## List override actions

> Returns the history of manual asset override actions for the specified application. Each entry represents a single add or remove action and includes the affected assets, the operation, the user who performed it, and the timestamp when it was created. Results are paginated, with pages starting at 1.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application/{applicationId}/assets/overrides` (GetOverrides)
Path parameters: `applicationId` (string, required): The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.
Query parameters: `page` (number double, default `0`): The page number to return. Pages are numbered starting at 1. If you omit this parameter, the first page is returned.; `pageSize` (number double, maximum 500, default `100`): The number of override actions to return on each page.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: A paginated list of the override actions that were applied to the application.
  - `BasicPaginatedResponse_ApplicationAssetOverrideResponse-Array_`

Schemas:
- `BasicPaginatedResponse_ApplicationAssetOverrideResponse-Array_` (object): A paginated list of override actions that were applied to the application.
  - A paginated list of override actions that were applied to the application.
  - `data` (array of `ApplicationAssetOverrideResponse`): The override actions on the current page.
  - `hasNext` (boolean): Indicates whether more pages of results are available. When the value is `true`, request the next page to retrieve additional results.
- `ApplicationAssetOverrideResponse` (object): A single override action that was applied to the application.
  - A single override action that was applied to the application.
  - `actionId` (string): The unique identifier of the override action. Use this value to revert the action with Revert overrides by action ID.
  - `assetIds` (array of string): The unique identifiers of the assets that the override action affected.
  - `createdAt` (string): The date and time when the override action was created, in ISO 8601 format.
  - `filter` (string): The filter expression that was used to select the assets, or `null` if the action did not use a filter.
  - `operationType` (`OperationType`)
  - `userEmail` (string): The email address of the user who performed the override action. When an API token performs the action, this value identifies the token.
- `OperationType` (string, enum: ADD, REMOVE): The type of override operation to apply to the specified assets. - `ADD` - Adds the assets to the application. - `REMOVE` - Removes the assets from the application.
  - (string, enum: ADD, REMOVE): The type of override operation to apply to the specified assets. - `ADD` - Adds the assets to the application. - `REMOVE` - Removes the assets from the application.

## Revert asset override action

> Reverts a manual asset override action by its \`actionId\`. Reverting an action undoes the add or remove operation for all assets affected by that override action. To find the \`actionId\`, use the value returned by \*\*Add or remove assets\*\* or the \`actionId\` value from \*\*List override actions\*\*.\
> \
> \> #### Required license:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

Server: `https://api-yourfqdn`

Tag `Applications`

**DELETE** `/public_api/appsec/v1/application/{applicationId}/assets/overrides/{actionId}` (RevertOverrides)
Path parameters: `applicationId` (string, required): The unique identifier of the application. Use the `id` field from the response of the Get applications endpoint. This value is the SHA-style identifier.; `actionId` (string, required): The unique identifier of the override action to revert. Retrieve this value from the `actionId` field in the response of Add or remove assets or List override actions.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: The override action was reverted. The response lists the assets whose override was undone.
  - `RevertOverridesResponse`
- 404: The resource was not found. This endpoint returns this error when the specified application does not exist, or when no override action matches the specified action identifier in the application.
  - `errorCode` (string): Error code or message
  - `message` (string): Detailed error message.

Schemas:
- `RevertOverridesResponse` (object): The result of a revert operation.
  - The result of a revert operation.
  - `reverted` (array of string): The unique identifiers of the assets whose override was reverted.
  - `success` (boolean): Indicates whether the revert operation completed successfully.

## Download application import CSV template

> Downloads a ready-to-fill CSV template for the bulk application import endpoint, \`POST /public\_api/appsec/v1/application/import\`.\
> \
> Use the template to ensure that your import file contains the expected columns, column order, and formatting.\
> \
> \*\*CSV format\*\*\
> \
> The CSV columns must appear in the following order:\
> \
> name, description, provider, section, filterType, criteriaValues, businessCriticality, status, type, businessUnit, businessOwners, vpEngOwners, securityChampionOwners, devopsItOwners, notificationLink, ticketingLink, deploymentType, dataClassification, applicationExposure, tags\
> \
> \
> \*\*Field formatting\*\*\
> \
> \- \*\*Multiple values\*\*: Use a pipe (\`|\`) to separate multiple values within a cell. For example: \`owner1@example.com|owner2@example.com\`.\
> \
> \- \*\*Tags\*\*: Use the \`key:value\` format and separate multiple tags with pipes. For example: \`env:production|cost-center:CC-1000\`.\
> \
> \- \*\*Kubernetes namespaces\*\*: Format \`namespace\` values as \`cluster\_name::namespace\_name\`.\
> \
> \- \*\*Resource tags\*\*: When \`filterType\` is \`RESOURCE\_TAG\`, format \`criteriaValues\` entries as \`key\~!\~value\`. For example: \`env\~!\~production\`.\
> \
> \- \*\*Repositories and organizations\*\*: Provide complete URLs for repository and organization values.\
> \
> \- \*\*Required fields\*\*: The following columns are required. All other columns are optional and can be left blank.\
>     \- \`name\`\
>     \- \`provider\`   \
>     \- \`section\`\
>     \- \`filterType\`\
>     \- \`criteriaValues\`

Server: `https://api-yourfqdn`

Tag `Applications`

**GET** `/public_api/appsec/v1/application/csv-template` (GetCsvTemplate)
Downloads a ready-to-fill CSV template for the bulk application import endpoint, `POST /public_api/appsec/v1/application/import`. Use the template to ensure that your import file contains the expected columns, column order, and formatting. **CSV format** The CSV columns must appear in the following order: name, description, provider, section, filterType, criteriaValues, businessCriticality, status, type, businessUnit, businessOwners, vpEngOwners, securityChampionOwners, devopsItOwners, notificationLink, ticketingLink, deploymentType, dataClassification, applicationExposure, tags **Field formatting** - **Multiple values**: Use a pipe (`|`) to separate multiple values within a cell. For example: `owner1@example.com|owner2@example.com`. - **Tags**: Use the `key:value` format and separate multiple tags with pipes. For example: `env:production|cost-center:CC-1000`. - **Kubernetes namespaces**: Format `namespace` values as `cluster_name::namespace_name`. - **Resource tags**: When `filterType` is `RESOURCE_TAG`, format `criteriaValues` entries as `key~!~value`. For example: `env~!~production`. - **Repositories and organizations**: Provide complete URLs for repository and organization values. - **Required fields**: The following columns are required. All other columns are optional and can be left blank. - `name` - `provider` - `section` - `filterType` - `criteriaValues`
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: OK.
  - `content` (string): The full CSV template as a UTF-8 string, including the header row and 8 example rows covering every supported asset selection criteria type. Use this as the basis for your import file.

## Bulk import applications from CSV

> Creates or updates Business Application assets using CSV content included as a string in the JSON request body.\
> \
> Each CSV row is processed as follows:\
> \
> \- Creates a new application if the row describes a new application.\
> \- Updates an existing application if the row matches an existing application.\
> \- Skips the row with a warning if it cannot be applied.\
> \
> Rows that create or update applications are processed asynchronously by a background job.\
> \
> \*\*How rows are matched to existing applications\*\*\
> \
> Each row is identified by its \`name\` together with its asset selection (\`provider\`, \`section\`, \`filterType\`, and \`criteriaValues\`). The order of values in \`criteriaValues\` does not matter.\
> \
> \- If neither the name nor the asset selection exists in the tenant, the row creates a new application.\
> \- If both the name and the asset selection match the same existing application, the row updates that application.\
> \- In any other case, the row is skipped with a warning. You cannot rename an application or change its asset selection through import.\
> \- Deleted applications are not considered existing applications.\
> \- When \`filterType\` is \`REPOSITORY\`, each URL in \`criteriaValues\` must exactly match the URL of an existing repository, including letter case and trailing slashes.\
> \
> \*\*Updating existing applications\*\*\
> \
> \- Only the fields whose values differ from the stored values are updated. If all values are identical, the row is skipped with the \`NO\_CHANGES\` warning.\
> \- Multi-value fields, such as owners, \`type\`, and \`deploymentType\`, are compared regardless of value order.\
> \- The CSV row replaces the stored values. An empty cell is not ignored:\
>   \- An empty \`description\`, \`businessUnit\`, \`notificationLink\`, \`ticketingLink\`, owner, or \`tags\` cell clears the stored value.\
>   \- An empty \`businessCriticality\`, \`status\`, \`type\`, \`deploymentType\`, \`dataClassification\`, or \`applicationExposure\` cell resets the field to its default value.\
> \- To keep the current value of a field, include that value in the row.\
> \
> \*\*Prerequisite\*\*\
> \
> Before importing applications, call the \`GET /public\_api/appsec/v1/application/csv-template\` to download the CSV template. Use the template to ensure that your CSV contains the required columns and follows the expected format.\
> \
> \*\*Required and Optional Fields\*\*\
> \
> \- \*\*Required fields\*\*: The following five fields are required because each application requires an identity (\`name\`) and at least one core asset selection rule (\`section\`, \`provider\`, \`filterType\`, and \`criteriaValues\`) to anchor the application graph.\
>   \- \`name\`\
>   \- \`provider\`\
>   \- \`section\`\
>   \- \`filterType\`\
>   \- \`criteriaValues\`\
>  \
> \- \*\*Optional fields\*\*: The following fields are optional; \`description\`, \`businessCriticality\`, \`status\`, \`type\`, \`businessUnit\`, \`businessOwners\`, \`vpEngOwners\`, \`securityChampionOwners\`, \`devopsItOwners\`, \`notificationLink\`, \`ticketingLink\`, \`deploymentType\`, \`dataClassification\`, \`applicationExposure\`, and \`tags\`.\
>   \- You can leave optional fields blank (empty cells between commas). When a value is omitted, the backend applies the corresponding default value: businessCriticality \`Medium\`, status \`ACTIVE\`, type \`SAAS\`, deploymentType \`N/A\`, dataClassification \`UNKNOWN\`, and applicationExposure \`UNKNOWN\`. Other omitted fields are left empty. This applies both to new applications and to updated applications.\
>  \
> \*\*CSV format requirements\*\* \
> \
> Follow these rules when preparing the CSV payload:\
> \
> \- Column order must exactly match the template returned by \`GET /public\_api/appsec/v1/application/csv-template\` endpoint.\
> \- Use a pipe (\`|\`) delimiter to separate multiple values within a single cell, such as multiple owners or types.\
> \- Tags use \`key:value\` format. Separate multiple tags with pipes. For example, \`env:production|cost-center:secops\`.\
> \- Kubernetes namespace cells use \`cluster::namespace\` format. When \`filterType\` is \`K8S\_NAMESPACE\`, format each \`criteriaValues\` entry as  \`cluster\_name::namespace\_name\`. For example, \`prod-us-east-1-eks::ingress-nginx\`. This ensures that namespaces are uniquely identified across clusters.\
> \- When \`filterType\` is \`RESOURCE\_TAG\`, format each \`criteriaValues\` entry as \`key\~!\~value\`. For example, \`env\~!\~production\`.\
> \- When \`filterType\` is \`REPOSITORY\` or \`ORGANIZATION\`, provide complete URLs in \`criteriaValues\`. For example, \`https://github.com/my-org/my-repo\` or \`https://github.com/my-org\`.\
> \
> \*\*Limitations\*\*\
> \
> \- The maximum CSV payload size is 10 MiB, and the maximum number of rows is the tenant application limit.\
> \- Applications created by the import get \`creationType: Import\`. Updating an existing application does not change its \`creationType\`.\
> \- Only rows that create applications count toward the tenant application limit; updates do not.\
> \- The \`warnings.rows\` field lists up to 20 ranges; additional ranges are summarized as \`and N more\`.\
> \- Asset selection must use \`selectionType: filter\`. Manual asset ID selection is not supported for CSV imports.\
> \- The \`errors\` array returns a maximum of five validation errors per response. Use \`errorCount\` to determine the total number of validation errors.\
> \- File-level errors, such as incorrect header structures or exceeded quota, display with \`row: -1\`.\
> \
> \*\*Response behavior\*\*\
> \
> This endpoint always returns an HTTP \`200 OK\` status code, regardless of whether the import succeeds or fails.\
> \
> Check the \`status\` field in the response body to determine the import outcome:\
> \
> \- \`success\`: All rows passed validation and were queued for asynchronous processing. Rows skipped before processing are listed in the \`warnings\` array. During background processing, rows that would create an application are dropped if their \`criteriaValues\` do not match existing assets; these rows are not listed in the response. Imported applications and updates might not be visible in the tenant until background processing is complete.\
> \- \`failed\`: One or more rows failed validation. No applications were created or updated.\
> \
> \*\*Import Warnings\*\* \
> \
> The following warnings can occur during CSV validation.\
> \
> \- \*\*\`DUPLICATE\_ROW\_IN\_FILE\`\*\*\
>   \- \*\*Trigger:\*\* The row has the same name and asset selection as an earlier row in the file.\
>   \- \*\*Result:\*\* The later row is ignored; the first row is processed.\
>   \- \*\*Resolution:\*\* Remove the duplicate row.\
> \- \*\*\`PARTIAL\_DUPLICATE\_IN\_FILE\`\*\*\
>   \- \*\*Trigger:\*\* The row has the same name or asset selection as an earlier row, but not both.\
>   \- \*\*Result:\*\* The later row is ignored.\
>   \- \*\*Resolution:\*\* Use a unique name and asset selection for each application in the file.\
> \- \*\*\`PARTIAL\_KEY\_CONFLICT\`\*\*\
>   \- \*\*Trigger:\*\* The row matches an existing application by name or asset selection, but not both, or the values match different applications.\
>   \- \*\*Result:\*\* The row is ignored.\
>   \- \*\*Resolution:\*\* To update an application, use its existing name and asset selection. To create an application, use a name and asset selection that do not already exist in the tenant.\
> \- \*\*\`NO\_CHANGES\`\*\*\
>   \- \*\*Trigger:\*\* The row matches an existing application with identical details.\
>   \- \*\*Result:\*\* The row is ignored.\
>   \- \*\*Resolution:\*\* No action is required.\
> \
> \*\*Troubleshooting import errors\*\*\
> \
> The following errors can occur during CSV validation.\
> \
> \- \*\*\`PAYLOAD\_TOO\_LARGE\`\*\* (Batch, \`row: -1\`)\
>   \- \*\*Trigger:\*\* The CSV file exceeds the 10 MiB payload limit.\
>   \- \*\*Resolution:\*\* Split the payload into smaller files under 10 MiB.\
> \- \*\*\`TOO\_MANY\_ROWS\`\*\* (Batch, \`row: -1\`)\
>   \- \*\*Trigger:\*\* The CSV file contains more data rows than the tenant's application limit.\
>   \- \*\*Resolution:\*\* Split the payload into smaller files that stay within the tenant's application limit, or contact support to request a quota increase.\
> \- \*\*\`REQUIRED\_FIELD\_MISSING\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* The \`name\` field is blank.\
>   \- \*\*Resolution:\*\* Enter an application name in the specified row.\
> \- \*\*\`INVALID\_ENUM\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* A field contains a value that is not supported for the field's enumeration (for example, criticality, status, or type).\
>   \- \*\*Resolution:\*\* Replace the value with a supported value, such as \`Critical\`, \`ACTIVE\`, or \`SAAS\`.\
> \- \*\*\`INVALID\_URL\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* A \`criteriaValues\` entry is not a valid URL when \`filterType\` is \`REPOSITORY\` or \`ORGANIZATION\`.\
>   \- \*\*Resolution:\*\* Enter a complete \`http://\` or \`https://\` URL.\
> \- \*\*\`INVALID\_CRITERIA\_VALUE\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* \`criteriaValues\` is empty, contains an empty value, or contains a value that is not in the expected format for the filter type.\
>   \- \*\*Resolution:\*\* Correct the criteria values in the specified row.\
> \- \*\*\`INVALID\_COMBINATION\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* The \`section\`, \`filterType\`, and \`provider\` values are not a valid combination.\
>   \- \*\*Resolution:\*\* Use a \`filterType\` and \`provider\` that are supported for the selected \`section\`.\
> \- \*\*\`TOO\_MANY\_TAGS\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* The tags column contains more than seven tags. Each \`key:value\` pair counts as one tag.\
>   \- \*\*Resolution:\*\* Reduce the number of tags to seven or fewer.\
> \- \*\*\`QUOTA\_EXCEEDED\`\*\* (Batch, \`row: -1\`)\
>   \- \*\*Trigger:\*\* Importing the file would cause the tenant to exceed its application limit.\
>   \- \*\*Resolution:\*\* Delete unused applications from the tenant or contact support to request a quota increase.\
> \- \*\*\`INVALID\_CSV\_HEADERS\`\*\* (Batch, \`row: -1\`)\
>   \- \*\*Trigger:\*\* The header row does not exactly match the template columns and column order.\
>   \- \*\*Resolution:\*\* Download the latest CSV template using \`GET /application/csv-template\` endpoint.\
> \- \*\*\`INVALID\_TAG\_FORMAT\`\*\* (Row, \`row: N\`)\
>   \- \*\*Trigger:\*\* A value in the \`tags\` column cannot be parsed.\
>   \- \*\*Resolution:\*\* Format each tag as \`key:value\` and separate multiple tags with \`|\`.

Server: `https://api-yourfqdn`

Tag `Applications`

**POST** `/public_api/appsec/v1/application/import` (ImportApplications)
Creates or updates Business Application assets using CSV content included as a string in the JSON request body. Each CSV row is processed as follows: - Creates a new application if the row describes a new application. - Updates an existing application if the row matches an existing application. - Skips the row with a warning if it cannot be applied. Rows that create or update applications are processed asynchronously by a background job. **How rows are matched to existing applications** Each row is identified by its `name` together with its asset selection (`provider`, `section`, `filterType`, and `criteriaValues`). The order of values in `criteriaValues` does not matter. - If neither the name nor the asset selection exists in the tenant, the row creates a new application. - If both the name and the asset selection match the same existing application, the row updates that application. - In any other case, the row is skipped with a warning. You cannot rename an application or change its asset selection through import. - Deleted applications are not considered existing applications. - When `filterType` is `REPOSITORY`, each URL in `criteriaValues` must exactly match the URL of an existing repository, including letter case and trailing slashes. **Updating existing applications** - Only the fields whose values differ from the stored values are updated. If all values are identical, the row is skipped with the `NO_CHANGES` warning. - Multi-value fields, such as owners, `type`, and `deploymentType`, are compared regardless of value order. - The CSV row replaces the stored values. An empty cell is not ignored: - An empty `description`, `businessUnit`, `notificationLink`, `ticketingLink`, owner, or `tags` cell clears the stored value. - An empty `businessCriticality`, `status`, `type`, `deploymentType`, `dataClassification`, or `applicationExposure` cell resets the field to its default value. - To keep the current value of a field, include that value in the row. **Prerequisite** Before importing applications, call the `GET /public_api/appsec/v1/application/csv-template` to download the CSV template. Use the template to ensure that your CSV contains the required columns and follows the expected format. **Required and Optional Fields** - **Required fields**: The following five fields are required because each application requires an identity (`name`) and at least one core asset selection rule (`section`, `provider`, `filterType`, and `criteriaValues`) to anchor the application graph. - `name` - `provider` - `section` - `filterType` - `criteriaValues` - **Optional fields**: The following fields are optional; `description`, `businessCriticality`, `status`, `type`, `businessUnit`, `businessOwners`, `vpEngOwners`, `securityChampionOwners`, `devopsItOwners`, `notificationLink`, `ticketingLink`, `deploymentType`, `dataClassification`, `applicationExposure`, and `tags`. - You can leave optional fields blank (empty cells between commas). When a value is omitted, the backend applies the corresponding default value: businessCriticality `Medium`, status `ACTIVE`, type `SAAS`, deploymentType `N/A`, dataClassification `UNKNOWN`, and applicationExposure `UNKNOWN`. Other omitted fields are left empty. This applies both to new applications and to updated applications. **CSV format requirements** Follow these rules when preparing the CSV payload: - Column order must exactly match the template returned by `GET /public_api/appsec/v1/application/csv-template` endpoint. - Use a pipe (`|`) delimiter to separate multiple values within a single cell, such as multiple owners or types. - Tags use `key:value` format. Separate multiple tags with pipes. For example, `env:production|cost-center:secops`. - Kubernetes namespace cells use `cluster::namespace` format. When `filterType` is `K8S_NAMESPACE`, format each `criteriaValues` entry as `cluster_name::namespace_name`. For example, `prod-us-east-1-eks::ingress-nginx`. This ensures that namespaces are uniquely identified across clusters. - When `filterType` is `RESOURCE_TAG`, format each `criteriaValues` entry as `key~!~value`. For example, `env~!~production`. - When `filterType` is `REPOSITORY` or `ORGANIZATION`, provide complete URLs in `criteriaValues`. For example, `https://github.com/my-org/my-repo` or `https://github.com/my-org`. **Limitations** - The maximum CSV payload size is 10 MiB, and the maximum number of rows is the tenant application limit. - Applications created by the import get `creationType: Import`. Updating an existing application does not change its `creationType`. - Only rows that create applications count toward the tenant application limit; updates do not. - The `warnings.rows` field lists up to 20 ranges; additional ranges are summarized as `and N more`. - Asset selection must use `selectionType: filter`. Manual asset ID selection is not supported for CSV imports. - The `errors` array returns a maximum of five validation errors per response. Use `errorCount` to determine the total number of validation errors. - File-level errors, such as incorrect header structures or exceeded quota, display with `row: -1`. **Response behavior** This endpoint always returns an HTTP `200 OK` status code, regardless of whether the import succeeds or fails. Check the `status` field in the response body to determine the import outcome: - `success`: All rows passed validation and were queued for asynchronous processing. Rows skipped before processing are listed in the `warnings` array. During background processing, rows that would create an application are dropped if their `criteriaValues` do not match existing assets; these rows are not listed in the response. Imported applications and updates might not be visible in the tenant until background processing is complete. - `failed`: One or more rows failed validation. No applications were created or updated. **Import Warnings** The following warnings can occur during CSV validation. - **`DUPLICATE_ROW_IN_FILE`** - **Trigger:** The row has the same name and asset selection as an earlier row in the file. - **Result:** The later row is ignored; the first row is processed. - **Resolution:** Remove the duplicate row. - **`PARTIAL_DUPLICATE_IN_FILE`** - **Trigger:** The row has the same name or asset selection as an earlier row, but not both. - **Result:** The later row is ignored. - **Resolution:** Use a unique name and asset selection for each application in the file. - **`PARTIAL_KEY_CONFLICT`** - **Trigger:** The row matches an existing application by name or asset selection, but not both, or the values match different applications. - **Result:** The row is ignored. - **Resolution:** To update an application, use its existing name and asset selection. To create an application, use a name and asset selection that do not already exist in the tenant. - **`NO_CHANGES`** - **Trigger:** The row matches an existing application with identical details. - **Result:** The row is ignored. - **Resolution:** No action is required. **Troubleshooting import errors** The following errors can occur during CSV validation. - **`PAYLOAD_TOO_LARGE`** (Batch, `row: -1`) - **Trigger:** The CSV file exceeds the 10 MiB payload limit. - **Resolution:** Split the payload into smaller files under 10 MiB. - **`TOO_MANY_ROWS`** (Batch, `row: -1`) - **Trigger:** The CSV file contains more data rows than the tenant's application limit. - **Resolution:** Split the payload into smaller files that stay within the tenant's application limit, or contact support to request a quota increase. - **`REQUIRED_FIELD_MISSING`** (Row, `row: N`) - **Trigger:** The `name` field is blank. - **Resolution:** Enter an application name in the specified row. - **`INVALID_ENUM`** (Row, `row: N`) - **Trigger:** A field contains a value that is not supported for the field's enumeration (for example, criticality, status, or type). - **Resolution:** Replace the value with a supported value, such as `Critical`, `ACTIVE`, or `SAAS`. - **`INVALID_URL`** (Row, `row: N`) - **Trigger:** A `criteriaValues` entry is not a valid URL when `filterType` is `REPOSITORY` or `ORGANIZATION`. - **Resolution:** Enter a complete `http://` or `https://` URL. - **`INVALID_CRITERIA_VALUE`** (Row, `row: N`) - **Trigger:** `criteriaValues` is empty, contains an empty value, or contains a value that is not in the expected format for the filter type. - **Resolution:** Correct the criteria values in the specified row. - **`INVALID_COMBINATION`** (Row, `row: N`) - **Trigger:** The `section`, `filterType`, and `provider` values are not a valid combination. - **Resolution:** Use a `filterType` and `provider` that are supported for the selected `section`. - **`TOO_MANY_TAGS`** (Row, `row: N`) - **Trigger:** The tags column contains more than seven tags. Each `key:value` pair counts as one tag. - **Resolution:** Reduce the number of tags to seven or fewer. - **`QUOTA_EXCEEDED`** (Batch, `row: -1`) - **Trigger:** Importing the file would cause the tenant to exceed its application limit. - **Resolution:** Delete unused applications from the tenant or contact support to request a quota increase. - **`INVALID_CSV_HEADERS`** (Batch, `row: -1`) - **Trigger:** The header row does not exactly match the template columns and column order. - **Resolution:** Download the latest CSV template using `GET /application/csv-template` endpoint. - **`INVALID_TAG_FORMAT`** (Row, `row: N`) - **Trigger:** A value in the `tags` column cannot be parsed. - **Resolution:** Format each tag as `key:value` and separate multiple tags with `|`.
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `CsvImportRequest`
Responses:
- 200: OK
  - `ImportApplicationsResponse`

Schemas:
- `CsvImportRequest` (object): Body for bulk CSV import. Pass the `CSVcontent` as a JSON string field.
  - Body for bulk CSV import. Pass the `CSVcontent` as a JSON string field.
  - `csvContent` (string, required): The full CSV content encoded as a UTF-8 string.
  - `fileName` (string): **Optional.** The original file name, used for logging and traceability. This field does not affect processing.
- `ImportApplicationsResponse` (object): Bulk import result, including overall status, row-level validation errors, skipped-row warnings, and the number of rows submitted for creation or update.
  - Bulk import result, including overall status, row-level validation errors, skipped-row warnings, and the number of rows submitted for creation or update.
  - `errorCount` (number double): Total number of validation errors detected across all rows.
  - `errors` (array of `ImportRowError`): Row-level validation errors (only the first 5 are reported).
  - `rowsToProcessCount` (number double): Number of rows submitted to the background job for creation or update. The number of applications created can be lower because rows with criteria values that do not match existing assets are not created.
  - `status` (`ImportStatus`)
  - `warningCount` (number double): Total number of rows skipped with a warning.
  - `warnings` (array of `ImportRowsWarning`): Warning details for rows skipped during the import. Each entry represents a warning code and lists all rows affected by that warning. Up to four warning entries are returned
- `ImportRowError` (object): An array of row-level validation errors. Returns up to five errors. An empty array indicates no errors.
  - An array of row-level validation errors. Returns up to five errors. An empty array indicates no errors.
  - `code` (string): A machine-readable error code describing the failure type.
  - `message` (string): Human-readable error message.
  - `row` (number double): The 1-based CSV row number where the error occurred. Global or file-level errors use -1.
- `ImportRowsWarning` (object): An array of row-level validation warnings.
  - An array of row-level validation warnings.
  - `code` (`ImportWarningCode`)
  - `message` (string): Human-readable error message.
  - `rows` (string): Affected CSV data rows, where 1 is the first row after the header. Consecutive rows are merged into ranges, for example, 2-4, 9. Up to 20 ranges are listed, followed by `and N more` when additional ranges exist.
- `ImportStatus` (string, enum: success, failed): The status of the request execution.
  - (string, enum: success, failed): The status of the request execution.
- `ImportWarningCode` (string, enum: DUPLICATE_ROW_IN_FILE, PARTIAL_DUPLICATE_IN_FILE, PARTIAL_KEY_CONFLICT, NO_CHANGES): Indicates the reason the rows were skipped.
  - (string, enum: DUPLICATE_ROW_IN_FILE, PARTIAL_DUPLICATE_IN_FILE, PARTIAL_KEY_CONFLICT, NO_CHANGES): Indicates the reason the rows were skipped.
