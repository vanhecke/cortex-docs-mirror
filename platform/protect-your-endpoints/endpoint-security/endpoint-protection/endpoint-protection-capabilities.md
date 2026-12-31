# Endpoint protection capabilities
> Explore Cortex XSIAM endpoint protection capabilities and their supported platforms.
Applies to: XSIAM
Other versions: CLOUD-RT `../../../endpoint-security/endpoint-protection/endpoint-protection-capabilities.md`; XDR `../../endpoint-protection/endpoint-protection-capabilities.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-capabilities

Security profiles include protection capabilities that you can configure for supported platforms.

### Platform support

Use this matrix to find the platforms that support each capability. The sections below describe the available configuration options.

| Capability | Windows | macOS | Linux (Standard) | Linux (Cloud Optimized) | Android | iOS |
|---|---|---|---|---|---|---|
| Agentic Endpoint Security (AES) | Supported | Supported | Supported | | | |
| Browser exploit protection | Supported | Supported | | | | |
| Logical exploits protection | Supported | Supported | | | | |
| Known vulnerable processes protection | Supported | Supported | Supported | | | |
| Exploit protection for additional processes | Supported | Supported | Supported | | | |
| Operating system exploit protection | Supported | Supported | Supported | | | |
| Unpatched vulnerabilities protection | Supported | | | | | |
| Behavioral threat protection | Supported | Supported | Supported | (Threat Detection Engine) | | |
| Credential gathering protection | Supported | Supported | Supported | | | |
| Anti-webshell protection | Supported | Supported | Supported | | | |
| Financial malware threat protection | Supported | Supported | Supported | | | |
| Cryptominers protection | Supported | Supported | Supported | | | |
| In-process shellcode protection | Supported | | | | | |
| Ransomware protection | Supported | Supported | | | | |
| Prevent malicious child process execution | Supported | Supported | Supported | | | |
| Portable executables and DLLs examination | Supported | Supported | Supported | | | |
| ELF files examination | | | Supported | | | |
| Local file threat examination | | | Supported | (Execution only) | | |
| Office files examination | Supported | | | | | |
| JScript files examination | Supported | | | | | |
| Mach-O files examination | | Supported | Supported | | | |
| DMG files examination | | Supported | | | | |
| APK files examination | | | | | Supported | |
| Reverse shell protection | | | Supported | | | |
| Network packet inspection engine | Supported | Supported | | | | |
| Dynamic kernel protection | Supported | | | | | |
| SMS and MMS malicious URL filtering | | | | | | Supported |
| Spam reports | | | | | | Supported |
| Call and message blocking | | | | | | Supported |
| Container-escaping attempts | | | Supported | | | |
| Network URL filtering | | | | | | Supported |
| Cryptocurrency wallets protection | Supported | Supported | | | | |
| LDAP query protection | Supported | | | | | |
| Malicious device protection | | Supported | | | | |
| Execution paths | Supported | | | | | |
| Network locations | Supported | | | | | |
| Removable media | Supported | | | | | |
| Optical drive | Supported | | | | | |

The following sections describe each protection module.

### Agent security profiles

#### Agentic Endpoint Security (AES)

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Discovers agentic software running on the endpoint, such as AI agents, AI coding tools, MCP servers, IDE extensions, browser plugins, and code packages (for example, npm and pip), and remediates risks based on your AES policy. On Windows and macOS, AES also includes Application Control, which allows, blocks, or alerts on programs when they start, based on the policies you set in AES. You turn on AES in the Agent Settings profile. For more information, see [Set up agent settings profiles](../install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md) and [Agentic Endpoint Security with Koi](https://docs.koi.ai/). | [icon: check mark] | [icon: check mark] | [icon: check mark] |

### Exploit security profiles

#### Browser exploit protection

| Description | Windows | macOS |
|---|---|---|
| Browsers can be subject to exploitation attempts from malicious web pages and exploit kits that are embedded in compromised websites. By enabling this capability, the Cortex XDR agent automatically protects browsers from common exploitation attempts. | [icon: check mark] | [icon: check mark] |

#### Logical exploit protection

| Description | Windows | macOS |
|---|---|---|
| Attackers can use existing mechanisms in the operating system, such as DLL-loading processes or built-in system processes, to execute malicious code. By enabling this capability, the Cortex XDR agent automatically protects endpoints from attacks that try to leverage common operating system mechanisms for malicious purposes. | [icon: check mark] | [icon: check mark] |

#### Known vulnerable processes protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Common applications in the operating system, such as PDF readers, Office applications, and even processes that are a part of the operating system itself can contain bugs and vulnerabilities that an attacker can exploit. By enabling this capability, the Cortex XDR agent protects these processes from attacks that try to exploit known process vulnerabilities. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### Exploit protection for additional processes

| Description | Windows | macOS | Linux |
|---|---|---|---|
| To extend protection to third-party processes that are not protected by the default policy from exploitation attempts, you can add additional processes to this capability. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### Operating system exploit protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Attackers commonly leverage the operating system itself to accomplish a malicious action. By enabling this capability, the Cortex XDR agent protects operating system mechanisms such as privilege escalation and prevents them from being used for malicious purposes. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### Unpatched vulnerabilities protection

| Description | Windows |
|---|---|
| If you have Windows endpoints in your network that are unpatched and exposed to a known vulnerability, Palo Alto Networks strongly recommends that you upgrade to the latest Windows Update that has a fix for that vulnerability. If you choose not to patch the endpoint, the Unpatched Vulnerabilities Protection capability allows the Cortex XDR agent to apply a workaround to protect the endpoints from the known vulnerability. | [icon: check mark] |

### Malware security profiles

#### Behavioral threat protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents sophisticated attacks that leverage built-in OS executables and common administration utilities by continuously monitoring endpoint activity for malicious causality chains. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized (as Threat Detection Engine) |

#### Credential gathering protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Targets attempts to access and harvest passwords and credentials. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### Anti-webshell protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents web shell attacks by continuously monitoring endpoints for processes that try to drop malicious files. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard |

#### Financial malware threat protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Targets attempts to access or steal financial or banking information. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### Cryptominers protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents cryptomining by monitoring for processes that attempt to locate or steal cryptocurrencies. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### In-process shellcode protection

| Description | Windows |
|---|---|
| Targets attempts to run in-process shellcode that loads malicious code. | [icon: check mark] |

#### Ransomware protection

| Description | Windows | macOS |
|---|---|---|
| Targets encryption based activity associated with ransomware to analyze and halt ransomware before any data loss occurs. | [icon: check mark] | [icon: check mark] |

#### Prevent malicious child process execution

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents script-based attacks used to deliver malware by blocking known targeted processes from launching child processes commonly used to bypass traditional security approaches. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard; Cloud Optimized |

#### Portable executables and DLLs examination

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Analyzes and prevents malicious executable and DLL files from running. | [icon: check mark] | [icon: check mark] | [icon: check mark] Standard |

#### ELF files examination

| Description | Linux |
|---|---|
| Analyzes and prevents malicious ELF files from being executed or written to disk. | [icon: check mark] Standard; Cloud Optimized (execution) |

#### Local file threat examination

| Description | Linux |
|---|---|
| Analyzes and quarantines malicious PHP files arriving from the web server. | [icon: check mark] Standard; Cloud Optimized |

#### Office files examination

| Description | Windows |
|---|---|
| Analyzes and prevents malicious macros embedded in Microsoft Office files from running. | [icon: check mark] |

#### JScript files examination

| Description | Windows |
|---|---|
| Analyzes and prevents malicious JScript files from being executed or written to disk. | [icon: check mark] |

#### Mach-O files examination

| Description | macOS | Linux |
|---|---|---|
| Analyzes and prevents malicious Mach-O files from loading and running. | [icon: check mark] | [icon: check mark] Standard |

#### DMG files examination

| Description | macOS |
|---|---|
| Analyzes and prevents malicious DMG files from running. | [icon: check mark] |

#### APK files examination

| Description | Android |
|---|---|
| Analyzes and prevents malicious APK files from running. | [icon: check mark] |

#### Reverse shell protection

| Description | Linux |
|---|---|
| Detects suspicious or abnormal network activity from shell processes and terminate the malicious shell process. | [icon: check mark] Standard; Cloud Optimized |

#### Network packet inspection engine

| Description | Windows | macOS |
|---|---|---|
| Analyzes network packet data to detect malicious behavior. | [icon: check mark] | [icon: check mark] |

#### Dynamic kernel protection

| Description | Windows |
|---|---|
| Protect the endpoint from kernel-level threats such as bootkits, rootkits, and susceptible drivers. | [icon: check mark] |

#### SMS and MMS malicious URL filtering

| Description | iOS |
|---|---|
| Filter, report, or block (iOS only) malicious URLs received in SMS/MMS messages. | [icon: check mark] |

#### Spam reports

| Description | iOS |
|---|---|
| Report suspected spam messages. | [icon: check mark] |

#### Call and message blocking

| Description | iOS |
|---|---|
| Block unwanted calls and messages. | [icon: check mark] |

#### Container-escaping attempts

| Description | Linux |
|---|---|
| Detect container-escaping attempts. | [icon: check mark] Standard; Cloud Optimized |

#### Network URL filtering

| Description | iOS |
|---|---|
| URL filtering for supervised devices. | [icon: check mark] |

#### Cryptocurrency wallets protection

| Description | Windows | macOS |
|---|---|---|
| Protection for cryptocurrency wallets stored on endpoints. | [icon: check mark] | [icon: check mark] |

#### LDAP query protection

| Description | Windows |
|---|---|
| Analyze and act upon suspicious LDAP queries sent by the agent to a Domain Controller, to detect and block Active Directory reconnaissance attacks. | [icon: check mark] |

#### Malicious device protection

| Description | macOS |
|---|---|
| Protect your systems from unauthorized hardware attacks and malicious USB devices. The Malicious Device Prevention module identifies and blocks Human Interface Device (HID) tools, such as the "USB Rubber Ducky", that exploit device trust to inject unauthorized keystrokes and similar actions. This feature reduces the physical attack surface, and prevents hardware-based social engineering threats from compromising data. | [icon: check mark] |

### Restriction security profiles

#### Execution paths

| Description | Windows |
|---|---|
| Restrict the locations from which executable files can run. | [icon: check mark] |

#### Network locations

| Description | Windows |
|---|---|
| Restrict access to network locations except those you explicitly trust. | [icon: check mark] |

#### Removable media

| Description | Windows |
|---|---|
| Restrict executable files that users can launch from external drives. | [icon: check mark] |

#### Optical drive

| Description | Windows |
|---|---|
| Restrict executable files that users can launch from connected optical disc drives. | [icon: check mark] |
