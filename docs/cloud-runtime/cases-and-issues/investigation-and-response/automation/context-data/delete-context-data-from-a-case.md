# Delete context data from a case

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Context data > Delete context data from a case
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/context-data/delete-context-data-from-a-case
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/context-data/delete-context-data-from-a-case
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/delete-context-data-from-a-case
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Delete context data from a case.

Run the `!deleteParentIncidentContext` command to delete all context data or a specific key in the **Case War Room** or issue **War Room**.

Use the issue War Room

1. Open an issue and select the **War Room** tab.
2. Run the `!deleteParentIncidentContext` command.

Use the case War Room

1. Open a case and switch to the **Detailed View**.
2. Select the **Case War Room** tab.
3. Run the `!deleteParentIncidentContext` command.

Example 42. Example

The following example deletes the key and value `hello:world` from the case or issue context.

```programlisting
!deleteParentIncidentContext key="hello" value="world"
```
