# Reference A: System requirements

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Ingest third-party data sources > Generic 3rd Party AppSec Collector > References > Reference A: System requirements
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/ingest-third-party-data-sources/generic-3rd-party-appsec-collector/references/technical-requirements-and-sarif-specifications
Products: cortex-cloud, appsec
Summary: Review system requirements before uploading SARIF findings.
Before utilizing a Collector, verify the following system requirements.

| Requirement | Description |
| --- | --- |
| Input Format | Valid SARIF v2.1.0 JSON strictly adhering to the standard. The collector will not ingest files with invalid formats or schema violations. |
| File Size | Maximum 10 MB per upload. Larger files must be split. |
| Network | Outbound HTTPS (port 443) access to the public API. TLS 1.2+ required. |
