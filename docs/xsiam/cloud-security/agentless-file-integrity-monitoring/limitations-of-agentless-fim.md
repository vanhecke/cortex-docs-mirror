# Limitations of agentless FIM

Path: Cortex XSIAM Documentation > Cloud Security > Agentless file integrity monitoring > Limitations of agentless FIM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/agentless-file-integrity-monitoring/limitations-of-agentless-fim
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/agentless-file-integrity-monitoring/limitations-of-agentless-fim
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/agentless-file-integrity-monitoring/limitations-of-agentless-fim
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Learn about the limitations of agentless file integrity monitoring.

Agentless FIM has the following limitations:

* Files larger than 1 MB aren't monitored, and no events are reported for them.
* Symbolic links and special files, such as devices, sockets and pipes, aren't monitored.
* If a scan of a VM detects more than 1,000 changes, no events are reported for that scan.
* Only cloud VM instances are monitored. VM images aren't scanned.
* Directory contents aren't monitored recursively.
