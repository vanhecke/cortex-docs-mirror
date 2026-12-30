# Models

Path: Cortex Cloud APIs > Cloud Onboarding > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/models
Part: 10 of 17
## The DeleteInstanceTemplateRequestData object

```yaml
components:
  schemas:
    DeleteInstanceTemplateRequestData:
      type: object
      properties:
        request_data:
          type: object
          properties:
            template_id:
              type: string
              description: The ID of the integration instance template to delete.
              minLength: 1
          required:
          - template_id
          description: Request body for deleting an integration instance template. Templates are generated when you call the onboarding or edit endpoints. Deleting a template does not delete the cloud instance or any deployed CSP resources.
```

## The EditManualConnectorInstanceRequestData object

