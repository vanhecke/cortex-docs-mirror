---
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Known Issues

The Cortex Cloud Posture Management release includes the following known issues:

| Issue ID    | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| CRTX-283676 | <p>When scanning container images stored in your registry using <strong>Broker</strong> or <strong>OpenShift</strong> modes, certain compliance rules that evaluate file permission attributes, such as <code>set-uid</code> and <code>set-gid</code> configurations within the image layers, may not trigger as expected. Consequently, scan findings for these specific permission-based rules may be omitted from your scan results.</p><p>Full compliance rule coverage for container images remains fully functional when scanning via <strong>Outpost</strong> mode.</p> |
