# Datasets named by vendor and product

Path: Cortex XSIAM Documentation > Reference and developer docs > Cortex XSIAM XQL > Get started with XQL > Datasets and presets > Datasets named by vendor and product
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/get-started-with-xql/datasets-and-presets/datasets-named-by-vendor-and-product
Products: cortex-xsiam
Summary: Sources that write to a dataset named in the format <Vendor>_<Product>_raw.
The following sources write to a dataset named in the format `<Vendor>_<Product>_raw`:

| Source | Notes |
| --- | --- |
| AWS CloudTrail and Amazon CloudWatch |  |
| Checkpoint FW1/VPN1 |  |
| Database data (MySQL, PostgreSQL, MSSQL, and Oracle) |  |
| Elasticsearch Filebeat |  |
| Elasticsearch Winlogbeat | If the vendor and product are not specified in the Winlogbeat profile’s configuration file, Cortex XSIAM creates a default dataset called `microsoft_windows_raw`. |
| Fortinet Fortigate |  |
| Google Kubernetes Engine (GKE) |  |
| JSON or text logs from third-party source over HTTP |  |
| Logs from third-party source over FTP, FTPS, or SFTP |  |
| NetFlow | Only when configured. The default dataset is `ip_flow_ip_flow_raw`. |
| Network Share logs |  |

Syslog and CEF sources write to a dataset named in the format `<CEFVendor>_<CEFProduct>_raw`.
