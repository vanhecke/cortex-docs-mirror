# Categories

Operations for retrieving categories and subcategories

## Get categories and subcategories (v1)

> Retrieve available compliance control categories and subcategories.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

```json
{"openapi":"3.0.3","info":{"title":"Compliance Controls API","version":"Cortex XSIAM 3.5"},"tags":[{"name":"Categories","description":"Operations for retrieving categories and subcategories"}],"servers":[{"url":"https://{tenant}.xdr.{region}.paloaltonetworks.com","description":"Cortex tenant","variables":{"tenant":{"default":"api","description":"Tenant-specific subdomain"},"region":{"default":"us","description":"Deployment region","enum":["us","eu","uk","sg","jp","ca","au","in","gov"]}}}],"security":[{"XDRAuth":[],"XDRAuthToken":[]}],"components":{"securitySchemes":{"XDRAuth":{"type":"apiKey","in":"header","name":"x-xdr-auth-id","description":"API Key ID for authentication"},"XDRAuthToken":{"type":"apiKey","in":"header","name":"Authorization","description":"API Key for authentication"}},"responses":{"InternalServerError":{"description":"Internal server error","content":{"application/json":{"schema":{"$ref":"#/components/schemas/Error"}}}}},"schemas":{"Error":{"type":"object","properties":{"reply":{"type":"object","properties":{"err_code":{"type":"integer","description":"Error code"},"err_msg":{"type":"string","description":"Error message"},"err_extra":{"type":"object","description":"Additional error details"}}}}}}},"paths":{"/public_api/v1/compliance/get_control_categories_and_subcategories":{"post":{"summary":"Get categories and subcategories (v1)","description":"Retrieve available compliance control categories and subcategories.\n\n**Required license:** Cortex Cloud Runtime Security or Cortex Cloud Posture Management","operationId":"getCategoriesAndSubcategories","tags":["Categories"],"requestBody":{"required":true,"content":{"application/json":{"schema":{"type":"object","properties":{"request_data":{"type":"object"}}}}}},"responses":{"200":{"description":"Successfully retrieved categories and subcategories","content":{"application/json":{"schema":{"type":"object","properties":{"reply":{"type":"object","properties":{"data":{"type":"object","properties":{"categories":{"type":"array","items":{"type":"string"},"description":"Available control categories"},"subcategories":{"type":"array","items":{"type":"string"},"description":"Available control subcategories"}}}}}}}}}},"500":{"$ref":"#/components/responses/InternalServerError"}}}}}}
```
