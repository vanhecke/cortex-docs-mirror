# What are detection rules?

Path: Cortex Cloud Runtime Security > Threat Management > Detection rules > What are detection rules?
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/detection-rules/what-are-detection-rules
Products: cortex-cloud-runtime, cortex-cloud
Summary: Understand detection rule types that identify threats and generate issues in Cortex Cloud.
Cortex Cloud uses rules to detect the threats in your network and to generate issues. You can add specific detection rules for which you want Cortex Cloud to generate issues. The following are the different types of rules available:

* **Indicators of compromise (IOCs)**: IOCs are used to alert for known artifacts that are considered malicious or suspicious. IOCs are static, simple, and based on the detection of criteria such as SHA256 hashes, IP addresses and domains, file names, and paths. You create IOC rules based on information you gather from various threat-intelligence feeds or as a result of an investigation within Cortex Cloud. For example, if you find out that a certain ransomware uses a certain file hash, you can add the file hash as an IOC and generate an issue if it is detected.
* **Behavioral indicators of compromise (BIOCs)**: BIOCs detect suspicious behavior. As you identify specific activities (network, process, file, registry, etc) that indicate a threat, you create BIOCs that can alert you when the behavior is detected. If you enable **Cortex Cloud Analytics**, Cortex Cloud can use [Analytics BIOCs](../analytics/analytics-overview.md) (ABIOCs) to establish baseline behavior and detect any deviation from this behavior.
* **Correlation Rules**: Correlation rules help you analyze the relationship between multiple events from multiple sources by using the Cortex Query Language (XQL) based engine.
* **YARA Rules**: YARA file scanning runs custom YARA rules against files on Windows endpoint disks. Import YARA rules into Cortex Cloud, select the rules and target endpoints, and optionally include or exclude paths. The Cortex XDR agent scans the file system on each target endpoint. Each file that matches a rule is listed in the **Action Center** and is recorded as an event in the `xdr_yara_scan_data` dataset.
