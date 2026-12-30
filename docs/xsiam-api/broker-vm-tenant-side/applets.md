# Applets

Path: Cortex XSIAM APIs > Broker VM (Tenant-Side) > Applets
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-tenant-side/applets
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-tenant-side/applets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Server: https://api-{fqdn}
API version: 1.0.0

Configure, (de)activate, and inspect the **applets** that run on a broker. The same five generic endpoints (`get` / `config` / `activate` / `deactivate` / `scan_now`-or-cert) are reused for every applet, with the request and response body shape determined by the `applet_name` path parameter.

See the [Broker Applet Configuration Schemas](broker-papi-tables.md) table.

Operations that exist only for one applet are also surfaced in this tag for navigation convenience (`downloadWefCert` for `wec`, `networkMapperScanNow` for `network_mapper`).


## Parts

- [Part 2](applets--02-get-an-applet-s-configuration-and-status.md)
- [Part 3](applets--03-part-3.md)
- [Part 4](applets--04-edit-an-applet-s-configuration.md)
- [Part 5](applets--05-part-5.md)
- [Part 6](applets--06-activate-an-applet-with-a-configuration.md)
- [Part 7](applets--07-part-7.md)
- [Part 8](applets--08-deactivate-an-applet.md)
- [Part 9](applets--09-trigger-an-immediate-network-mapper-scan.md)
