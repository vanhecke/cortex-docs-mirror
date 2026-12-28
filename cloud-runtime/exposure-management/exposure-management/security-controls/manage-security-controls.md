---
tags:
  - exposure-management
  - cortex-cloud
  - cortex-cloud-runtime
---

# Manage security controls

After a security control is created, it does not immediately enter an **Active state**. You cannot create a control and immediately see it on a finding. All security controls go through the lifecycle outlined below before they are fully active:

Table 8. Security control lifecycle and monitoring

| State     | Definition                                                                  | Take Action                                                                                                                                                                |
| --------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Disabled  | The security control is not associated with at least one Asset or Network.  | This is an initial state that must be updated as soon as possible. You must edit the control and add an association (Assets or Networks).                                  |
| Discovery | The control is newly created and associated with Asset Groups and Networks. | This state lasts for 24 hours. The platform is mapping assets. The control is not yet active.                                                                              |
| Active    | The control has successfully matched at least one asset in the inventory.   | The control is now live. The platform will re-verify this association at least every 24 hours.                                                                             |
| Inactive  | The control was found to have no matching assets during its last check.     | This health metric indicates that your Asset Group is outdated, the assets were decommissioned, or the control is stale. The platform checks for new Assets every 4 hours. |

### **View and edit security controls**

Follow the steps below to view, edit, delete or copy security controls:

1. Navigate to **Vulnerability & Exposure Management Exposure Management Security Controls** to view a list of all previously created controls. Select the filter icon to narrow your search by the categories provided in the drop-down.
2.  Right-click on a control to view all available actions. Select **Edit Control** to update control details and click **Save**.

    ![edit-control.png](https://1003524119-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FmxWuY3s7AUvWfzCV9p1A%2Fuploads%2Fgit-blob-7c7756efb0015d752322a8a963c5119e29ec9300%2F8a748e29b09f57e04bc07b6b0aec458fa7d28dd1e11beb8bd35b165e830ab67e.png?alt=media)
3. Alternatively, you can also find **Detected Controls** and **Detected Controls Coverage** on the Vulnerability Issue (**Posture Management** → **Vulnerability Management** → **Vulnerability Issues** page.
