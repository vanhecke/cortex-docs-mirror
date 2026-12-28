---
description: Learn about the limitations of agentless file integrity monitoring.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
---

# Limitations of agentless FIM

Agentless FIM has the following limitations:

* Files larger than 1 MB aren't monitored, and no events are reported for them.
* Symbolic links and special files, such as devices, sockets and pipes, aren't monitored.
* If a scan of a VM detects more than 1,000 changes, no events are reported for that scan.
* Only cloud VM instances are monitored. VM images aren't scanned.
* Directory contents aren't monitored recursively.
