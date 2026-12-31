# Investigation and response
Applies to: DSPM
Other versions: AGENTIX `../detect-investigate-and-respond-to-threats/investigation-and-response.md`; CLOUD-PM `../cases-and-issues/investigation-and-response.md`; CLOUD-RT `../cases-and-issues/investigation-and-response~cloud-rt.md`; XSIAM `../detect-investigate-and-respond-to-threats/investigation-and-response~xsiam.md`
src: data-security-documentation/issue-management/investigation-and-response

Investigation and response in Cortex Data Security provides a specialized toolset for uncovering and neutralizing risks to your sensitive data. Unlike traditional security workflows that focus on malware or host forensics, Cortex Data Security investigation is focused on the relationship between identities, cloud infrastructure, and data sensitivity. By understanding the "blast radius" of a potential threat, you can prioritize remediation for assets that contain your most critical information, such as PII or proprietary code.

## Investigation and response tools

Once your environment is configured, you can use the following components to investigate and resolve data risks:

* **Investigate issues**: The central hub for reviewing data-security-specific violations, such as misconfigured storage buckets or exposed databases.
* **Graph Search (Asset Graph)**: A visual tool to map the connections between identities and data, revealing the "attack paths" to sensitive assets.
* **Asset investigation**: Detailed "Asset Cards" that provide sensitivity levels, exposure status, and security history for any data resource.
* **Cortex Assistant**: A natural-language interface for asking complex questions like, "Which internet-exposed S3 buckets contain sensitive PII?"
* **Automation and playbooks**: Pre-built workflows to notify data owners or automatically revoke excessive permissions.
* **XQL queries**: Advanced granular searches across specialized Cortex Data Security datasets like `ds_inventory` and `ds_findings`.

## Examples of investigation and response

* **Remediating data exposure**: Identifying an exposed production database and using the Action Center to immediately modify its resource policy.
* **Identity risk assessment**: Using Graph Search to identify all sensitive data assets accessible to a high-risk or compromised cloud user.

**Note:**
**Note:** For more information on these shared platform tools, see the [Cortex Cloud Investigation and response documentation](../cases-and-issues/investigation-and-response~cloud-rt.md).
