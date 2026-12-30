# CIEM

Path: Cortex XSIAM APIs > Cloud Infrastructure Entitlement Management (CIEM) > CIEM
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/cloud-infrastructure-entitlement-management-ciem/ciem
Part: 5 of 5
## Retrieve the identities that can access a destination resource

> Retrieves access data for a specific destination cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this resource is the target, mapping out every identity that holds access to it.\
> \
> Use this endpoint to answer "who has access to this resource?". Typical destination assets are storage, data, and compute resources (for example, `AWS::S3::Bucket`), and the identities returned include both human users and non-human identities such as service accounts.\
> \
> Supports optional filtering, sorting, and pagination via an optional request body and query parameter.\
> \
> **Required license:** Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.

```yaml
paths:
  "/public_api/ciem/v1/access/destination/{destination_uai}":
    get:
      summary: Retrieve the identities that can access a destination resource
      operationId: ciemAccessGetByDestination
      description: |-
        Retrieves access data for a specific destination cloud resource, identified by its Unique Asset Identifier (UAI). Returns all access entries where this resource is the target, mapping out every identity that holds access to it.

        Use this endpoint to answer "who has access to this resource?". Typical destination assets are storage, data, and compute resources (for example, `AWS::S3::Bucket`), and the identities returned include both human users and non-human identities such as service accounts.

        Supports optional filtering, sorting, and pagination via an optional request body and query parameter.

        **Required license:** Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM license that has the Cloud Posture Security or Cloud Runtime Security add-on.
      tags:
      - CIEM
      parameters:
      - name: destination_uai
        in: path
        description: The Unique Asset Identifier (UAI) of the destination cloud resource whose inbound access you want to retrieve.
        required: true
        schema:
          type: string
      - name: next_page_token
        in: query
        description: Base64-encoded pagination token from a previous response to fetch the next page of results.
        required: false
        schema:
          type: string
      - in: header
        name: x-xdr-auth-id
        schema:
          type: string
        required: true
        description: "{api_key_id}"
      - in: header
        name: Authorization
        schema:
          type: string
        required: true
        description: "{api_key}"
      - in: header
        name: Content-Type
        schema:
          type: string
          enum:
          - application/json
        required: true
        description: Specifies the request body format.
      requestBody:
        required: false
        description: Optional request body for filtering and sorting results.
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/CiemAccessGetRequest"
      responses:
        '200':
          description: Successful response with access details for the specified destination.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/CiemAccessGetResponse"
        '400':
          description: Bad Request. Invalid parameters or pagination token.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '401':
          description: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '403':
          description: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '404':
          description: Not Found. The specified destination UAI does not exist.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '429':
          description: Too Many Requests. The request rate limit has been exceeded.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '500':
          description: Internal server error. A unified status for API communication type errors.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '502':
          description: Bad Gateway. The server received an invalid response from an upstream server.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
        '503':
          description: Service Unavailable. The service is temporarily unavailable.
          content:
            application/json:
              schema:
                "$ref": "#/components/schemas/ErrorResponse"
components:
  schemas:
    CiemAccessGetRequest:
      type: object
      description: Optional request body for CIEM access GET endpoints, supporting filtering and sorting.
      properties:
        filter:
          type: object
          description: Optional filters to apply to the results.
          properties:
            AND:
              type: array
              description: A list of filter conditions combined with AND logic.
              items:
                "$ref": "#/components/schemas/GetFilterObject"
        sort:
          type: array
          description: Optional sorting criteria for the results. The sort array is passed through as-is to the underlying Cortex Platform data endpoint.
          items:
            "$ref": "#/components/schemas/SortObject"
          minItems: 1
          maxItems: 1
    GetFilterObject:
      type: object
      description: Filter object for the CIEM access GET endpoints.
      required:
      - SEARCH_FIELD
      - SEARCH_TYPE
      - SEARCH_VALUE
      properties:
        SEARCH_FIELD:
          type: string
          description: Identifies the field to filter.
          enum:
          - access_levels
          - account_access_transformed
          - dest_cloud_account_id
          - dest_cloud_account_name
          - dest_cloud_region
          - dest_cloud_resource_id
          - dest_cloud_resource_name
          - dest_cloud_resource_type
          - dest_cloud_resource_uai
          - dest_cloud_service_name
          - destCategory
          - destination_access_labels
          - excessive_policies_count
          - grantedby_cloud_entity_id
          - grantedby_cloud_entity_name
          - grantedby_cloud_entity_type
          - grantedby_cloud_entity_uai
          - granterCategory
          - last_used
          - permission_scope
          - source_cloud_account_id
          - source_cloud_account_is_vendor
          - source_cloud_account_name
          - source_cloud_region
          - source_cloud_resource_id
          - source_cloud_resource_name
          - source_cloud_resource_type
          - source_cloud_resource_uai
          - source_cloud_service_name
          - sourceCategory
          - sourceVendorName
          - unused_actions_count
        SEARCH_TYPE:
          type: string
          description: |-
            Identifies the comparison operator you want to use for this filter. Valid values are:
            - `EQ`
          enum:
          - EQ
        SEARCH_VALUE:
          type: string
          description: Value that this filter must match.
    SortObject:
      type: object
      required:
      - field
      - order
      properties:
        field:
          type: string
          description: The field to sort by.
          enum:
          - account_access_transformed
          - dest_cloud_account_id
          - dest_cloud_account_name
          - dest_cloud_resource_id
          - dest_cloud_resource_name
          - dest_cloud_resource_type
          - dest_cloud_resource_uai
          - dest_cloud_service_name
          - excessive_policies_count
          - grantedby_cloud_entity_id
          - grantedby_cloud_entity_name
          - grantedby_cloud_entity_type
          - grantedby_cloud_entity_uai
          - is_last_access_supported
          - last_used
          - permission_scope
          - source_cloud_account_id
          - source_cloud_account_is_vendor
          - source_cloud_account_name
          - source_cloud_resource_id
          - source_cloud_resource_name
          - source_cloud_resource_type
          - source_cloud_resource_uai
          - source_cloud_service_name
          - unused_actions_count
        order:
          type: string
          description: The sort order.
          enum:
          - ASC
          - DESC
    CiemAccessGetResponse:
      type: object
      description: Response object for CIEM access GET endpoints.
      properties:
        FILTER_COUNT:
          type: integer
          description: The number of results matching the applied filters.
          format: int32
        TOTAL_COUNT:
          type: integer
          description: The total number of available access records.
          format: int32
        DATA:
          type: array
          description: An array of access entries matching the specified UAI.
          items:
            "$ref": "#/components/schemas/CiemAccessGetEntry"
        metadata:
          type: object
          description: Pagination metadata. The `next_page_token` field is present only when additional pages are available.
          properties:
            next_page_token:
              type: string
              description: A base64-encoded token to retrieve the next page of results. Absent on the last page.
    CiemAccessGetEntry:
      type: object
      description: Represents a single access entry returned by the CIEM access GET endpoints.
      properties:
        source_cloud_resource_name:
          type: string
          description: Name of the source cloud resource
        source_cloud_resource_id:
          type: string
          description: Source cloud resource ID
        source_cloud_resource_uai:
          type: string
          description: Source cloud resource UAI
        source_cloud_resource_type:
          type: string
          description: Type of the source cloud resource
        source_cloud_service_name:
          type: string
          description: Name of the source cloud service
        source_cloud_region:
          type: string
          description: Source cloud region
        sourceCategory:
          type: string
          description: |-
            Category of the source entity. Valid values include:
            - `Human`: All cloud, identity provider (IdP), and platform users.
            - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions.
            - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts.
            - `IAM Group`: IAM group, which is a collection of IAM users.
            - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
          enum:
          - Human
          - Non-human
          - Cloud Service Account
          - IAM Group
          - IAM Policy
        source_grouping_value:
          type: string
          description: Grouping value for the source entity. For internal use; not intended for external consumption.
        source_cloud_account_id:
          type: string
          description: Source cloud account ID
        source_cloud_account_name:
          type: string
          description: Name of the source cloud account
        source_cloud_account_is_vendor:
          type: boolean
          description: Indicates if the source account is a known vendor
        sourceVendorName:
          type: string
          description: Name of the source vendor
        dest_cloud_account_id:
          type: string
          description: Destination cloud account ID
        dest_cloud_account_name:
          type: string
          description: Name of the destination cloud account
        dest_cloud_resource_name:
          type: string
          description: Name of the destination cloud resource
        dest_cloud_resource_id:
          type: string
          description: Destination cloud resource ID
        dest_cloud_resource_uai:
          type: string
          description: Destination cloud resource UAI
        dest_cloud_resource_type:
          type: string
          description: Type of the destination cloud resource
        dest_cloud_service_name:
          type: string
          description: Name of the destination cloud service
        dest_cloud_region:
          type: string
          description: Destination cloud region
        destCategory:
          type: string
          description: |-
            Category of the destination entity. Valid values include:
            - `Human`: All cloud, identity provider (IdP), and platform users.
            - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions.
            - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts.
            - `IAM Group`: IAM group, which is a collection of IAM users.
            - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
          enum:
          - Human
          - Non-human
          - Cloud Service Account
          - IAM Group
          - IAM Policy
        dest_grouping_value:
          type: string
          description: Grouping value for the destination entity. For internal use; not intended for external consumption.
        destination_access_labels:
          type: array
          description: Labels describing access to data
          items:
            type: string
        grantedby_cloud_entity_name:
          type: string
          description: Name of the cloud entity that granted access
        grantedby_cloud_entity_id:
          type: string
          description: Granted by cloud entity ID
        grantedby_cloud_entity_uai:
          type: string
          description: Granted by cloud entity UAI
        grantedby_cloud_entity_type:
          type: string
          description: Type of the cloud entity that granted access
        granterCategory:
          type: string
          description: |-
            Category of the granter entity. Valid values include:
            - `Human`: All cloud, identity provider (IdP), and platform users.
            - `Non-human`: Machine identities that can assume permissions and perform cloud Identity and Access Management (IAM) actions such as VMs and functions.
            - `Cloud Service Account`: A category unifying AWS roles, Microsoft Azure service accounts and managed identities, and GCP service accounts.
            - `IAM Group`: IAM group, which is a collection of IAM users.
            - `IAM Policy`: Permission documents, such as AWS policies, Azure roles, and GCP roles.
          enum:
          - Human
          - Non-human
          - Cloud Service Account
          - IAM Group
          - IAM Policy
        granter_grouping_value:
          type: string
          description: Grouping value for the granter entity. For internal use; not intended for external consumption.
        access_levels:
          type: array
          description: Access levels granted
          items:
            type: string
        actions:
          type: object
          description: Map of access levels to their permitted actions. Each key is an access level name, and the value is an array of action strings within that access level.
          additionalProperties:
            type: array
            items:
              type: string
        actions_count:
          type: integer
          description: Total number of actions
        last_used:
          type: string
          format: date-time
          description: Timestamp of when access was last used
        account_access_transformed:
          type: string
          description: Transformed account access details
        permission_scope:
          type: string
          description: Scope of the permission
        excessive_policies_count:
          type: integer
          description: Number of excessive policies
        unused_actions_count:
          type: integer
          description: Number of unused actions
        is_last_access_supported:
          type: boolean
          description: Indicates if last access tracking is supported
    ErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
            err_msg:
              type: string
            err_extra:
              type: object
              properties:
                err_msg:
                  type: string
```
