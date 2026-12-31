# Endpoint protection capabilities
> The endpoint protection capabilities vary depending on the platform (operating system) that is used on each of your endpoints.
Applies to: CLOUD-RT
Other versions: XDR `../../protect-your-endpoints/endpoint-protection/endpoint-protection-capabilities.md`; XSIAM `../../protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-capabilities.md`
src: cortex-cloud-runtime-security/endpoint-security/endpoint-protection/endpoint-protection-capabilities

Each security profile provides a tailored list of protection capabilities that you can configure for the platform you select. The following table describes the protection capabilities you can customize in a security profile. The table also indicates which platforms support the protection capability (a dash (—) indicates the capability is not supported).

**Note:**
The **Linux** column lists the capabilities for agents installed with the **Standard** agent type. For Cloud Optimized agents, see Capabilities by agent type.

| Protection capability | Windows | Mac | Linux |
|---|---|---|---|
| Exploit security profiles | | | |
| **Browser exploits protection**
Browsers can be subject to exploitation attempts from malicious web pages and exploit kits that are embedded in compromised websites. By enabling this capability, the Cortex XDR agent automatically protects browsers from common exploitation attempts.
| [icon: check mark] | [icon: check mark] | — |
| **Logical exploits protection**
Attackers can use existing mechanisms in the operating system—such as DLL-loading processes or built in system processes—to execute malicious code. By enabling this capability, the Cortex XDR agent automatically protects endpoints from attacks that try to leverage common operating system mechanisms for malicious purposes.
| [icon: check mark] | [icon: check mark] | — |
| **Known vulnerable processes protection**
Common applications in the operating system, such as PDF readers, Office applications, and even processes that are a part of the operating system itself can contain bugs and vulnerabilities that an attacker can exploit. By enabling this capability, the Cortex XDR agent protects these processes from attacks which try to exploit known process vulnerabilities.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Exploit protection for additional processes**
To extend protection to third-party processes that are not protected by the default policy from exploitation attempts, you can add additional processes to this capability.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Operating system exploit protection**
Attackers commonly leverage the operating system itself to accomplish a malicious action. By enabling this capability, the Cortex XDR agent protects operating system mechanisms such as privilege escalation and prevents them from being used for malicious purposes.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Unpatched vulnerabilities protection**
If you have Windows endpoints in your network that are unpatched and exposed to a known vulnerability, Palo Alto Networks strongly recommends that you upgrade to the latest Windows Update that has a fix for that vulnerability. If you choose not to patch the endpoint, the Unpatched Vulnerabilities Protection capability allows the Cortex XDR agent to apply a workaround to protect the endpoints from the known vulnerability.
| [icon: check mark] | — | — |
| Malware security profiles | | | |
| **Behavioral threat protection**
Prevents sophisticated attacks that leverage built-in OS executables and common administration utilities by continuously monitoring endpoint activity for malicious causality chains.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Credential gathering protection**
Targets attempts to access and harvest passwords and credentials.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Anti webshell protection**
Prevents web shell attacks by continuously monitoring endpoints for processes that try to drop malicious files.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Financial malware threat protection**
Targets attempts to access or steal financial or banking information.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Cryptominers protection**
Prevents cryptomining by monitoring for processes which attempt to locate or steal cryptocurrencies.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **In-process shellcode protection**
Targets attempts to run in-process shellcodes that load malicious code.
| [icon: check mark] | — | — |
| **Ransomware protection**
Targets encryption based activity associated with ransomware to analyze and halt ransomware before any data loss occurs.
| [icon: check mark] | [icon: check mark] | — |
| **Prevent malicious child process execution**
Prevents script-based attacks used to deliver malware by blocking known targeted processes from launching child processes commonly used to bypass traditional security approaches.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Portable executables and DLLs examination**
Analyzes and prevents malicious executable and DLL files from running.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **ELF files examination**
Analyzes and prevents malicious ELF files from being executed or written to disk.
| — | — | [icon: check mark] |
| **Local file threat examination**
Analyzes and quarantines malicious PHP files arriving from the web server.
| — | — | [icon: check mark] |
| **Office files examination**
Analyzes and prevents malicious macros embedded in Microsoft Office files from running.
| [icon: check mark] | — | — |
| **JScript files examination**
Analyzes and prevent malicious JScript files from being executed or written to disk.
| [icon: check mark] | — | — |
| **Mach-O files examination**
Analyzes and prevents malicious mach-o files from loading and running.
| — | [icon: check mark] | [icon: check mark] |
| **DMG files examination**
Analyzes and prevents malicious DMG files from running.
| — | [icon: check mark] | — |
| **Reverse shell protection**
Detects suspicious or abnormal network activity from shell processes and terminate the malicious shell process.
| — | — | [icon: check mark] |
| **Network packet inspection engine**
Analyzes network packet data to detect malicious behavior.
| [icon: check mark] | [icon: check mark] | — |
| **Dynamic kernel protection**
Protect the endpoint from kernel-level threats such as bootkits, rootkits, and susceptible drivers.
| [icon: check mark] | — | — |
| **Container-escaping attempts** | — | — | [icon: check mark] |
| **Cryptocurrency wallets protection**
Protection for cryptocurrency wallets stored on endpoints.
| [icon: check mark] | [icon: check mark] | — |
| **LDAP query protection**
Analyze and act upon suspicious LDAP queries sent by the agent to a Domain Controller, to detect and block Active Directory reconnaissance attacks.
| [icon: check mark] | — | — |
| **Malicious device protection**
Protect your systems from unauthorized hardware attacks and malicious USB devices. The Malicious Device Prevention module identifies and blocks Human Interface Device (HID) tools, such as the "USB Rubber Ducky", that exploit device trust to inject unauthorized keystrokes and similar actions. This feature reduces the physical attack surface, and prevents hardware-based social engineering threats from compromising data.
| — | [icon: check mark] | — |
| Restrictions security profiles | | | |
| **Execution paths**
Many attack scenarios are based on writing malicious executable files to certain folders such as the local temp or download folder and then running them. Use this capability to restrict the locations from which executable files can run.
| [icon: check mark] | — | — |
| **Network locations**
To prevent attack scenarios that are based on writing malicious files to remote folders, you can restrict access to all network locations except for those that you explicitly trust.
| [icon: check mark] | — | — |
| **Removable media**
To prevent malicious code from gaining access to endpoints using external media such as a removable drive, you can restrict the executable files, that users can launch from external drives attached to the endpoints in your network.
| [icon: check mark] | — | — |
| **Optical drive**
To prevent malicious code from gaining access to endpoints using optical disc drives (CD, DVD, and Blu-ray), you can restrict the executable files, that users can launch from optical disc drives connected to the endpoints in your network.
| [icon: check mark] | — | — |

### Capabilities by agent type

Agents installed with the **Cloud Optimized** agent type (Linux) support the following capabilities:

* Known vulnerable processes protection
* Exploit protection for additional processes
* Operating system exploit protection
* Threat Detection Engine (Behavioral Threat Protection)
* Credential gathering protection
* Financial malware threat protection
* Cryptominers protection
* Prevent malicious child process execution
* ELF files examination (execution only)
* Local file threat examination
* Reverse shell protection
* Container-escaping attempts

For more information about agent types, see [Install and manage endpoints](../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints.md).
