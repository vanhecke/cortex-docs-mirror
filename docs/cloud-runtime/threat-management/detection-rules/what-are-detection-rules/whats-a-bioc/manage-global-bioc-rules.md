# Manage Global BIOC Rules

Path: Cortex Cloud Runtime Security > Threat Management > Detection rules > What are detection rules? > What's a BIOC? > Manage Global BIOC Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/detection-rules/what-are-detection-rules/whats-a-bioc/manage-global-bioc-rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/threat-management/detection-rules/whats-a-bioc/manage-global-bioc-rules
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-runtime, cortex-cloud
Summary: View and manage Palo Alto Networks global BIOC rules in your tenant.

Global BIOC rules are detection rules created by Cortex and distributed to the tenants. Cortex Cloud checks automatically for the latest update of global BIOC rules and applies them. If there are no new global BIOC rules, Cortex Cloud displays a content status of `Content up to date` next to the BIOC rules table heading. A dot to the left of the rule name indicates a global BIOC rule.

To see which rules are pushed by Palo Alto Networks, display the optional **Source** field.

**Retrieve the latest global BIOC rules**

1. Navigate to **Threat Management** → **Detection Rules** → **BIOC**.
2.  To view the content details, hover over the status **Content up to date**, to show the global rules version number and the date the global rules were checked.

    The content status displays the date when the content was last updated, either automatically or manually by an administrator.
3.  If the status displays **Could not check update**, click the status to check for updates manually.

    The last updated date changes when the download is successful.

**Copy global BIOC rules**

You cannot directly modify a global rule, but you can copy global rules to use as a template to create new rules.

1. Locate a Palo Alto Networks **Source** type rule, right-click and select **Save as New**.
2. Review and modify the BIOC properties.
3.  Select **OK** to save the rule.

    The rule appears in the BIOC Rules table as a user-defined **Source** type rule that you can edit.

**Add an exception to global BIOC rules**

You cannot edit global rules, but you can add exceptions to the rule. For more information about rule exceptions, see Add a rule exception.Add an IOC or BIOC rule exception
