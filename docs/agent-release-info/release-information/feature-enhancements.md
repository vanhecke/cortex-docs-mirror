# Feature Enhancements

Path: Cortex XDR Agent Release Information > Cortex XDR Agent 9.4 Release Information > Feature Enhancements
Source: https://cortex-docs.paloaltonetworks.com/xdr-agent-release-notes/release-information/feature-enhancements
Products: cortex-xdr-agent
The following table describes new features in the Cortex XDR agent 9.4 release. The release will be divided into three deployments: November 1st, November 15th and November 22nd.

### General

| FEATURE | DESCRIPTION |
| --- | --- |
| Protect Tanzu TAS workloads | Protect your Tanzu Application Service (TAS) environments with the same threat prevention and response you already use on Linux hosts. Generate a Tanzu tile installer from Cortex, deploy the agent to Diego Cells, and apply your existing Linux profiles and endpoint actions such as malware scans and forensics triage. Cortex captures the TAS application, organization, space, and Diego cell behind each endpoint event, so you can tell which application an activity belongs to instead of reading it as unattributed container data. Each Diego Cell also appears in your asset inventory and is scanned for vulnerabilities, with findings tagged by TAS foundation, organization, and space so you can filter your vulnerability dashboards by those fields. |
| Reliable file evidence retrieval | Investigate data loss incidents with complete evidence, even after someone changes or deletes the original file. You can now retrieve the file involved in a blocked or reported data-in-motion issue, including when multiple copies of that file exist. |
| Azure Container Apps runtime protection | Protect your container workloads on Azure Container Apps. The Cortex container-embedded agent can now be deployed to protect and gain visibility into Azure Container Apps. |
| Expanded on-write malware protection | Quarantine malware hidden in scripts, archives, and documents, not only in executables. The Cortex XDR agent now examines every file type as it is written to disk, and you can set Generic File Types to report, or quarantine malicious files. |
| Targeted sensor | Protect sensitive and legacy systems whose owners resist a full endpoint agent by deploying pre-defined security modules. A Targeted agent installation package runs Agentic Endpoint Security and Active Directory Security Posture Management with a minimal footprint, and you can activate full protection later from the endpoints list without reinstalling. Requires either the XDR ONE, AES license, or ITDR add-on. |

### Linux

| FEATURE | DESCRIPTION |
| --- | --- |
| Cloud-optimized Linux agent | Protect Linux virtual machines and Kubernetes workloads with a single eBPF-based agent, built for cloud environments and optimized performance for various workloads. |
| Linux anti-tampering protection | Stop attackers from disabling your Linux endpoint protection. When you enable anti-tampering in the agent profile, the Cortex XDR agent blocks attempts to modify its files or terminate its processes. |
| Linux agentic endpoint security | Protect your Linux endpoints with the same agentic security you already run on Windows and macOS. Agentic Endpoint Security (AES) now runs on Linux. Requires the XDR ONE or AES License. |
| Enriched Linux issue details | Triage issues from Linux workloads with the full cloud and cluster context attached. Issues raised by the Linux agent now carry the Kubernetes cluster, namespace, pod, and container, the running image, and the cloud provider, region, account, and instance. |
| Linux distribution support | Support added for Azure Linux 4.0, from Cortex XDR agent 9.4 |

### MacOS

| FEATURE | DESCRIPTION |
| --- | --- |
| AI-powered script protection | Catch malicious scripts by examining them with a Cortex AI language model on the endpoint. Turn on Cortex AI Language Model Examination in your malware profile to analyze PowerShell, JScript, and Visual Basic files on macOS, or other script types through the new Generic File Types module. |

### Mobile

| FEATURE | DESCRIPTION |
| --- | --- |
| Improved malicious Android apps blocking capabilities | Stop users from interacting with Android apps that Cortex XDR agent has detected as malicious. On devices under mobile device management (MDM), the agent hides the app, ending its processes and removing its icon from the launcher; on unmanaged devices, it pushes the app to the background. |
| Secure QR code scanning | On iOS and Android, avoid phishing sites hidden behind QR codes by checking a link before it opens. Scan a code with the in-app camera or from a saved image, and the app traces the full redirection chain and warns you about malicious or phishing destinations before your browser loads them. You see every redirect the link passes through and whether each one is safe. |
| Report false positive detections | Android users can now report a false positive from the App Info screen. This sends the app details to an administrator for review. If the administrator allowlists the app, it is unblocked automatically. |

### Windows

| FEATURE | DESCRIPTION |
| --- | --- |
| AI-powered behavioral threat protection | Strengthen protection against emerging behavioral threats on your Windows endpoints. AI-powered behavioral threat protection rules come from fleet-wide analysis and reach your endpoints through content updates, and you can turn the protection off in your endpoint profile. |
| Agent downgrade for Windows | Recover Windows endpoints from a problematic agent version by rolling them back to a version you know is stable. You can downgrade one endpoint at a time, up to 200 endpoints from the Action Center, or up to 2,000 endpoints through the public API. |
