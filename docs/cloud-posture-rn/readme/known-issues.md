# Known Issues

Path: Cortex Cloud Posture Management Release Information > Known Issues
Source: https://cortex-docs.paloaltonetworks.com/cloud-posture-management-rn/readme/known-issues
Products: cortex-cloud, cortex-cloud-posture
The Cortex Cloud Posture Management release includes the following known issues:

| Issue ID | Description |
| --- | --- |
| CRTX-283676 | When scanning container images stored in your registry using **Broker** or **OpenShift** modes, certain compliance rules that evaluate file permission attributes, such as `set-uid` and `set-gid` configurations within the image layers, may not trigger as expected. Consequently, scan findings for these specific permission-based rules may be omitted from your scan results. |
Full compliance rule coverage for container images remains fully functional when scanning via **Outpost** mode.
 |
