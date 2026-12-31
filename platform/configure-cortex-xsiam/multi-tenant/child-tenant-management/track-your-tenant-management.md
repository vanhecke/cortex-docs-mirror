# Track your tenant management
> Track Cortex child tenant connection status, pairing, synchronization, and centrally managed security configurations.
Applies to: XSIAM XDR
src: cortex-xsiam/configure-cortex-xsiam/multi-tenant/child-tenant-management/track-your-tenant-management, cortex-xdr/onboard-cortex-xdr/multi-tenant/child-tenant-management/track-your-tenant-management

To view child tenant details, in Cortex, select Settings → Configurations → **Tenant Management**.

The **Tenant Management** page displays the following information about each of your child tenants:

| Field | Description |
|---|---|
| [icon: alert status] (Status Indicator) | Identifies whether the child tenant is connected. |
| Tenant ID | The Cortex tenant ID. |
| Tenant name | Name you defined during the pairing process or during child tenant activation. |
| Account ID | The CSP account ID. |
| Account name | Name of the parent tenant. |
| Pairing status | Status of the child paring process:

- Pending

- Paired

- Approved

- Declined

- Pending

- Paired to another

- Not Paired

[only XSIAM]

|
| Last sync | Timestamp of the last security action sync initiated by the parent tenant. |
| BIOC Rules & exceptions | Name of the configuration managing the BIOC rules and exceptions actions. |
| Starred issues policy | Name of the configuration managing the starred incidents policy actions. |
| Issue exclusion | Name of the configuration managing the alert exclusion actions. |
| Profiles | Name of the configuration managing the profile actions. |
| Allow/Block Lists | Name of the configuration managing the allow list and block list actions. |
| Region | **Note**
This field is not enabled by default. To enable this, contact your support team.
Region of child tenant.
|

[/only]

[only XDR]

|
| Last sync | Timestamp of the last security action sync initiated by the parent tenant. |
| BIOC Rules & exceptions | Name of the configuration managing the BIOC rules and exceptions actions. |
| Starred incidents policy | Name of the configuration managing the starred incidents policy actions. |
| Alert exclusion | Name of the configuration managing the alert exclusion actions. |
| Profiles | Name of the configuration managing the profile actions. |
| Allow/Block Lists | Name of the configuration managing the allow list and block list actions. |
| Region | **Note**
This field is not enabled by default. To enable this, contact your support team.
Region of child tenant.
|

[/only]
