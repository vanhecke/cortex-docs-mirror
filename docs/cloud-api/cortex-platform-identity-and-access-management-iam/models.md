# Models

Path: Cortex Cloud APIs > Cortex Platform Identity and Access Management (IAM) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/models
API version: Cortex Cloud
## The SsoUserCreateRequest object

```yaml
components:
  schemas:
    SsoUserCreateRequest:
      type: object
      description: Request body for creating an SSO user. At least one of `role_id` or `user_groups` is required.
      additionalProperties: false
      required:
      - user_email
      - user_first_name
      - user_last_name
      properties:
        user_email:
          type: string
          format: email
          minLength: 1
          maxLength: 256
          description: Email address of the SSO user. Must be a valid email address. Case-insensitive.
        user_first_name:
          type: string
          minLength: 1
          maxLength: 256
          description: 'First name of the user. The following characters are not allowed: < > & " ` ; { } [ ] \'
        user_last_name:
          type: string
          minLength: 1
          maxLength: 256
          description: 'Last name of the user. The following characters are not allowed: < > & " ` ; { } [ ] \'
        role_id:
          type: string
          nullable: true
          minLength: 1
          maxLength: 256
          description: ID of the role to assign to the user directly, as returned in the `role_id` field of GET /platform/iam/v1/role (for example `investigation`). This is the role ID, not the display name (`pretty_name`, for example `Investigator`). The Account Admin role is not allowed.
        user_groups:
          type: array
          minItems: 1
          uniqueItems: true
          items:
            type: string
            minLength: 1
          description: IDs of the user groups to add the user to (as returned by GET /platform/iam/v1/user-group). If `role_id` is not provided, at least one of these groups must have an assigned role.
      anyOf:
      - required:
        - role_id
        properties:
          role_id:
            type: string
      - required:
        - user_groups
```


## Parts

- [Part 2](models--02-the-ssouserdeleterequest-object.md)
- [Part 3](models--03-the-endpointsscope-object.md)
- [Part 4](models--04-the-aclobjectgetaccessresponse-object.md)
