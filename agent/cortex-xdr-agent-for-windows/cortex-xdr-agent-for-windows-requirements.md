---
description: >-
  Windows endpoints must meet the following requirements to install the Cortex
  XDR agent.
tags:
  - cortex-xdr-agent
  - cortex-xdr-agent-9.4
---

# Cortex XDR agent for Windows requirements

The following requirements apply to standard and VDI Windows endpoints:

<table data-search="false"><thead><tr><th>Requirement</th><th>Specification</th></tr></thead><tbody><tr><td>Processor</td><td><ul><li>Intel Pentium Dual Core or later with SSE2 instruction set support</li><li>AMD Opteron/Athlon 64 or later with SSE2 instruction set support</li><li>ARM (A64) with Windows 11 23H2 (release 10.0.22631) and later</li></ul></td></tr><tr><td>RAM</td><td>2GB minimum</td></tr><tr><td>Hard disk space</td><td>5GB minimum; 20 GB recommended</td></tr><tr><td>Operating system versions</td><td>Palo Alto Networks supports the Cortex XDR agent on many operating systems, virtual environments, and virtual applications. To determine the minimum Cortex XDR agent release for a specific operating system, environment, or application, refer to the Windows section of <a href="https://app.gitbook.com/o/r4DIGbR5VLvkZy3gAYsu/s/fZ8QSMnkjnXpuOeuRcam/">Where can I install the Cortex XDR Agent </a>in the Palo Alto Networks Compatibility Matrix.</td></tr><tr><td>Networking</td><td><ul><li>Allow communication on the TCP port from the Cortex XDR agent to server (the default is port 443).</li><li>Allow the Cortex XDR management console and agent to communicate with external and internal resources required for enforcing endpoint protection.</li></ul></td></tr><tr><td>.NET</td><td><ul><li>Windows 8—.NET 4.5</li><li>Windows 8.1—.NET 4.5.1</li><li>Windows 10 and later releases—.NET 4.6</li><li>Windows Server 2008 R2—.NET 3.5 SP1 or .NET 3.5.1</li><li>Windows Server 2012—.NET 4.5</li><li>Windows Server 2012 R2 and later supported Windows releases—.NET 4.5.1</li></ul></td></tr><tr><td>Applications and utilities</td><td><ul><li>Windows Accessories (Notepad) to view logs</li></ul></td></tr><tr><td>Localization</td><td>To set the language (English, German, Japanese, Spanish, French, Chinese Simplified, Chinese Traditional) of the Cortex XDR agent console, you must install the corresponding language pack.</td></tr></tbody></table>
