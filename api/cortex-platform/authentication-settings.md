# Authentication Settings
Applies to: XSIAM XDR CLOUD AGENTIX
src: xsiam-api/cortex-platform/authentication-settings, xdr-api/cortex-platform/authentication-settings, cortex-cloud-api/cortex-platform/authentication-settings, agentix-api/cortex-agentix/authentication-settings

APIs for authentication settings, such as IdP and SSO

## Create authentication settings for IdP SSO or metadata URL

[only XSIAM]

> Create authentication settings for IdP SSO or metadata URL. You must include either the \`metadata\_url\` field or all of the following fields: \`idp\_sso\_url\`, \`idp\_issuer\`, and \`idp\_certificate\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Create authentication settings for IdP SSO or metadata URL. You must include either the \`metadata\_url\` field or all of the following fields: \`idp\_sso\_url\`, \`idp\_issuer\`, and \`idp\_certificate\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Create authentication settings for IdP SSO or metadata URL. You must include either the \`metadata\_url\` field or all of the following fields: \`idp\_sso\_url\`, \`idp\_issuer\`, and \`idp\_certificate\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Create authentication settings for IdP SSO or metadata URL. You must include either the \`metadata\_url\` field or all of the following fields: \`idp\_sso\_url\`, \`idp\_issuer\`, and \`idp\_certificate\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Authentication settings`

**POST** `/public_api/v1/authentication-settings/create` (post-public_api-v1-authentication-settings-create)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `advanced_settings` (object): The advanced settings are optional to configure and some are specific for a particular IdP.
    - `authn_context_enabled` (boolean, default `false`): Whether to remove the `RequestedAuthnContext` parameter from SAML requests. If `true`, allows users to log in by using additional authentication methods.
    - `force_authn` (boolean, default `false`): Whether to force users to reauthenticate to access the Cortex tenant if requested by the IdP, even if they already authenticated to access other applications.
    - `idp_single_logout_url` (string): The URL of the IdP's Single Logout endpoint. This ensures that when a user initiates a logout from Cortex, the identity provider logs the user out of all applications in the current identity provider login session.
    - `relay_state` (string): The URL for a specific page that you want users to be directed to after they've been authenticated by your organization's IdP and log in to Cortex.
    - `service_provider_private_key` (string): The Syslog server's private key in PEM format for signing SAML responses. (This is mostly required for ADFS)
    - `service_provider_public_cert` (string): The Syslog server's public X.509 certificate in PEM format for IdP validation.
  - `default_role` (string): The default role automatically assigned to every user who authenticates to Cortex using SAML. This is an inherited role and is not the same as a direct role assigned to the user. If a role with the same name exists on both Cortex Gateway and the tenant, the role will mapped to the role from the tenant. If you want to use specifically the role from Cortex Gateway, use the `is_account_role` parameter set to `true`.
  - `domain` (string): When configuring the first SSO, this parameter should be included as empty because it is the default SSO and has a fixed, read-only value. For additional SSOs, specify this IdP with an email domain (user@<domain>). When logging in, users are redirected to the IdP associated with their email domain or to the default IdP if no association exists.
  - `idp_certificate` (string): The Idp's public X.509 digital certificate in PEM format for verification, which is copied from your organization's IdP.
  - `idp_issuer` (string): The unique identifier of the IdP issuing SAML assertions, which is copied from your organization's IdP.
  - `idp_sso_url` (string): The login URL of your IdP and should be copied from your SAML integration configuration on the IdP. For example: - Okta: https://cortex-test.okta.com/app/cortex-test/eacbt6b2jj08CasdUQ7sdf15d7/sso/SAML - Microsoft Azure: https://login.microsoftonline.com/6a5a9780-96a4-41ef-bf45-0535d8a70025/saml2
  - `is_account_role` (boolean, default `false`): Whether the role was created in Cortex Gateway or in the tenant. When the value is `true`, the role was created in Cortex Gateway.
  - `mappings` (object, required): These IdP attribute mappings are dependent on your organization’s IdP.
    - `email` (string, required): The IdP attribute mapped to the user's email address in the Syslog server.
    - `firstname` (string, required): The IdP attribute mapped to the user's first name.
    - `group_name` (string, required): The IdP attribute mapped to the user's group membership for authorization. **Note:** Cortex requires the IdP to send the group membership as part of the SAML token. Some IdPs send values in a format that include a comma, which is not compatible with Cortex. In that case, you must configure your IdP to send a single value without a comma for each group membership. For example, if your IdP sends the Group DN (a comma-separated list), by default, you must configure IdP to send the Group CN (Common Name) instead.
    - `lastname` (string, required): The IdP attribute mapped to the user's last name.
  - `metadata_url` (string): The metadata URL provides information about hte IdP's capabilities, endpoints, keys, and more. For example: - Okta: https://cortex-test.okta.com/app/exkbuuzw77Bh04V6M6b8/sso/saml/metadata - Microsoft Azure: https://login.microsoftonline.com/6a5a9780-96a4-41ef-bf45-0535d8a70025/saml2/metadata
  - `name` (string, required): The name of the SSO integration.
Responses:
- 200: OK
  - `reply` (boolean)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Update authentication settings

[only XSIAM]

> Update existing authentication settings. To update the default domain, include empty value for both \`current\_domain\_value\` and \`new\_domain\_value\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Update existing authentication settings. To update the default domain, include empty value for both \`current\_domain\_value\` and \`new\_domain\_value\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Update existing authentication settings. To update the default domain, include empty value for both \`current\_domain\_value\` and \`new\_domain\_value\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Update existing authentication settings. To update the default domain, include empty value for both \`current\_domain\_value\` and \`new\_domain\_value\`.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > Edit\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Authentication settings`

**POST** `/public_api/v1/authentication-settings/update` (post-public_api-v1-authentication-settings-update)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object, required)
  - `advanced_settings` (object): The advanced settings are optional to configure and some are specific for a particular IdP.
    - `authn_context_enabled` (boolean, default `false`): Whether to remove the `RequestedAuthnContext` parameter from SAML requests. If `true`, allows users to log in by using additional authentication methods.
    - `force_authn` (boolean, default `false`): Whether to force users to reauthenticate to access the Cortex tenant if requested by the IdP, even if they already authenticated to access other applications.
    - `idp_single_logout_url` (string): The URL of the IdP's Single Logout endpoint. This ensures that when a user initiates a logout from Cortex, the identity provider logs the user out of all applications in the current identity provider login session.
    - `relay_state` (string): The URL for a specific page that you want users to be directed to after they've been authenticated by your organization's IdP and log in to Cortex.
    - `service_provider_private_key` (string): The Syslog server's private key in PEM format for signing SAML responses. (This is mostly required for ADFS)
    - `service_provider_public_cert` (string): The Syslog server's public X.509 certificate in PEM format for IdP validation.
  - `current_domain_value` (string): The domain whose authentication settings you want to update.
  - `default_role` (string): The default role automatically assigned to every user who authenticates to Cortex using SAML. This is an inherited role and is not the same as a direct role assigned to the user. If a role with the same name exists on both Cortex Gateway and the tenant, the role will mapped to the role from the tenant. If you want to use specifically the role from Cortex Gateway, use the `is_account_role` parameter set to `true`.
  - `idp_certificate` (string): The Idp's public X.509 digital certificate in PEM format for verification, which is copied from your organization's IdP.
  - `idp_issuer` (string): The unique identifier of the IdP issuing SAML assertions, which is copied from your organization's IdP.
  - `idp_sso_url` (string): The URL of your IdP's SSO, which is a fixed, read-only value based on your tenant's URL. If you are using this parameter, you must also specify: `idp_certificate` and `idp_issuer`.
  - `is_account_role` (boolean, default `false`): Whether the role was created in Cortex Gateway or in the tenant. When the value is `true`, the role was created in Cortex Gateway.
  - `mappings` (object, required): These IdP attribute mappings are dependent on your organization's IdP.
    - `email` (string, required): The IdP attribute mapped to the user's email address in the Syslog server.
    - `firstname` (string, required): The IdP attribute mapped to the user's first name.
    - `group_name` (string, required): The IdP attribute mapped to the user's group membership for authorization. **Note:** Cortex requires the IdP to send the group membership as part of the SAML token. Some IdPs send values in a format that include a comma, which is not compatible with Cortex. In that case, you must configure your IdP to send a single value without a comma for each group membership. For example, if your IdP sends the Group DN (a comma-separated list), by default, you must configure IdP to send the Group CN (Common Name) instead.
    - `lastname` (string, required): The IdP attribute mapped to the user's last name.
  - `metadata_url` (string): Specify your IdP SSO URL, which is a fixed, read-only value based on your tenant's URL.
  - `name` (string, required): The name of the SSO integration.
  - `new_domain_value` (string): If you want to update the domain value, include a new unique domain.
Responses:
- 200: OK
  - `reply` (boolean)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Delete authentication settings by domain

[only XSIAM]

> Delete all authentication settings for the specified domain. \
> \
> \*\*Note: \*\* The first configuration on the tenant is the default configuration and cannot be deleted.\
> \
> You must have \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Delete all authentication settings for the specified domain. \
> \
> \*\*Note: \*\* The first configuration on the tenant is the default configuration and cannot be deleted.\
> \
> You must have \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Delete all authentication settings for the specified domain. \
> \
> \*\*Note: \*\* The first configuration on the tenant is the default configuration and cannot be deleted.\
> \
> You must have \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Delete all authentication settings for the specified domain. \
> \
> \*\*Note: \*\* The first configuration on the tenant is the default configuration and cannot be deleted.\
> \
> You must have \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Authentication settings`

**POST** `/public_api/v1/authentication-settings/delete` (post-public_api-v1-authentication-settings-delete)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
  - `domain` (string): The domain whose authentication settings you want to delete.
Responses:
- 200: OK
  - `reply` (boolean)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]

## Get authentication settings for all configured domains

[only XSIAM]

> Get all the authentication settings for every configured domain in the tenant.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Get all the authentication settings for every configured domain in the tenant.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get all the authentication settings for every configured domain in the tenant.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Get all the authentication settings for every configured domain in the tenant.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Authentication settings`

[only XSIAM XDR CLOUD]

**POST** `/public_api/v1/authentication-settings/get/settings` (post-public_api-v1-authentication-settings-get-settings)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (array of object)
    - `advanced_settings` (object)
      - `authn_context_enabled` (boolean)
      - `force_authn` (object)
      - `idp_single_logout_url` (string)
      - `relay_state` (string)
      - `service_provider_private_key` (string)
      - `service_provider_public_cert` (string)
    - `default_role` (string)
    - `domain` (string)
    - `idp_certificate` (string)
    - `idp_enabled` (boolean)
    - `idp_issuer` (string)
    - `idp_sso_url` (string)
    - `is_account_role` (string)
    - `mappings` (object)
      - `email` (string)
      - `firstname` (string)
      - `group_name` (string)
      - `lastname` (string)
    - `metadata_url` (string)
    - `name` (string)
    - `sp_entity_id` (string)
    - `sp_logout_url` (string)
    - `sp_url` (string)
    - `tenant_id` (string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[only AGENTIX]

**POST** `/public_api/v1/authentication-settings/get/settings` (post-public_api-v1-authentication-settings-get-settings)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (array of object)
    - `advanced_settings` (object)
      - `authn_context_enabled` (boolean)
      - `force_authn` ()
      - `idp_single_logout_url` (string)
      - `relay_state` (string)
      - `service_provider_private_key` (string)
      - `service_provider_public_cert` (string)
    - `default_role` ()
    - `domain` (string)
    - `idp_certificate` (string)
    - `idp_enabled` (boolean)
    - `idp_issuer` (string)
    - `idp_sso_url` (string)
    - `is_account_role` ()
    - `mappings` (object)
      - `email` (string)
      - `firstname` (string)
      - `group_name` (string)
      - `lastname` (string)
    - `metadata_url` (string)
    - `name` (string)
    - `sp_entity_id` (string)
    - `sp_logout_url` (string)
    - `sp_url` (string)
    - `tenant_id` (string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[/only]

[shared B0008]

## Get IdP metadata

[only XSIAM]

> Get the metadata for all IdPs.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> Required license: \*\*Cortex XSIAM Premium\*\* or \*\*Cortex XSIAM Enterprise\*\* or \*\*Cortex XSIAM NG SIEM\*\*

[/only]

[only XDR]

> Get the metadata for all IdPs.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> \*\*Required license:\*\* Cortex XDR.

[/only]

[only CLOUD]

> Get the metadata for all IdPs.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[only AGENTIX]

> Get the metadata for all IdPs.\
> \
> \*\*RBAC permissions:\*\* Configurations > Access Management > View\
> \
> Required license: \*\*Cortex AgentiX Enterprise\*\* or \*\*Cortex AgentiX Base\*\*

[/only]

Server: `https://api-yourfqdn`

Tag `Authentication settings`

**POST** `/public_api/v1/authentication-settings/get/metadata` (post-public_api-v1-authentication-settings-get-metadata)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Request body (application/json):
- `request_data` (object)
Responses:
- 200: OK
  - `reply` (object)
    - `sp_entity_id` (string)
    - `sp_logout_url` (string)
    - `sp_url` (string)
    - `tenant_id` (string)
- 400: Bad Request. Got an invalid JSON.
  - `reply`
- 401: Unauthorized access. An issue occurred during authentication. This can indicate an incorrect key, id, or other invalid authentication parameters.
  - `reply`
- 402: Unauthorized access. User does not have the required license type to run this API.
  - `reply`
- 403: Forbidden access. The provided API Key does not have the required RBAC permissions to run this API.
  - `reply`
- 500: Internal server error. A unified status for API communication type errors.
  - `reply`

[shared B0008]
