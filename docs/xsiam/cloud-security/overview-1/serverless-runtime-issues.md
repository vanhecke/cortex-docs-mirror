# Serverless runtime issues

Path: Cortex XSIAM Documentation > Cloud Security > Serverless function runtime security > Serverless runtime issues
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/overview-1/serverless-runtime-issues
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/serverless-function-runtime-security/serverless-runtime-issues
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Investigate Cortex XSIAM serverless runtime issues from process, network, and filesystem policy violations.

You can view all serverless function issues detected by an agent and generated from policy violations under **Issues** (under Cases & Issues) inventories.

Every policy violation creates an issue per type:

* Process activity - enables specifying specific allowed list processes, blocking all processes except the main process and detecting crypto mining attempts.
* Network activity - enables monitoring and enforcement of DNS resolutions, inbound and outbound network connections.
* Filesystem activity - enables defining specific paths in an allowed or denied list.

Additional issues from specific policy violation are raised, which include the same cloud provider, region, runtime, function name, function version, issue name and issue description, will be suppressed.

The **Issues** page includes the following information indicating unique serverless function issues raised by agents:

- Domain: For serverless, this is set to **Security**.
- Category: For serverless, this is set to **Cloud**.
- Name: Serverless function Network Policy violation for outbound ports
- Name: Serverless function Network Policy violation for listening ports
- Name: Serverless function Network Policy violation for DNS
- Name: Serverless function Network Policy violation for IPs
- Name: Serverless function File system Policy violation
- Name: Serverless function Process Policy violation
- Detection method: For serverless, this is set to **XDR agent**.
- Severity: For serverless, this is always set to **High**.
- Cloud Function Runtime: Python
- Cloud Function Runtime: Node.JS
- Cloud Function Request ID: Instance id from the cloud provider.

> **Note:** ### Note
>
> **Note:** Issues triggered within 24 hours, sharing the same name and description, will be aggregated into cases along with issues from the same function per execution.
