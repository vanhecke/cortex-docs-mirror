# Models

Path: Cortex Cloud APIs > Managed Services > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/managed-services/models
API version: 1.0.1
## The ReportStatusDisplay object

```yaml
components:
  schemas:
    ReportStatusDisplay:
      type: string
      description: Report status, expressed as its display value. Used in request payloads.
      enum:
      - New
      - In Progress
      - On Hold
      - Resolved False Positive
      - Resolved True Positive
      - Resolved Other
      - Resolved Security Testing
```


## Parts

- [Part 2](models--02-the-reportstatusinternal-object.md)
- [Part 3](models--03-the-getreportsbystatusesrequestdata-object.md)
- [Part 4](models--04-the-getallreportsresponse-object.md)
