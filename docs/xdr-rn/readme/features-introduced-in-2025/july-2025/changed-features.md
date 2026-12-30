# Changed Features

Path: Cortex XDR 6.x Release Information > Release Information > Features Introduced in 2025 > July 2025 > Changed Features
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-6.x-rn/readme/features-introduced-in-2025/july-2025/changed-features
Products: cortex-xdr
The Cortex XDR 4.2 release includes the following changes to existing functionality:

| COMPONENT | AREA | DESCRIPTION |
| --- | --- | --- |
| Issue Counts | Improved FW alert count labels | FW alert deduplication now shows up to 1,000 alert counts. To simplify visualization, larger quantities display as 1000+. |
| User Name Field | Expanded Character Limit for Case User Name Field | The character limit of the Case User Name field has been increased to accommodate longer user names and improve search functionality. |
| BAS tools | BAS (Breach and Attack simulation) tools | Changed product behavior, when BAS (Breach and Attack simulation) tools are identified. |
Currently, only the simulation itself is terminated, while the BAS tool continues to run.
New Behavior: BAS tools will be treated like any other malicious process, unless the new BAS tool mode in malware profile is switched on.
 |
| Broker VM       | Agent installer and content caching               | When using the Broker VM for the agent installer and content caching, you must use a minimum of an 8-core processor and increase the disk requirement to 1024 GB, instead of the previous 512 GB minimum requirement.                                                                                                                          |
