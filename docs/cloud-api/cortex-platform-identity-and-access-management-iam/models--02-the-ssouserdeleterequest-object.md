# Models

Path: Cortex Cloud APIs > Cortex Platform Identity and Access Management (IAM) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/models
Part: 2 of 4
## The SsoUserDeleteRequest object

```yaml
components:
  schemas:
    SsoUserDeleteRequest:
      type: object
      description: Request body for deleting an SSO user.
      additionalProperties: false
      required:
      - user_email
      properties:
        user_email:
          type: string
          format: email
          minLength: 1
          maxLength: 256
          description: Email address of the SSO user. Must be a valid email address. Case-insensitive.
```

## The SsoUserGroup object

```yaml
components:
  schemas:
    SsoUserGroup:
      type: object
      properties:
        group_id:
          type: string
          description: Unique identifier of the user group.
        group_name:
          type: string
          description: Name of the user group.
```

## The SsoUser object

```yaml
components:
  schemas:
    SsoUser:
      type: object
      properties:
        user_email:
          type: string
          format: email
          description: Email address of the user (lowercase).
        user_first_name:
          type: string
          description: First name of the user.
        user_last_name:
          type: string
          description: Last name of the user.
        role_id:
          type: string
          nullable: true
          description: ID of the role assigned directly to the user (as sent in the request), or null if the role is inherited only from user groups.
        user_type:
          type: string
          description: Type of the user.
        groups:
          type: array
          items:
            "$ref": "#/components/schemas/SsoUserGroup"
          description: Lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).
    SsoUserGroup:
      type: object
      properties:
        group_id:
          type: string
          description: Unique identifier of the user group.
        group_name:
          type: string
          description: Name of the user group.
```

## The SsoUserCreateResponse object

```yaml
components:
  schemas:
    SsoUserCreateResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - user
          properties:
            user:
              "$ref": "#/components/schemas/SsoUser"
    SsoUser:
      type: object
      properties:
        user_email:
          type: string
          format: email
          description: Email address of the user (lowercase).
        user_first_name:
          type: string
          description: First name of the user.
        user_last_name:
          type: string
          description: Last name of the user.
        role_id:
          type: string
          nullable: true
          description: ID of the role assigned directly to the user (as sent in the request), or null if the role is inherited only from user groups.
        user_type:
          type: string
          description: Type of the user.
        groups:
          type: array
          items:
            "$ref": "#/components/schemas/SsoUserGroup"
          description: Lists only the groups you specified in `user_groups`, not any parent groups the user belongs to through nesting. To see every group the user belongs to, use Get User (`GET /platform/iam/v1/user/{user_email}`).
    SsoUserGroup:
      type: object
      properties:
        group_id:
          type: string
          description: Unique identifier of the user group.
        group_name:
          type: string
          description: Name of the user group.
```

## The SsoUserDeleteResponse object

```yaml
components:
  schemas:
    SsoUserDeleteResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - message
          properties:
            message:
              type: string
              description: Success confirmation message.
```

## The ErrorResponse object

```yaml
components:
  schemas:
    ErrorResponse:
      type: object
      required:
      - reply
      properties:
        reply:
          type: object
          required:
          - err_code
          - err_msg
          properties:
            err_code:
              type: integer
              description: Error code; equals the HTTP status code.
            err_msg:
              type: string
              description: Error message.
            err_extra:
              type: string
              nullable: true
              description: Additional details about the error.
```

## The Role object

```yaml
components:
  schemas:
    Role:
      type: object
      properties:
        role_id:
          type: string
          description: The unique identifier for the role
        pretty_name:
          type: string
          description: The display name for the role
        description:
          type: string
          description: A description of the role's purpose and permissions
          nullable: true
        is_custom:
          type: boolean
          description: Indicates if the role is a custom role (true) or a predefined system role (false)
        created_by:
          type: string
          description: The user or system that created the role
        created_ts:
          type: integer
          description: The timestamp when the role was created
          nullable: true
        updated_ts:
          type: integer
          description: The timestamp when the role was last updated
          nullable: true
      required:
      - role_id
      - pretty_name
      - description
      - is_custom
      - created_by
      - created_ts
      - updated_ts
```

## The RoleCreateRequest object

```yaml
components:
  schemas:
    RoleCreateRequest:
      type: object
      description: Request object for creating a new role
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The data required to create a new role
          required:
          - component_permissions
          - pretty_name
          properties:
            component_permissions:
              type: array
              items:
                type: string
              description: List of component permissions for the role. Possible values can be found by using the permission configs API and referring to the `rbac_permissions` field.
              minItems: 1
            dataset_permissions:
              type: array
              items:
                type: object
              description: 'Optional list of dataset permissions. This must be a list of JSONs. The layout for this JSON can be found under the ''DatasetPermission'' schema . Note: possible dataset values can be found by using the permission configs API and referring to the `datasetGroups` field.'
              nullable: true
            pretty_name:
              type: string
              description: Name of the role
              minLength: 1
            description:
              type: string
              description: Optional description of the role
              nullable: true
      additionalProperties: false
```

## The UserGroupCreateRequest object

```yaml
components:
  schemas:
    UserGroupCreateRequest:
      type: object
      description: Request object for creating a new user group
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The data required to create a new user group
          required:
          - group_name
          properties:
            group_name:
              type: string
              description: The unique name for the user group
              minLength: 1
            role_id:
              type: string
              description: The unique identifier of the role to assign to this group
              nullable: true
            description:
              type: string
              description: A brief description of the user group's purpose
              nullable: true
            users:
              type: array
              items:
                type: string
              description: A list of user email addresses to add to the group
              nullable: true
            nested_group_ids:
              type: array
              items:
                type: string
              description: A list of unique identifiers of child groups to nest in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
              nullable: true
            idp_groups:
              type: array
              items:
                type: string
              description: A list of identity provider (IdP) group names to associate with this group
              nullable: true
      additionalProperties: false
```

## The UserGroupEditRequest object

```yaml
components:
  schemas:
    UserGroupEditRequest:
      type: object
      description: Request object for editing an existing user group
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The data fields to update for the user group
          properties:
            group_name:
              type: string
              description: The new name for the user group
              nullable: true
            role_id:
              type: string
              description: The unique identifier of the new role to assign to this group
              nullable: true
            description:
              type: string
              description: The updated description for the user group
              nullable: true
            users:
              type: array
              items:
                type: string
              description: The updated list of user email addresses for the group
              nullable: true
            nested_group_ids:
              type: array
              items:
                type: string
              description: The updated list of unique identifiers of child groups nested in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
              nullable: true
            idp_groups:
              type: array
              items:
                type: string
              description: The updated list of associated identity provider (IdP) group names
              nullable: true
      additionalProperties: false
```

## The ScopeEditRequest object

```yaml
components:
  schemas:
    ScopeEditRequest:
      type: object
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: Scope configuration data to update
          properties:
            assets:
              "$ref": "#/components/schemas/AssetsScopeRequest"
            datasets_rows:
              "$ref": "#/components/schemas/DatasetsRowsScope"
            endpoints:
              "$ref": "#/components/schemas/EndpointsScopeRequest"
            cases_issues:
              "$ref": "#/components/schemas/CasesIssuesScopeRequest"
      additionalProperties: false
    AssetsScopeRequest:
      type: object
      description: Asset scope configuration for request payloads
      properties:
        mode:
          type: string
          description: Access mode for assets. Use 'scope' to limit access to specific asset groups, 'see_all' for full access, or 'no_scope' for no access
          enum:
          - no_scope
          - see_all
          - scope
        asset_group_ids:
          type: array
          description: List of asset group IDs when configuring scope (used in PUT requests)
          items:
            type: integer
    DatasetsRowsScope:
      type: object
      description: Dataset rows scope configuration for row-level data access filtering. Only available on XSIAM tenants with the dataset scope feature enabled. When the feature is enabled, this field is mandatory in scope edit requests.
      properties:
        default_filter_mode:
          type: string
          description: Default behavior for datasets not explicitly listed in filters. 'no_scope' means no access to unlisted datasets, 'see_all' means full access to unlisted datasets
          enum:
          - no_scope
          - see_all
        filters:
          type: array
          description: List of dataset-specific filters to apply row-level access control
          items:
            "$ref": "#/components/schemas/DatasetFilter"
    DatasetFilter:
      type: object
      description: Row-level filter for a specific dataset
      required:
      - dataset
      - filter
      properties:
        dataset:
          type: string
          description: Name of the dataset to apply the filter to
        filter:
          type: string
          description: Filter expression to limit data access (e.g., '_collector_name = collector_1')
    EndpointsScopeRequest:
      type: object
      description: Endpoint scope configuration for request payloads
      properties:
        endpoint_groups:
          "$ref": "#/components/schemas/EndpointGroupsScopeRequest"
        endpoint_tags:
          "$ref": "#/components/schemas/EndpointTagsScopeRequest"
    EndpointGroupsScopeRequest:
      type: object
      description: Endpoint groups scope configuration for requests
      properties:
        mode:
          type: string
          description: Access mode for endpoint groups
          enum:
          - no_scope
          - see_all
          - scope
          - any
        names:
          type: array
          description: List of endpoint group names when configuring scope
          items:
            type: string
    EndpointTagsScopeRequest:
      type: object
      description: Endpoint tags scope configuration for requests
      properties:
        mode:
          type: string
          description: Access mode for endpoint tags
          enum:
          - no_scope
          - see_all
          - scope
          - any
        names:
          type: array
          description: List of endpoint tag names when configuring scope
          items:
            type: string
    CasesIssuesScopeRequest:
      type: object
      description: Cases and issues scope configuration for requests
      properties:
        mode:
          type: string
          description: Access mode for cases and issues
          enum:
          - no_scope
          - see_all
          - scope
        include_cases_issues_empty_entities:
          type: boolean
          description: Whether to include cases and issues that have no associated entities/tags
        names:
          type: array
          description: List of tag names when configuring scope
          items:
            type: string
```

## The AssetsScope object

```yaml
components:
  schemas:
    AssetsScope:
      type: object
      description: Asset scope configuration defining access to asset groups
      properties:
        mode:
          type: string
          description: Access mode for assets. Use 'scope' to limit access to specific asset groups, 'see_all' for full access, or 'no_scope' for no access
          enum:
          - no_scope
          - see_all
          - scope
        asset_groups:
          type: array
          description: List of asset groups when mode is 'scope'
          items:
            "$ref": "#/components/schemas/AssetGroup"
    AssetGroup:
      type: object
      description: Asset group information
      properties:
        asset_group_id:
          type: integer
          description: Unique identifier of the asset group
        asset_group_name:
          type: string
          description: Display name of the asset group
```

## The AssetGroup object

```yaml
components:
  schemas:
    AssetGroup:
      type: object
      description: Asset group information
      properties:
        asset_group_id:
          type: integer
          description: Unique identifier of the asset group
        asset_group_name:
          type: string
          description: Display name of the asset group
```

## The AssetsScopeRequest object

```yaml
components:
  schemas:
    AssetsScopeRequest:
      type: object
      description: Asset scope configuration for request payloads
      properties:
        mode:
          type: string
          description: Access mode for assets. Use 'scope' to limit access to specific asset groups, 'see_all' for full access, or 'no_scope' for no access
          enum:
          - no_scope
          - see_all
          - scope
        asset_group_ids:
          type: array
          description: List of asset group IDs when configuring scope (used in PUT requests)
          items:
            type: integer
```

## The DatasetsRowsScope object

```yaml
components:
  schemas:
    DatasetsRowsScope:
      type: object
      description: Dataset rows scope configuration for row-level data access filtering. Only available on XSIAM tenants with the dataset scope feature enabled. When the feature is enabled, this field is mandatory in scope edit requests.
      properties:
        default_filter_mode:
          type: string
          description: Default behavior for datasets not explicitly listed in filters. 'no_scope' means no access to unlisted datasets, 'see_all' means full access to unlisted datasets
          enum:
          - no_scope
          - see_all
        filters:
          type: array
          description: List of dataset-specific filters to apply row-level access control
          items:
            "$ref": "#/components/schemas/DatasetFilter"
    DatasetFilter:
      type: object
      description: Row-level filter for a specific dataset
      required:
      - dataset
      - filter
      properties:
        dataset:
          type: string
          description: Name of the dataset to apply the filter to
        filter:
          type: string
          description: Filter expression to limit data access (e.g., '_collector_name = collector_1')
```

## The DatasetFilter object

```yaml
components:
  schemas:
    DatasetFilter:
      type: object
      description: Row-level filter for a specific dataset
      required:
      - dataset
      - filter
      properties:
        dataset:
          type: string
          description: Name of the dataset to apply the filter to
        filter:
          type: string
          description: Filter expression to limit data access (e.g., '_collector_name = collector_1')
```

