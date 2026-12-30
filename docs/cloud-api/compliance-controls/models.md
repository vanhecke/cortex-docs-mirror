# Models

Path: Cortex Cloud APIs > Compliance Controls > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/compliance-controls/models
API version: Cortex Cloud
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
- [Part 4](models--04-the-assetsortobject-object.md)
- [Part 5](models--05-the-filter-object.md)
