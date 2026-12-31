# Delete context data from a case
> Delete all or selected Cortex context data from a case.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/context-data/delete-context-data-from-a-case, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/delete-context-data-from-a-case, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/context-data/delete-context-data-from-a-case, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/context-data/delete-context-data-from-a-case, cortex-agentix/configure-cortex-agentix/automations/context-data/delete-context-data-from-a-case

Run the `!deleteParentIncidentContext` command to delete all context data or a specific key in the **Case War Room** or issue **War Room**.

Use the issue War Room

1. Open an issue and select the **War Room** tab.
2. Run the `!deleteParentIncidentContext` command.

Use the case War Room

1. Open a case and switch to the **Detailed View**.
2. Select the **Case War Room** tab.
3. Run the `!deleteParentIncidentContext` command.

[only XDR CLOUD-PM CLOUD-RT]

Example 42. Example

[/only]

The following example deletes the key and value `hello:world` from the case or issue context.

```programlisting
!deleteParentIncidentContext key="hello" value="world"
```
