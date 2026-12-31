# Models
Applies to: AGENTIX
src: agentix-api/cortex-platform-iam/models

## The Metadata object

[shared B0009]

## The RoleCreateRequest object

Schemas:
- `RoleCreateRequest` (object)
  - `request_data` (object, required)
    - `component_permissions` (array of string, required, minItems 1): List of component permissions for the role. Possible values can be found by using the permission configs API and referring to the `rbac_permissions` field.
    - `dataset_permissions` (array of object): Optional list of dataset permissions. This must be a list of JSONs. The layout for this JSON can be found under the 'DatasetPermission' schema . Note: possible dataset values can be found by using the permission configs API and referring to the `datasetGroups` field.
    - `description` (string): Optional description of the role
    - `pretty_name` (string, required, minLength 1): Name of the role

## The UserGroupCreateRequest object

Schemas:
- `UserGroupCreateRequest` (object)
  - `request_data` (object, required)
    - `description` (string): Optional description of the user group
    - `group_name` (string, required, minLength 1): Name of the user group
    - `idp_groups` (array of string): List of idp groups
    - `nested_group_ids` (array of string): A list of unique identifiers of child groups to nest in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): Unique identifier of the role
    - `users` (array of string): List of users for the user group

## The UserGroupEditRequest object

Schemas:
- `UserGroupEditRequest` (object)
  - `request_data` (object, required)
    - `description` (string): Optional description of the user group
    - `group_name` (string): Name of the user group
    - `idp_groups` (array of string): List of idp groups
    - `nested_group_ids` (array of string): The updated list of unique identifiers of child groups nested in this group. Child groups and their users inherit this group's role. This group does not inherit the roles of its child groups.
    - `role_id` (string): Unique identifier of the role
    - `users` (array of string): List of users for the user group

## The EntityType object

Schemas:
- `EntityType` (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)
  - (string, enum: user, user-group, api-key): The type of entity - Possible values: user (Signifies that the entity is a user), usergroup (Signifies that the entity is a custom or AD user group), apikey (Signifies that the entity is an API key)

## The ScopeEditRequest object

Schemas:
- `ScopeEditRequest` (object)
  - `request_data` (object, required)
    - `tagless_scope` (object): Definition of tagless scope configuration
    - `tags_scope` (object): Definition of tags scope configuration

## The UserEditRequest object

Schemas:
- `UserEditRequest` (object)
  - `request_data` (object, required)
    - `is_hidden` (boolean): User's hidden status
    - `phone_number` (string): User's phone number
    - `role_id` (string): User's assigned role. Note: this refers to the 'role_id' attribute from the Role APIs (the unique role identifier)
    - `status` (string): User's status
    - `user_first_name` (string): User's first name
    - `user_groups` (array of string): User's assigned groups
    - `user_last_name` (string): User's last name

## The ApiKeyEditRequest object

Schemas:
- `ApiKeyEditRequest` (object)
  - `request_data` (object, required)
    - `comment` (string): API Key's comment
    - `roles` (array of string, required): API Key's assigned roles. Note: this refers to the 'role_id' attributes from the Role APIs (the unique role identifiers)
    - `security_level` (string, required): API Key's security level
