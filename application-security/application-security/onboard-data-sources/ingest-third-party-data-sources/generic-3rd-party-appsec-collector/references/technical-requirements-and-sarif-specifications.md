---
description: Review system requirements before uploading SARIF findings.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: System requirements

Before utilizing a Collector, verify the following system requirements.

| Requirement  | Description                                                                                                                               |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Input Format | Valid SARIF v2.1.0 JSON strictly adhering to the standard. The collector will not ingest files with invalid formats or schema violations. |
| File Size    | Maximum 10 MB per upload. Larger files must be split.                                                                                     |
| Network      | Outbound HTTPS (port 443) access to the public API. TLS 1.2+ required.                                                                    |
