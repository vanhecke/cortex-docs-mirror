# Search context data

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Automations > Context data > Search context data
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/automations/context-data/search-context-data
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/automations/context-data/search-context-data
Applies to: Cortex XSIAM, Cortex AgentiX
Products: cortex-xsiam
Summary: Search Cortex XSIAM context data and expand stored values.

You can use Query to search within the context data JSON for specific items and expand nested keys. Open the context data panel for an issue or case, as explained in [Issue context data](issue-context-data.md) or [Case context data](case-context-data.md), and type in the **Search** field.

Example context:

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

Search examples:

* `${c}` finds the value of the object c.
* `${HelloWorld.Alert(val.name == 'Example 1')}` shows the full object for the alert named "Example 1", as stored in the context data.
* `${HelloWorld.Alert(val.alert_status === "ACTIVE")}` shows the full object for all alerts in context with status "ACTIVE".
* `${HelloWorld.Alert(val.alert_status == 'ACTIVE').name}` fetches the HelloWorld.Alert.name of all alerts in context with status "ACTIVE".
