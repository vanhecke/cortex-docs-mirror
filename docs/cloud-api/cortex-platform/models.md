# Models

Path: Cortex Cloud APIs > Cortex Platform > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/models
API version: Cortex Cloud 2.3
## The reply object

```yaml
components:
  schemas:
    reply:
      type: object
      title: reply
      description: The query result upon error.
      properties:
        err_code:
          type: string
          description: HTTP response code.
        err_msg:
          type: string
          description: Error message.
        err_extra:
          type: string
          description: Additional information describing the error.
```


## Parts

- [Part 2](models--02-the-violation-object.md)
- [Part 3](models--03-the-normalizedfields-object.md)
- [Part 4](models--04-the-createinstallerdistributionrequest-object.md)
- [Part 5](models--05-the-andfilter-object.md)
- [Part 6](models--06-the-genericassetgroupsresponse-object.md)
- [Part 7](models--07-the-update-group-id-body-object.md)
- [Part 8](models--08-the-getpubliclegacyexceptionresponse-object.md)
- [Part 9](models--09-the-preventionpolicyeditparameters-object.md)
- [Part 10](models--10-the-profileobject-object.md)
- [Part 11](models--11-the-setlogcollectionrequest-object.md)
