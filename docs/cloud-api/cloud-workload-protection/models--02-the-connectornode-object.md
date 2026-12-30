# Models

Path: Cortex Cloud APIs > Cloud Workload Protection > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/models
Part: 2 of 9
## The ConnectorNode object

```yaml
components:
  schemas:
    ConnectorNode:
      type: object
      oneOf:
      - "$ref": "#/components/schemas/AndConnectorNode"
      - "$ref": "#/components/schemas/OrConnectorNode"
      description: ''
    AndConnectorNode:
      type: object
      properties:
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    FilterObject:
      oneOf:
      - "$ref": "#/components/schemas/ConnectorNode"
      - "$ref": "#/components/schemas/TerminalNode"
      title: Asset Scope Filter
      description: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
    OrConnectorNode:
      type: object
      properties:
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    TerminalNode:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the Field to be searched.
        SEARCH_TYPE:
          type: string
          description: 'Defines the comparison operator to use for this filter. '
        SEARCH_VALUE:
          type: string
          description: Defines the value to be searched.
```

## The AndConnectorNode object

```yaml
components:
  schemas:
    AndConnectorNode:
      type: object
      properties:
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    FilterObject:
      oneOf:
      - "$ref": "#/components/schemas/ConnectorNode"
      - "$ref": "#/components/schemas/TerminalNode"
      title: Asset Scope Filter
      description: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
    ConnectorNode:
      type: object
      oneOf:
      - "$ref": "#/components/schemas/AndConnectorNode"
      - "$ref": "#/components/schemas/OrConnectorNode"
      description: ''
    OrConnectorNode:
      type: object
      properties:
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    TerminalNode:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the Field to be searched.
        SEARCH_TYPE:
          type: string
          description: 'Defines the comparison operator to use for this filter. '
        SEARCH_VALUE:
          type: string
          description: Defines the value to be searched.
```

## The OrConnectorNode object

```yaml
components:
  schemas:
    OrConnectorNode:
      type: object
      properties:
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    FilterObject:
      oneOf:
      - "$ref": "#/components/schemas/ConnectorNode"
      - "$ref": "#/components/schemas/TerminalNode"
      title: Asset Scope Filter
      description: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
    ConnectorNode:
      type: object
      oneOf:
      - "$ref": "#/components/schemas/AndConnectorNode"
      - "$ref": "#/components/schemas/OrConnectorNode"
      description: ''
    AndConnectorNode:
      type: object
      properties:
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    TerminalNode:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the Field to be searched.
        SEARCH_TYPE:
          type: string
          description: 'Defines the comparison operator to use for this filter. '
        SEARCH_VALUE:
          type: string
          description: Defines the value to be searched.
```

## The TerminalNode object

```yaml
components:
  schemas:
    TerminalNode:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the Field to be searched.
        SEARCH_TYPE:
          type: string
          description: 'Defines the comparison operator to use for this filter. '
        SEARCH_VALUE:
          type: string
          description: Defines the value to be searched.
```

## The VendorSpecificConfig object

```yaml
components:
  schemas:
    VendorSpecificConfig:
      type: object
      description: Vendor specific configuration options for scanning.
      oneOf:
      - "$ref": "#/components/schemas/GitlabSpecificConfig"
      - "$ref": "#/components/schemas/DockerhubSpecificConfig"
      - "$ref": "#/components/schemas/OpenShiftSpecificConfig"
      title: ''
    GitlabSpecificConfig:
      type: object
      description: Properties of a GitLab connector.
      properties:
        group_ids:
          type: string
          description: "*Optional*. The group IDs to scan."
        project_ids:
          type: string
          description: "*Optional*. The project IDs to scan."
        api_domain_name:
          type: string
          description: "*Optional*. The API domain name to use for the scan."
      title: GitLab
    DockerhubSpecificConfig:
      type: object
      description: Properties of a Dockerhub connector.
      properties:
        repository:
          type: string
          description: "*Optional*. The Docker Hub repository to scan."
      title: DockerHub
    OpenShiftSpecificConfig:
      type: object
      description: Properties of an OpenShift connector.
      properties:
        cluster_id:
          type: string
          description: The unique identifier of the OpenShift cluster.
        cluster_name:
          type: string
          description: The name of the OpenShift cluster.
        cluster_asset_id:
          type: string
          description: The asset ID associated with the cluster.
        cluster_asset_type_id:
          type: string
          description: The asset type ID of the cluster.
        cluster_realm:
          type: string
          description: The realm or environment in which the cluster resides.
      title: OpenShift
```

## The OpenShiftSpecificConfig object

```yaml
components:
  schemas:
    OpenShiftSpecificConfig:
      type: object
      description: Properties of an OpenShift connector.
      properties:
        cluster_id:
          type: string
          description: The unique identifier of the OpenShift cluster.
        cluster_name:
          type: string
          description: The name of the OpenShift cluster.
        cluster_asset_id:
          type: string
          description: The asset ID associated with the cluster.
        cluster_asset_type_id:
          type: string
          description: The asset type ID of the cluster.
        cluster_realm:
          type: string
          description: The realm or environment in which the cluster resides.
      title: OpenShift
```

## The DockerhubSpecificConfig object

```yaml
components:
  schemas:
    DockerhubSpecificConfig:
      type: object
      description: Properties of a Dockerhub connector.
      properties:
        repository:
          type: string
          description: "*Optional*. The Docker Hub repository to scan."
      title: DockerHub
```

## The GitlabSpecificConfig object

```yaml
components:
  schemas:
    GitlabSpecificConfig:
      type: object
      description: Properties of a GitLab connector.
      properties:
        group_ids:
          type: string
          description: "*Optional*. The group IDs to scan."
        project_ids:
          type: string
          description: "*Optional*. The project IDs to scan."
        api_domain_name:
          type: string
          description: "*Optional*. The API domain name to use for the scan."
      title: GitLab
```

## The InitialScanConfiguration object

```yaml
components:
  schemas:
    InitialScanConfiguration:
      type: object
      title: Initial Scan Configuration
      properties:
        mode:
          type: string
          description: "Specifies the initial scan configuration mode.\n \n* `ALL` — Scans all container images, including every tag, in all discovered repositories.\n* `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories.\n* `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.\n"
          enum:
          - ALL
          - LATEST_TAG
          - TAGS_MODIFIED_DAYS
          default: ALL
        numDays:
          type: integer
          description: Number of days for the scan mode `lastNDays`
```

## The Vendor object

```yaml
components:
  schemas:
    Vendor:
      type: string
      enum:
      - DOCKER
      - JFROG
      - SONATYPE
      - DOCKER_HUB
      - HARBOR
      - GITLAB_CONTAINER_REGISTRY
      - OPENSHIFT
      description: Name of the registry vendor.
      title: Vendor
```

## The ScanningMode object

```yaml
components:
  schemas:
    ScanningMode:
      type: string
      enum:
      - CLOUD
      - OUTPOST
      - BROKER
      - NOT_APPLICABLE
      - KAPI
      description: The scanning mode used by the connector
```

## The Provider object

```yaml
components:
  schemas:
    Provider:
      type: string
      enum:
      - AWS
      - GCP
      - AZURE
      description: Specifies the cloud provider for the Cortex environment to use for registry scanning.
```

## The RegistryType object

```yaml
components:
  schemas:
    RegistryType:
      type: string
      enum:
      - CLOUD_HOSTED
      - SELF_HOSTED
      description: The type of registry.
```

## The BrokerType object

```yaml
components:
  schemas:
    BrokerType:
      type: string
      enum:
      - BROKER_VM
      - BROKER_CLUSTER
      description: Indicates the Broker VM type used by the Outpost.
```

## The FilterType object

```yaml
components:
  schemas:
    FilterType:
      type: string
      enum:
      - INCLUDE
      - EXCLUDE
```

## The PublicAPIErrorMetadata object

```yaml
components:
  schemas:
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

## The PublicAPIErrorResponse object

```yaml
components:
  schemas:
    PublicAPIErrorResponse:
      type: object
      required:
      - err_msg
      - metadata
      properties:
        err_msg:
          type: string
          description: The error message
        metadata:
          "$ref": "#/components/schemas/PublicAPIErrorMetadata"
    PublicAPIErrorMetadata:
      type: object
      description: Details for the PublicAPIError
      properties:
        code:
          "$ref": "#/components/schemas/Code"
      required:
      - code
    Code:
      type: string
      description: A short, programmatically safe string indicating the error code reported
      enum:
      - BAD_REQUEST
      - INTERNAL_ERROR
      - NOT_FOUND
      - FORBIDDEN
```

## The UnmanagedRegistryConnectorPublicAPIObject object

```yaml
components:
  schemas:
    UnmanagedRegistryConnectorPublicAPIObject:
      type: object
      required:
      - vendor
      - name
      - url
      - username
      - password
      - auth_token
      - scanning_mode
      - region
      - insecure_pull
      - initial_scan_configuration
      properties:
        connector_id:
          type: string
          description: The connector ID.
        vendor:
          "$ref": "#/components/schemas/Vendor"
        name:
          type: string
          description: Name of the registry connector.
        enabled:
          type: boolean
          description: Indicates whether the connector is enabled.
          default: true
        url:
          type: string
          description: The URL of the registry.
        username:
          type: string
          description: The username for authentication.
        password:
          type: string
          description: The password for authentication.
        auth_token:
          type: string
          description: Token to authenticate the request.
        scanning_mode:
          "$ref": "#/components/schemas/ScanningMode"
        cloud_provider:
          "$ref": "#/components/schemas/Provider"
        outpost_id:
          type: string
          description: The outpost ID.
        region:
          type: string
          description: Specifies the region to use for registry scanning. As a best practice, choose the region closest to your registry deployment to achieve the best scanning throughput and potentially reduce cloud costs.
        insecure_pull:
          type: boolean
          description: When set to `true`, allows image pulls from insecure registries.
        ca_certificate:
          type: string
          description: "*Optional*. The CA certificate used for authentication."
        repository:
          type: string
          description: "*Optional*. The repository used for image discovery."
        initial_scan_configuration:
          "$ref": "#/components/schemas/InitialScanConfiguration"
        allow_static_ips:
          type: boolean
          description: "*Optional*. Indicates whether static IP addresses are allowed."
        ip_identifier:
          type: string
          description: "*Optional*. The identifier associated with the IP address."
        asset_scope_filters:
          "$ref": "#/components/schemas/FilterObject"
        registry_type:
          "$ref": "#/components/schemas/RegistryType"
        tenant_id:
          type: string
          description: The tenant ID
        broker_type:
          allOf:
          - "$ref": "#/components/schemas/BrokerType"
        broker_id:
          type: string
          description: The broker ID.
        filter_type:
          allOf:
          - "$ref": "#/components/schemas/FilterType"
          description: Controls whether `asset_scope_filters` act as an inclusion or exclusion filter.
          default: INCLUDE
        vendor_specific_configuration:
          "$ref": "#/components/schemas/VendorSpecificConfig"
    Vendor:
      type: string
      enum:
      - DOCKER
      - JFROG
      - SONATYPE
      - DOCKER_HUB
      - HARBOR
      - GITLAB_CONTAINER_REGISTRY
      - OPENSHIFT
      description: Name of the registry vendor.
      title: Vendor
    ScanningMode:
      type: string
      enum:
      - CLOUD
      - OUTPOST
      - BROKER
      - NOT_APPLICABLE
      - KAPI
      description: The scanning mode used by the connector
    Provider:
      type: string
      enum:
      - AWS
      - GCP
      - AZURE
      description: Specifies the cloud provider for the Cortex environment to use for registry scanning.
    InitialScanConfiguration:
      type: object
      title: Initial Scan Configuration
      properties:
        mode:
          type: string
          description: "Specifies the initial scan configuration mode.\n \n* `ALL` — Scans all container images, including every tag, in all discovered repositories.\n* `LATEST_TAG` — Scans only images tagged as `latest` in all discovered repositories.\n* `TAGS_MODIFIED_DAYS` — Scans images in each repository modified within the last *X* days, where *X* is set via an argument. You can select a range of up to 90 days for the scan.\n"
          enum:
          - ALL
          - LATEST_TAG
          - TAGS_MODIFIED_DAYS
          default: ALL
        numDays:
          type: integer
          description: Number of days for the scan mode `lastNDays`
    FilterObject:
      oneOf:
      - "$ref": "#/components/schemas/ConnectorNode"
      - "$ref": "#/components/schemas/TerminalNode"
      title: Asset Scope Filter
      description: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
    ConnectorNode:
      type: object
      oneOf:
      - "$ref": "#/components/schemas/AndConnectorNode"
      - "$ref": "#/components/schemas/OrConnectorNode"
      description: ''
    AndConnectorNode:
      type: object
      properties:
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    OrConnectorNode:
      type: object
      properties:
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    TerminalNode:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the Field to be searched.
        SEARCH_TYPE:
          type: string
          description: 'Defines the comparison operator to use for this filter. '
        SEARCH_VALUE:
          type: string
          description: Defines the value to be searched.
    RegistryType:
      type: string
      enum:
      - CLOUD_HOSTED
      - SELF_HOSTED
      description: The type of registry.
    BrokerType:
      type: string
      enum:
      - BROKER_VM
      - BROKER_CLUSTER
      description: Indicates the Broker VM type used by the Outpost.
    FilterType:
      type: string
      enum:
      - INCLUDE
      - EXCLUDE
    VendorSpecificConfig:
      type: object
      description: Vendor specific configuration options for scanning.
      oneOf:
      - "$ref": "#/components/schemas/GitlabSpecificConfig"
      - "$ref": "#/components/schemas/DockerhubSpecificConfig"
      - "$ref": "#/components/schemas/OpenShiftSpecificConfig"
      title: ''
    GitlabSpecificConfig:
      type: object
      description: Properties of a GitLab connector.
      properties:
        group_ids:
          type: string
          description: "*Optional*. The group IDs to scan."
        project_ids:
          type: string
          description: "*Optional*. The project IDs to scan."
        api_domain_name:
          type: string
          description: "*Optional*. The API domain name to use for the scan."
      title: GitLab
    DockerhubSpecificConfig:
      type: object
      description: Properties of a Dockerhub connector.
      properties:
        repository:
          type: string
          description: "*Optional*. The Docker Hub repository to scan."
      title: DockerHub
    OpenShiftSpecificConfig:
      type: object
      description: Properties of an OpenShift connector.
      properties:
        cluster_id:
          type: string
          description: The unique identifier of the OpenShift cluster.
        cluster_name:
          type: string
          description: The name of the OpenShift cluster.
        cluster_asset_id:
          type: string
          description: The asset ID associated with the cluster.
        cluster_asset_type_id:
          type: string
          description: The asset type ID of the cluster.
        cluster_realm:
          type: string
          description: The realm or environment in which the cluster resides.
      title: OpenShift
```

