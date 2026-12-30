# Reference B: Rotate Bitbucket Data Center tokens

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > Bitbucket Data Center > Reference B: Rotate Bitbucket Data Center tokens
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/bitbucket-data-center/reference-b-rotate-bitbucket-data-center-tokens
Products: cortex-cloud, appsec
Summary: Rotate the PAT used by a Bitbucket Data Center integration.
## Reference B: Rotate Bitbucket Data Center tokens

Rotate the integration PAT before it expires.

Send a `PUT` request to:

`/public_api/appsec/v1/integrations/{id}`

Use this request body:

```json
{
  "token": "new token"
}
```

To find the integration ID:

1. Navigate to **Settings** → **Data Sources & Integrations**.
2. Select **Bitbucket Data Center** and select **View Details**.
3. Select the required instance.
4. Copy the `cas_connector_id` from the URL.
