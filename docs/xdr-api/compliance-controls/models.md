# Models

Path: Cortex XDR 6.x APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/compliance-controls/models
API version: Cortex XDR 6.0
## The PapiPaginatedResponse object

```yaml
components:
  schemas:
    PapiPaginatedResponse:
      type: object
      description: PAPI pagination envelope
      required:
      - total_count
      - results
      properties:
        total_count:
          type: integer
          description: Total number of items matching the query
        results:
          type: array
          items:
            type: object
          description: Array of result items for the current page
        next_offset:
          type: integer
          nullable: true
          description: Offset for the next page, or null if no more results
```


## Parts

- [Part 2](models--02-the-clonestandardrequest-object.md)
- [Part 3](models--03-the-papicontrolupdate-object.md)
- [Part 4](models--04-the-exportstatusresponse-object.md)
- [Part 5](models--05-the-catalogdatarow-object.md)
- [Part 6](models--06-the-getassetsrequest-object.md)
- [Part 7](models--07-the-rule-object.md)
