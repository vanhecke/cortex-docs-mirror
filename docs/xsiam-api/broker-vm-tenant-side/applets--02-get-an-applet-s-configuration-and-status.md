# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 2 of 9

## Get an applet's configuration and status

> Return the current configuration and runtime state of a single\
> applet on a single broker. The response shape is determined by\
> `applet_name` — see the `oneOf` under `200.content.schema`.\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `400 Bad Request` — `applet_name` is not one of the supported applets.\
> - `404 Not Found` — broker is unknown.\
> - `409 Conflict` — broker is disconnected.

