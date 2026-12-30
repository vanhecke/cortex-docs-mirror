# Models

Path: Cortex Cloud APIs > Cloud Workload Protection > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-workload-protection/models
API version: Cortex Cloud
## The FilterObject object

```yaml
components:
  schemas:
    FilterObject:
      oneOf:
      - "$ref": "#/components/schemas/ConnectorNode"
      - "$ref": "#/components/schemas/TerminalNode"
      title: Asset Scope Filter
      description: Defines the type of assets to be filtered (the scope). You can combine multiple conditions to create complex rules for when the asset filter should be applied.
    ConnectorNode:
      type: object
      oneOf:
      - "$ref": "#/components/schemas/AndConnectorNode"
      - "$ref": "#/components/schemas/OrConnectorNode"
      description: ''
    AndConnectorNode:
      type: object
      properties:
        AND:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
    TerminalNode:
      type: object
      properties:
        SEARCH_FIELD:
          type: string
          description: Defines the Field to be searched.
        SEARCH_TYPE:
          type: string
          description: 'Defines the comparison operator to use for this filter. '
        SEARCH_VALUE:
          type: string
          description: Defines the value to be searched.
    OrConnectorNode:
      type: object
      properties:
        OR:
          type: array
          items:
            "$ref": "#/components/schemas/FilterObject"
```


## Parts

- [Part 2](models--02-the-connectornode-object.md)
- [Part 3](models--03-the-getunmanagedregistryconnectorresponse-object.md)
- [Part 4](models--04-the-getpoliciesresponsev2-object.md)
- [Part 5](models--05-part-5.md)
- [Part 6](models--06-the-sbomformat-object.md)
- [Part 7](models--07-the-spdx30document-object.md)
- [Part 8](models--08-the-spdx30rdfxmldocument-object.md)
- [Part 9](models--09-the-spdx23package-object.md)
