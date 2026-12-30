# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Part: 6 of 9

## Activate an applet with a configuration

> Activate an applet on a broker, supplying its configuration in\
> the same body shape that [`editApplet`](#operation/editApplet)\
> accepts. If the applet is already active, the call is rejected\
> with `409` (use `editApplet` instead).\
> \
> **Required permission:** Data Broker > Broker Service > View/Edit.\
> \
> - `400 Bad Request` — invalid `applet_name` or schema validation failure.\
> - `404 Not Found` — broker is unknown.\
> - `409 Conflict` — broker is disconnected, or applet is already active.

