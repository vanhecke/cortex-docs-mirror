# Configure the engine to call the server without using a proxy

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Engines > Configure engines > Configure the engine to call the server without using a proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/configure-engines/configure-the-engine-to-call-the-server-without-using-a-proxy
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime

In some cases, due to specific environment architecture, you may need to configure the engine to use a proxy when working with integrations, but not use a proxy when calling the Cortex Cloud tenant.

1.  On the computer where you have installed the engine, go to the directory for `d1.conf` file.

    For RPM, DEB, Shell go to `/usr/local/demisto`.
2.  Add the following configuration:

| Key | Value |
| --- | --- |
| **`engine.to.server.proxy`** | **`false`** (default is **`true`**) |
