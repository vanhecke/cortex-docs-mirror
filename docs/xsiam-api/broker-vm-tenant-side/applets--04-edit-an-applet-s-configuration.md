# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 4 of 9

## Edit an applet's configuration

> Replace the configuration of an **already-active** applet on a\
> broker. The request body shape is determined by `applet_name`\
> — see the `oneOf` under `requestBody.content.schema`.\
> \
> The endpoint is **destructive**: the new configuration replaces\
> the prior one in full. Use [`getApplet`](#operation/getApplet)\
> first to fetch the current shape, mutate it locally, then\
> submit. Sensitive fields such as passwords / SSH keys / private\
> keys are returned masked or omitted by `getApplet`, so partial\
> edits work as long as you either re-supply the secret or leave\
> the masked sentinel verbatim.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `400 Bad Request` — `applet_name` is not one of the supported\
>   applets, or the body fails Pydantic validation for the\
>   targeted applet's schema.\
> - `404 Not Found` — broker is unknown.\
> - `409 Conflict` — broker is disconnected, or applet is not\
>   currently active (use `activate` instead).

