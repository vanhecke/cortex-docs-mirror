# Models

Path: Cortex Cloud APIs > Cortex Platform Identity and Access Management (IAM) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/models
Part: 3 of 4
## The EndpointsScope object

```yaml
components:
  schemas:
    EndpointsScope:
      type: object
      description: Endpoint scope configuration for endpoint access control
      properties:
        endpoint_groups:
          "$ref": "#/components/schemas/EndpointGroupsScope"
        endpoint_tags:
          "$ref": "#/components/schemas/EndpointTagsScope"
    EndpointGroupsScope:
      type: object
      description: Endpoint groups scope configuration
      properties:
        mode:
          type: string
          description: Access mode for endpoint groups. 'scope' limits access to specified groups, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
          enum:
          - no_scope
          - see_all
          - scope
          - any
        tags:
          type: array
          description: List of endpoint group tags when mode is 'scope'
          items:
            "$ref": "#/components/schemas/Tag"
        names:
          type: array
          description: List of endpoint group names when configuring scope (used in requests)
          items:
            type: string
    Tag:
      type: object
      description: Tag information for scope configuration
      properties:
        tag_id:
          type: string
          description: Unique identifier of the tag (null for special tags like 'Any')
          nullable: true
        tag_name:
          type: string
          description: Display name of the tag
    EndpointTagsScope:
      type: object
      description: Endpoint tags scope configuration
      properties:
        mode:
          type: string
          description: Access mode for endpoint tags. 'scope' limits access to specified tags, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
          enum:
          - no_scope
          - see_all
          - scope
          - any
        tags:
          type: array
          description: List of endpoint tags when mode is 'scope'
          items:
            "$ref": "#/components/schemas/Tag"
        names:
          type: array
          description: List of endpoint tag names when configuring scope (used in requests)
          items:
            type: string
```

## The EndpointGroupsScope object

```yaml
components:
  schemas:
    EndpointGroupsScope:
      type: object
      description: Endpoint groups scope configuration
      properties:
        mode:
          type: string
          description: Access mode for endpoint groups. 'scope' limits access to specified groups, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
          enum:
          - no_scope
          - see_all
          - scope
          - any
        tags:
          type: array
          description: List of endpoint group tags when mode is 'scope'
          items:
            "$ref": "#/components/schemas/Tag"
        names:
          type: array
          description: List of endpoint group names when configuring scope (used in requests)
          items:
            type: string
    Tag:
      type: object
      description: Tag information for scope configuration
      properties:
        tag_id:
          type: string
          description: Unique identifier of the tag (null for special tags like 'Any')
          nullable: true
        tag_name:
          type: string
          description: Display name of the tag
```

## The EndpointTagsScope object

```yaml
components:
  schemas:
    EndpointTagsScope:
      type: object
      description: Endpoint tags scope configuration
      properties:
        mode:
          type: string
          description: Access mode for endpoint tags. 'scope' limits access to specified tags, 'see_all' grants full access, 'no_scope' denies access, 'any' grants access to any tagged endpoints
          enum:
          - no_scope
          - see_all
          - scope
          - any
        tags:
          type: array
          description: List of endpoint tags when mode is 'scope'
          items:
            "$ref": "#/components/schemas/Tag"
        names:
          type: array
          description: List of endpoint tag names when configuring scope (used in requests)
          items:
            type: string
    Tag:
      type: object
      description: Tag information for scope configuration
      properties:
        tag_id:
          type: string
          description: Unique identifier of the tag (null for special tags like 'Any')
          nullable: true
        tag_name:
          type: string
          description: Display name of the tag
```

## The CasesIssuesScope object

```yaml
components:
  schemas:
    CasesIssuesScope:
      type: object
      description: Cases and issues scope configuration
      properties:
        mode:
          type: string
          description: Access mode for cases and issues. 'scope' limits access to specified tags, 'see_all' grants full access, 'no_scope' denies access
          enum:
          - no_scope
          - see_all
          - scope
        include_cases_issues_empty_entities:
          type: boolean
          description: Whether to include cases and issues that have no associated entities/tags
        tags:
          type: array
          description: List of case/issue tags when mode is 'scope'
          items:
            "$ref": "#/components/schemas/Tag"
        names:
          type: array
          description: List of tag names when configuring scope (used in requests)
          items:
            type: string
    Tag:
      type: object
      description: Tag information for scope configuration
      properties:
        tag_id:
          type: string
          description: Unique identifier of the tag (null for special tags like 'Any')
          nullable: true
        tag_name:
          type: string
          description: Display name of the tag
```

## The EndpointsScopeRequest object

```yaml
components:
  schemas:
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
```

## The EndpointGroupsScopeRequest object

```yaml
components:
  schemas:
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
```

## The EndpointTagsScopeRequest object

```yaml
components:
  schemas:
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
```

## The CasesIssuesScopeRequest object

```yaml
components:
  schemas:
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

## The Tag object

```yaml
components:
  schemas:
    Tag:
      type: object
      description: Tag information for scope configuration
      properties:
        tag_id:
          type: string
          description: Unique identifier of the tag (null for special tags like 'Any')
          nullable: true
        tag_name:
          type: string
          description: Display name of the tag
```

## The UserEditRequest object

```yaml
components:
  schemas:
    UserEditRequest:
      type: object
      description: Request object for editing an existing user
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The data fields to update for the user
          properties:
            user_first_name:
              type: string
              description: The user's first name
              nullable: true
            user_last_name:
              type: string
              description: The user's last name
              nullable: true
            role_id:
              type: string
              description: The unique identifier of the role to assign to the user. Use an empty string to remove the role.
              nullable: true
            phone_number:
              type: string
              description: The user's contact phone number
              nullable: true
            status:
              type: string
              description: The user's account status (e.g., 'Active', 'Disabled')
              nullable: true
            is_hidden:
              type: boolean
              description: Whether the user should be hidden from certain UI views
              nullable: true
            user_groups:
              type: array
              items:
                type: string
              description: A list of unique identifiers for the groups the user belongs to. Use an empty list to remove all group associations.
              nullable: true
      additionalProperties: false
```

## The ApiKeyEditRequest object

```yaml
components:
  schemas:
    ApiKeyEditRequest:
      type: object
      description: Request object for editing an existing API key
      required:
      - request_data
      properties:
        request_data:
          type: object
          description: The data fields to update for the API key
          required:
          - roles
          - security_level
          properties:
            roles:
              type: array
              items:
                type: string
              description: A list of unique role identifiers to assign to the API key
            security_level:
              type: string
              description: The security level for the API key (e.g., 'standard', 'advanced')
              enum:
              - standard
              - advanced
            comment:
              type: string
              description: An optional comment or description for the API key
              nullable: true
      additionalProperties: false
```

## The DatasetPermission object

```yaml
components:
  schemas:
    DatasetPermission:
      type: object
      required:
      - category
      properties:
        category:
          type: string
          description: The dataset category name. Possible values can be found in the permission configs response.
        access_all:
          type: boolean
          description: If this flag is enabled, it grants access to all datasets associated with the specified category.
          nullable: true
        permissions:
          type: array
          items:
            type: string
          description: This field should contain specific names of datasets under this category that the role will have access to.
          nullable: true
      additionalProperties: false
```

## The GroupType object

```yaml
components:
  schemas:
    GroupType:
      type: string
      description: 'The type of group - Possible values: custom (Refers to a user group that is created directly on the UI), ad_type (Refers to a user group that is imported and synchronized from Azure Active Directory)'
      enum:
      - custom
      - ad_type
```

## The SecurityLevel object

```yaml
components:
  schemas:
    SecurityLevel:
      type: string
      description: 'The chosen security level - Possible values: standard (Refers to ''standard'' security level that is offered from the UI when creating an API key), Advanced (Refers to ''advanced'' security level that is offered from the UI when creating an API key)'
      enum:
      - standard
      - advanced
```

## The EntityType object

```yaml
components:
  schemas:
    EntityType:
      type: string
      description: 'The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)'
      enum:
      - user
      - user-group
      - api-key
```

## The ModeType object

```yaml
components:
  schemas:
    ModeType:
      type: string
      description: 'The type of mode - Possible values: no_scope (Signifies no access to resources under a domain), see_all (Signifies full access to resources under a domain), scope (Signifies access only to the resources provided under the ''names'' field for a domain), any (Signifies full access to resources with any tags for a domain. It is only allowed for ''endpoint_groups'' and ''endpoint_tags''). Note: Datasets can only take ''no_scope'' or ''see_all'' values for the ''default_mode'' attribute. For datasets, ''default_mode'' signifies the default behavior for the datasets not present in the dataset filter list. '
      enum:
      - no_scope
      - see_all
      - scope
      - any
```

## The Metadata object

```yaml
components:
  schemas:
    Metadata:
      type: object
      description: Metadata for the response
      additionalProperties: true
```

## The AclObjectGetAccessRequest object

```yaml
components:
  schemas:
    AclObjectGetAccessRequest:
      type: object
      description: Request body for getting the access settings of an object.
      additionalProperties: false
      required:
      - object_type
      - object_id
      properties:
        object_type:
          type: string
          description: |-
            Type of the object. The value is case-insensitive.

            - `dashboards`: Dashboards.
            - `report_templates`: Report templates.
            - `scripts`: Automation scripts.
            - `playbooks`: Playbooks.
            - `xql_library`: Saved queries in the Query Library.
          enum:
          - dashboards
          - report_templates
          - scripts
          - playbooks
          - xql_library
        object_id:
          type: string
          minLength: 1
          description: |-
            Unique identifier of the object, as a string. For example, `"60"` for a dashboard.

            - Report templates: You can display the template ID by adding the ID column to the report templates table in the UI.
            - Playbooks and scripts: Use the `id` field of the playbook or script.
```

## The AclObjectAccessEntry object

```yaml
components:
  schemas:
    AclObjectAccessEntry:
      type: object
      description: The role of a single principal on the object.
      additionalProperties: false
      required:
      - principal_id
      - principal_type
      - role
      properties:
        principal_id:
          type: string
          description: |-
            Identifier of the principal. The format depends on `principal_type`:

            - `User`: The user's email address, as returned in `user_email` by **List all users**.
            - `User Group`: The user group ID, as returned in `group_id` by **List all user groups**.
            - `API Key`: The numeric ID of the API key principal, as a string, as returned in `id` by [Get existing API Keys](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/cortex-platform/api-keys) in the Cortex Platform APIs. This is the API key that has access to the object, not the calling API key.
        principal_type:
          type: string
          enum:
          - User
          - User Group
          - API Key
          description: Type of the principal. `API Key` refers to an API key principal, an API key that has access to the object. It does not refer to the calling API key.
        role:
          type: string
          enum:
          - Viewer
          - Editor
          - Owner
          description: |-
            Role of the principal on the object.

            - `Owner`: Full control, including deleting the object and managing its access.
            - `Editor`: Can view and edit the object.
            - `Viewer`: Can view the object.
```

