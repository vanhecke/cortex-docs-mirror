# Registry Onboarding
Applies to: XSIAM XDR CLOUD
src: xsiam-api/cloud-workload-protection/registry-onboarding, xdr-api/cloud-workload-protection/registry-onboarding, cortex-cloud-api/cloud-workload-protection/registry-onboarding

APIs for managing Registry Onboarding

## Create a registry connector

> Creates a new registry connector for  based on the provided details.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex.

Server: `https://api-yourfqdn`

Tag `Registry Onboarding`

**POST** `/public_api/v1/cwp/registry_onboarding/instances` (createUnmanagedRegistryConnectorPublicAPI)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `UnmanagedRegistryConnectorPublicAPIObject`
Responses:
- 201: Connector details have been stored successfully.
  - `connector_id` (string, required)
- 400: Client error
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `UnmanagedRegistryConnectorPublicAPIObject` (object)
  - `allow_static_ips` (boolean): *Optional*. Indicates whether static IP addresses are allowed.
  - `asset_scope_filters` (`FilterObject`)
  - `auth_token` (string, required): Token to authenticate the request.
  - `broker_id` (string): The broker ID.
  - `broker_type` ()
    - allOf:
      - `BrokerType`
  - `ca_certificate` (string): *Optional*. The CA certificate used for authentication.
  - `cloud_provider` (`Provider`)
  - `connector_id` (string): The connector ID.
  - `enabled` (boolean, default `true`): Indicates whether the connector is enabled.
  - `filter_type` (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
    - allOf:
      - `FilterType`
    - (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
  - `initial_scan_configuration` (`InitialScanConfiguration`, required)
  - `insecure_pull` (boolean, required): When set to `true`, allows image pulls from insecure registries.
  - `ip_identifier` (string): *Optional*. The identifier associated with the IP address.
  - `name` (string, required): Name of the registry connector.
  - `outpost_id` (string): The outpost ID.
  - `password` (string, required): The password for authentication.
  - `region` (string, required): Specifies the region to use for registry scanning. As a best practice, choose the region closest to your registry deployment to achieve the best scanning throughput and potentially reduce cloud costs.
  - `registry_type` (`RegistryType`)
  - `repository` (string): *Optional*. The repository used for image discovery.
  - `scanning_mode` (`ScanningMode`, required)
  - `tenant_id` (string): The tenant ID
  - `url` (string, required): The URL of the registry.
  - `username` (string, required): The username for authentication.
  - `vendor` (`Vendor`, required)
  - `vendor_specific_configuration` (`VendorSpecificConfig`)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `BrokerType` (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
  - (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `FilterType` (string, enum: INCLUDE, EXCLUDE)
  - (string, enum: INCLUDE, EXCLUDE)
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.
- `InitialScanConfiguration` (object)
  - `mode` (string, default `ALL`, enum: ALL, LATEST_TAG, TAGS_MODIFIED_DAYS): Specifies the initial scan configuration mode. * `ALL` — Scans all container images, including every tag, in all discovered repositories. * `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories. * `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.
  - `numDays` (integer): Number of days for the scan mode `lastNDays`
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `Provider` (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
  - (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)
- `RegistryType` (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
  - (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
- `ScanningMode` (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
  - (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.
- `Vendor` (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
  - (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
- `VendorSpecificConfig` (object): Vendor specific configuration options for scanning.
  - oneOf:
    - `GitlabSpecificConfig`
    - `DockerhubSpecificConfig`
    - `OpenShiftSpecificConfig`
  - (object): Vendor specific configuration options for scanning.

## Get a registry connector

> Retrieves a registry connector details using its unique ID.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex.

Server: `https://api-yourfqdn`

Tag `Registry Onboarding`

**GET** `/public_api/v1/cwp/registry_onboarding/instances/{connectorID}` (getUnmanagedRegistryConnectorPublicAPI)
Headers: `Authentication` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Connector details retrieved successfully.
  - `GetUnmanagedRegistryConnectorResponse`
- 404: Connector not found.
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error.
  - `PublicAPIErrorResponse`

Schemas:
- `GetUnmanagedRegistryConnectorResponse` (object)
  - `allow_static_ips` (boolean): *Optional*. Indicates whether static IP addresses are allowed.
  - `asset_scope_filters` (`FilterObject`)
  - `auth_token` (string): Authentication token used to authorize requests to the API.
  - `broker_id` (string): The broker ID.
  - `broker_type` ()
    - allOf:
      - `BrokerType`
  - `ca_certificate` (string): *Optional*. The CA certificate used for authentication.
  - `cloud_provider` (`Provider`)
  - `connector_id` (string): The connector ID.
  - `enabled` (boolean, default `true`): Indicates whether the connector is enabled.
  - `filter_type` (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
    - allOf:
      - `FilterType`
    - (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
  - `initial_scan_configuration` (`InitialScanConfiguration`)
  - `insecure_pull` (boolean): When set to `true`, allows image pulls from insecure registries.
  - `ip_identifier` (string): *Optional*. The identifier associated with the IP address.
  - `name` (string): The name of the registry connector.
  - `outpost_id` (string): The outpost ID.
  - `password` (string): The password for authentication.
  - `region` (string): The region of the connector.
  - `registry_type` (`RegistryType`)
  - `repository` (string): *Optional*. The repository used for image discovery.
  - `scanning_mode` (`ScanningMode`)
  - `tenant_id` (string): The tenant ID
  - `url` (string): The URL of the registry.
  - `username` (string): The username for authentication.
  - `vendor` (`Vendor`)
  - `vendor_specific_configuration` (`VendorSpecificConfig`)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `BrokerType` (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
  - (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `FilterType` (string, enum: INCLUDE, EXCLUDE)
  - (string, enum: INCLUDE, EXCLUDE)
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.
- `InitialScanConfiguration` (object)
  - `mode` (string, default `ALL`, enum: ALL, LATEST_TAG, TAGS_MODIFIED_DAYS): Specifies the initial scan configuration mode. * `ALL` — Scans all container images, including every tag, in all discovered repositories. * `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories. * `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.
  - `numDays` (integer): Number of days for the scan mode `lastNDays`
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `Provider` (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
  - (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)
- `RegistryType` (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
  - (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
- `ScanningMode` (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
  - (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.
- `Vendor` (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
  - (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
- `VendorSpecificConfig` (object): Vendor specific configuration options for scanning.
  - oneOf:
    - `GitlabSpecificConfig`
    - `DockerhubSpecificConfig`
    - `OpenShiftSpecificConfig`
  - (object): Vendor specific configuration options for scanning.

## Update a registry connector

> Updates the attributes of an existing registry connector identified by its unique ID.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex.

Server: `https://api-yourfqdn`

Tag `Registry Onboarding`

**PUT** `/public_api/v1/cwp/registry_onboarding/instances/{connectorID}` (modifyUnmanagedRegistryConnectorPublicAPI)
Headers: `Authentication` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json, required):
- `UnmanagedRegistryConnectorPublicAPIObject`
Responses:
- 204: Connector details have been updated successfully.
  - `connector_id` (string, required)
- 400: Client error
  - `PublicAPIErrorResponse`
- 404: Connector ID not found
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error
  - `PublicAPIErrorResponse`

Schemas:
- `UnmanagedRegistryConnectorPublicAPIObject` (object)
  - `allow_static_ips` (boolean): *Optional*. Indicates whether static IP addresses are allowed.
  - `asset_scope_filters` (`FilterObject`)
  - `auth_token` (string, required): Token to authenticate the request.
  - `broker_id` (string): The broker ID.
  - `broker_type` ()
    - allOf:
      - `BrokerType`
  - `ca_certificate` (string): *Optional*. The CA certificate used for authentication.
  - `cloud_provider` (`Provider`)
  - `connector_id` (string): The connector ID.
  - `enabled` (boolean, default `true`): Indicates whether the connector is enabled.
  - `filter_type` (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
    - allOf:
      - `FilterType`
    - (default `INCLUDE`): Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
  - `initial_scan_configuration` (`InitialScanConfiguration`, required)
  - `insecure_pull` (boolean, required): When set to `true`, allows image pulls from insecure registries.
  - `ip_identifier` (string): *Optional*. The identifier associated with the IP address.
  - `name` (string, required): Name of the registry connector.
  - `outpost_id` (string): The outpost ID.
  - `password` (string, required): The password for authentication.
  - `region` (string, required): Specifies the region to use for registry scanning. As a best practice, choose the region closest to your registry deployment to achieve the best scanning throughput and potentially reduce cloud costs.
  - `registry_type` (`RegistryType`)
  - `repository` (string): *Optional*. The repository used for image discovery.
  - `scanning_mode` (`ScanningMode`, required)
  - `tenant_id` (string): The tenant ID
  - `url` (string, required): The URL of the registry.
  - `username` (string, required): The username for authentication.
  - `vendor` (`Vendor`, required)
  - `vendor_specific_configuration` (`VendorSpecificConfig`)
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `AndConnectorNode` (object)
  - `AND` (array of `FilterObject`)
- `BrokerType` (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
  - (string, enum: BROKER_VM, BROKER_CLUSTER): Indicates the Broker VM type used by the Outpost.
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `ConnectorNode` (object)
  - oneOf:
    - `AndConnectorNode`
    - `OrConnectorNode`
  - (object)
- `DockerhubSpecificConfig` (object) DockerHub.: Properties of a Dockerhub connector.
  - Properties of a Dockerhub connector.
  - `repository` (string): *Optional*. The Docker Hub repository to scan.
- `FilterObject` () Asset Scope Filter.: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
  - oneOf:
    - `ConnectorNode`
    - `TerminalNode`
  - (): Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
- `FilterType` (string, enum: INCLUDE, EXCLUDE)
  - (string, enum: INCLUDE, EXCLUDE)
- `GitlabSpecificConfig` (object) GitLab.: Properties of a GitLab connector.
  - Properties of a GitLab connector.
  - `api_domain_name` (string): *Optional*. The API domain name to use for the scan.
  - `group_ids` (string): *Optional*. The group IDs to scan.
  - `project_ids` (string): *Optional*. The project IDs to scan.
- `InitialScanConfiguration` (object)
  - `mode` (string, default `ALL`, enum: ALL, LATEST_TAG, TAGS_MODIFIED_DAYS): Specifies the initial scan configuration mode. * `ALL` — Scans all container images, including every tag, in all discovered repositories. * `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories. * `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.
  - `numDays` (integer): Number of days for the scan mode `lastNDays`
- `OpenShiftSpecificConfig` (object) OpenShift.: Properties of an OpenShift connector.
  - Properties of an OpenShift connector.
  - `cluster_asset_id` (string): The asset ID associated with the cluster.
  - `cluster_asset_type_id` (string): The asset type ID of the cluster.
  - `cluster_id` (string): The unique identifier of the OpenShift cluster.
  - `cluster_name` (string): The name of the OpenShift cluster.
  - `cluster_realm` (string): The realm or environment in which the cluster resides.
- `OrConnectorNode` (object)
  - `OR` (array of `FilterObject`)
- `Provider` (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
  - (string, enum: AWS, GCP, AZURE): Specifies the cloud provider for the Cortex environment to use for registry scanning.
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)
- `RegistryType` (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
  - (string, enum: CLOUD_HOSTED, SELF_HOSTED): The type of registry.
- `ScanningMode` (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
  - (string, enum: CLOUD, OUTPOST, BROKER, NOT_APPLICABLE, KAPI): The scanning mode used by the connector
- `TerminalNode` (object)
  - `SEARCH_FIELD` (string): Defines the Field to be searched.
  - `SEARCH_TYPE` (string): Defines the comparison operator to use for this filter.
  - `SEARCH_VALUE` (string): Defines the value to be searched.
- `Vendor` (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
  - (string, enum: DOCKER, JFROG, SONATYPE, DOCKER_HUB, HARBOR, GITLAB_CONTAINER_REGISTRY, OPENSHIFT): Name of the registry vendor.
- `VendorSpecificConfig` (object): Vendor specific configuration options for scanning.
  - oneOf:
    - `GitlabSpecificConfig`
    - `DockerhubSpecificConfig`
    - `OpenShiftSpecificConfig`
  - (object): Vendor specific configuration options for scanning.

## Delete a registry connector

> Deletes a specific registry connector identified by its unique ID.\
> \
> \> \*\*Required license:\*\* \
> \>\
> \> Cortex.

Server: `https://api-yourfqdn`

Tag `Registry Onboarding`

**DELETE** `/public_api/v1/cwp/registry_onboarding/instances/{connectorID}` (deleteUnmanagedRegistryConnectorPublicAPI)
Headers: `Authentication` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 204: Connector deleted successfully.
- 404: Connector not found.
  - `PublicAPIErrorResponse`
- 500: Service had unexpected internal error.
  - `PublicAPIErrorResponse`

Schemas:
- `PublicAPIErrorResponse` (object)
  - `err_msg` (string, required): The error message
  - `metadata` (`PublicAPIErrorMetadata`, required)
- `Code` (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
  - (string, enum: BAD_REQUEST, INTERNAL_ERROR, NOT_FOUND, FORBIDDEN): A short, programmatically safe string indicating the error code reported
- `PublicAPIErrorMetadata` (object): Details for the PublicAPIError
  - Details for the PublicAPIError
  - `code` (`Code`, required)
