---
tags:
  - cortex-xdr
---

# Known Issues

These are the known issues in this release.

| ISSUE ID    | DESCRIPTION                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPATR-40846 | GlobalProtect misdetects Cortex XDR presence on the device. Specifically, when Cortex XDR Agent 9.1.x is installed, the GlobalProtect HIP check reports the Cortex XDR host firewall as disabled (or omits it from the HIP report), even though the firewall is active. This can cause HIP policies that require an enabled firewall to fail. Cortex XDR protection itself is unaffected. The affected version breakdown and fixes are available [here](https://cortex-docs.paloaltonetworks.com/global-protect-and-cortex-xdr/). |
