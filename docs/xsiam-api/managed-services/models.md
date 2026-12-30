# Models

Path: Cortex XSIAM APIs > Managed Services > Models
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/managed-services/models
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/managed-services/models
Applies to: Cortex XSIAM, Cortex XDR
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
