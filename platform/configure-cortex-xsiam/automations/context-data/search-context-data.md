# Search context data
> Search Cortex context data and expand stored values.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/context-data/search-context-data, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/search-context-data, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/context-data/search-context-data, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/context-data/search-context-data, cortex-agentix/configure-cortex-agentix/automations/context-data/search-context-data

You can use Query to search within the context data JSON for specific items and expand nested keys. Open the context data panel for an issue or case, as explained in [Issue context data](issue-context-data.md) or [Case context data](case-context-data.md), and type in the **Search** field.

Example context:

[only XSIAM AGENTIX]

```json
{
  "HelloWorld": {
    "Alerts": [
      {
        "name": "Example 1",
        "alert_status": "ACTIVE"
      },
      {
        "name": "Example 2",
        "alert_status": "CLOSED"
      },
      {
        "name": "Example 3",
        "alert_status": "ACTIVE"
      }
    ]
  }
}
```

[/only]

[only XDR CLOUD-PM CLOUD-RT]

```programlisting
{
  "HelloWorld": {
    "Alerts": [
      {
        "name": "Example 1",
        "alert_status": "ACTIVE"
      },
      {
        "name": "Example 2",
        "alert_status": "CLOSED"
      },
      {
        "name": "Example 3",
        "alert_status": "ACTIVE"
      }
    ]
  }
}
```

[/only]

Search examples:

* `${c}` finds the value of the object c.
* `${HelloWorld.Alert(val.name == 'Example 1')}` shows the full object for the alert named "Example 1", as stored in the context data.
* `${HelloWorld.Alert(val.alert_status === "ACTIVE")}` shows the full object for all alerts in context with status "ACTIVE".
* `${HelloWorld.Alert(val.alert_status == 'ACTIVE').name}` fetches the HelloWorld.Alert.name of all alerts in context with status "ACTIVE".
