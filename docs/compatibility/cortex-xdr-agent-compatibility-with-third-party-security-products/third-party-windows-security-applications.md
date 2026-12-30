# Third-party Windows security applications

Path: Cortex XDR Compatibility Matrix > Cortex XDR agent compatibility with third-party security products > Third-party Windows security applications
Source: https://cortex-docs.paloaltonetworks.com/compatibility-matrix/cortex-xdr-agent-compatibility-with-third-party-security-products/third-party-windows-security-applications
Products: cortex-xdr-agent, cortex-xdr
| Application Name | Limitations |
| --- | --- |
| CrowdStrike Falcon | Note that there may be performance implications that cannot be predicted due to usage of multiple applications simultaneously. |
| Microsoft Defender | If a Cortex XDR agent is running alongside Microsoft Defender on endpoints running Windows Server editions, we recommend setting Defender to Passive mode. Note that there may be performance implications that cannot be predicted due to usage of multiple applications simultaneously. |
| Trellix McAfee Solidcore/Solidifier | Running exploit protection and Solidcore/Solidifier in parallel is not supported. All other malware protection functionality—such as local analysis, WildFire analysis, and restriction rules—works as expected. Note that there may be performance implications that cannot be predicted due to usage of multiple applications simultaneously. |
| SentinelOne Singularity XDR | Note that there may be performance implications that cannot be predicted due to usage of multiple applications simultaneously. |
