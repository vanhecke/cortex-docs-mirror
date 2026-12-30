# Cloud Onboarding API overview

Path: Cortex Cloud APIs > Cloud Onboarding > Cloud Onboarding API overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cloud-onboarding/cloud-onboarding-overview
Products: cortex-cloud
Part: 5 of 5
## IBM Cloud onboarding

IBM Cloud supports the `ACCOUNT` scope and the `MANAGED` scan mode only, and has no additional security capabilities. The IBM Cloud authentication template is a Terraform template that doesn't send its outputs back to Cortex. You always complete IBM Cloud onboarding by [manually connecting the cloud instance](#manually-connect-a-cloud-instance):

1. **Create the template** — Call `POST /public_api/v1/cloud_onboarding/create_instance_template` with `cloud_provider: IBM_CLOUD`, `scope: ACCOUNT`, and `scan_mode: MANAGED`. Don't include `collection_configuration`.
2. **Deploy the template** — Run the Terraform template in your IBM Cloud account with an API key that has administrator access. The template creates a Service ID, the custom roles and read-only access policies that Cortex needs, and a Service ID API key.
3. **Get the required fields** — Call `POST /public_api/v1/cloud_onboarding/get_custom_template_fields` with the template ID.
4. **Create the cloud instance** — Call `POST /public_api/v1/cloud_onboarding/create_custom_connector` with the template outputs:

```json
{
  "request_data": {
    "template_id": "8f3c2a91d4e64b7f9a1c5e2d7b0f4a63",
    "provisioning_method": "TF",
    "account_id": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
    "resources_data": {
      "service_id": "ServiceId-1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
      "api_key": "<api_key output>"
    }
  }
}
```

### Rotating the IBM Cloud API key

1. Call `POST /public_api/v1/cloud_onboarding/edit_instance` with the cloud instance ID and `edit_api_key: true`. Cortex generates an updated template that issues a new API key. `edit_api_key` is accepted for IBM Cloud only.
2. Deploy the updated template in your IBM Cloud account.
3. Call `POST /public_api/v1/cloud_onboarding/get_custom_connector_fields` with the cloud instance ID. The `api_key` field is returned with `editable: true`.
4. Call `POST /public_api/v1/cloud_onboarding/edit_custom_connector` with the new key in `resources_data.api_key`.

***

## Pending cloud instances

A pending cloud instance is created when you call the onboard endpoint but before the generated authentication template is deployed in your CSP. A single pending instance can produce multiple cloud instances that share the same configuration. Pending instances are automatically removed after 30 days.

You can exclude pending cloud instances from the `/public_api/v1/cloud_onboarding/get_instances` response by using the following filter in conjunction with any other filters you want to apply:

```json
"filter":{
  "AND":[
  { 
    "SEARCH_FIELD": "STATUS",
    "SEARCH_TYPE": "NEQ",
    "SEARCH_VALUE": "PENDING"
   }
  ]
}
```

***

### Deleting a manually-onboarded pending cloud instance

When you call the onboarding or edit endpoints, Cortex generates a pending cloud instance. If you need to remove a specific pending cloud instance (for example, because it was generated with incorrect settings), call `POST /public_api/v1/cloud_onboarding/delete_instance_template` with the instance ID.

Deleting a pending cloud instance does not delete the cloud instance itself, nor does it remove any resources already deployed in your CSP. To remove the cloud instance, use `POST /public_api/v1/cloud_onboarding/delete_instance`.
