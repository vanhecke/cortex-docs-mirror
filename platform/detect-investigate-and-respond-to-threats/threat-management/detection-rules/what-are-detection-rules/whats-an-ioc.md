# What's an IOC?
> Learn how Cortex IOC rules detect known malicious or suspicious artifacts.
Applies to: XSIAM XDR
Other versions: CLOUD-RT `../../../../threat-management/detection-rules/what-are-detection-rules/whats-an-ioc.md`
src: cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-an-ioc, cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/detection-rules/whats-an-ioc

[only XDR]

**What's an IOC?**

**Note:**
### Notice

Managing IOCs requires a Cortex XDR Pro license.

[/only]

Indicators of compromise (IOCs) enable Cortex to generate issues about known malicious objects on endpoints across the organization. You can load collections of IOCs from threat-intelligence sources into Cortex or define them individually.

**Note:**
Cortex supports a maximum of 4,000,000 IOCs.

You can define the following types of IOCs:

* Full path
* File name
* Domain
* Destination IP address
* MD5 hash
* SHA256 hash

After you load or define IOCs, the tenant checks for matches in the xdr\_data dataset that contains all the information collected about the endpoints and the network. Cortex looks for IOC matches in all data collected in the past and continues to evaluate any new data it receives in the future.

Issues for IOCs are identified by the source type of the IOC.
