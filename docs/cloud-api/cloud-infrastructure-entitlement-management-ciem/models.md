# Models

Path: Cortex Cloud APIs > Cloud Infrastructure Entitlement Management (CIEM) > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-infrastructure-entitlement-management-ciem/models
API version: Cortex Cloud 2.2
## The SortObject object

```yaml
components:
  schemas:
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
```


## Parts

- [Part 2](models--02-the-errorresponse-object.md)
- [Part 3](models--03-the-ciemaccessgetresponse-object.md)
