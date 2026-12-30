# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
API version: Cortex Cloud
## The AccountItem object

```yaml
components:
  schemas:
    AccountItem:
      type: object
      description: A single cloud account in the list response.
      properties:
        account_name:
          type: string
        cloud_account_id:
          type: string
          description: The cloud service provider account identifier
        account_type:
          type: string
          description: Type of the account
          enum:
          - ACCOUNT
          - ORGANIZATION
          - MANAGEMENT_GROUP
          - TENANT
          - WORKSPACE_DOMAIN
          - PROJECT
          - ORGANIZATIONAL_UNIT
        status:
          type: string
          enum:
          - ENABLED
          - DISABLED
          - DELETED
        environment:
          type: string
          enum:
          - NONE
          - DEVELOPMENT
          - STAGING
          - TESTING
          - PRODUCTION
        created_at:
          type: integer
          format: int64
          description: Account creation timestamp
```


## Parts

- [Part 2](models--02-the-getidentifiersrequestdata-object.md)
- [Part 3](models--03-part-3.md)
- [Part 4](models--04-the-accountdetails-object.md)
- [Part 5](models--05-the-instanceouconfig-object.md)
- [Part 6](models--06-part-6.md)
- [Part 7](models--07-the-editinstanceresponse-object.md)
- [Part 8](models--08-the-filterdata-object.md)
- [Part 9](models--09-part-9.md)
- [Part 10](models--10-the-deleteinstancetemplaterequestdata-object.md)
- [Part 11](models--11-part-11.md)
- [Part 12](models--12-the-getaccountscanconfigrequestdata-object.md)
- [Part 13](models--13-part-13.md)
- [Part 14](models--14-the-getmanualconnectoridentifiersresponse-object.md)
- [Part 15](models--15-the-instancescanconfig-object.md)
- [Part 16](models--16-the-accountscanconfig-object.md)
- [Part 17](models--17-the-bulksetaccountscanconfigrequestdata-object.md)
