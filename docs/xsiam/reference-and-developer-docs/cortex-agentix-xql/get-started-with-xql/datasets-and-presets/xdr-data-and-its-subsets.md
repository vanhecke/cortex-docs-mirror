# xdr_data and its subsets

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Get started with XQL > Datasets and presets > xdr_data and its subsets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/xdr-data-and-its-subsets
Products: cortex-xsiam
Summary: Sources that write to the xdr_data dataset, and the datasets that contain a subset of its fields.
`xdr_data` is the standard, built-in dataset that is available in every Cortex XSIAM instance.

The following sources write to the `xdr_data` dataset:

| Source | Notes |
| --- | --- |
| Cortex Data Lakes |  |
| GlobalProtect access authentication logs | To ensure GlobalProtect access authentication logs are sent to Cortex XSIAM, verify that your PANW firewall’s Log Settings for GlobalProtect has the Cortex Data Lake checkbox selected. |
| PANW EDR |  |
| USB devices connect and disconnect events reported by the agent | You can also query this data with the `device_control` preset. See the following note for capture requirements. |
| Windows Event Collector (WEC) | WEC also writes to `microsoft_windows_raw`. |

> **Note:** To view USB device connect and disconnect events in an XQL query, the Device Configuration of the endpoint profile must be set to Block. Otherwise, the USB events are not captured. The events are also captured when a group of device types are blocked on the endpoints with a permanent or temporary exception in place. For more information, see [Ingest Connect and Disconnect Events of USB Devices](../../../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/harden-endpoint-security/device-control.md).

The following datasets contain a subset of the fields in the `xdr_data` dataset:

| Dataset | Contains | Example source |
| --- | --- | --- |
| `auth_logs` | Authentication logs | Okta |
| `login_logs` | Login logs | WEC |
| `vpn_logs` | VPN logs | GlobalProtect |
