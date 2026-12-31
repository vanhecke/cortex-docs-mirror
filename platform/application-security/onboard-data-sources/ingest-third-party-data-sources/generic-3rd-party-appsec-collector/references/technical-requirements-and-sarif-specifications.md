# Reference A: System requirements
> Review system requirements before uploading SARIF findings.
Applies to: APPSEC
src: application-security/application-security/onboard-data-sources/ingest-third-party-data-sources/generic-3rd-party-appsec-collector/references/technical-requirements-and-sarif-specifications

Before utilizing a Collector, verify the following system requirements.

| Requirement | Description |
|---|---|
| Input Format | Valid SARIF v2.1.0 JSON strictly adhering to the standard. The collector will not ingest files with invalid formats or schema violations. |
| File Size | Maximum 10 MB per upload. Larger files must be split. |
| Network | Outbound HTTPS (port 443) access to the public API. TLS 1.2+ required. |
