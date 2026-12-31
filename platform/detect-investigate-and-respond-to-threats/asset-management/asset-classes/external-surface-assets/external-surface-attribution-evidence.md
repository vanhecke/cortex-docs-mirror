# External Surface attribution evidence
> Review external surface attribution evidence in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
Topics: attack-surface-management
src: cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/asset-classes/external-surface-assets/external-surface-attribution-evidence, cortex-cloud-posture-management/cloud-inventory-and-environment/asset-classes/external-surface-assets/external-surface-attribution-evidence, cortex-cloud-runtime-security/asset-managment/asset-classes/external-surface-assets/external-surface-attribution-evidence

Cortex provides attribution information about each asset in your External Surface inventory, so you know at-a-glance why we believe an asset belongs to your organization.

### **Inventory Origin field**

Explains whether an asset was **Discovered** by Cortex or **Provided** by your organization. This field is included on the Certificates, Domains, and External IP Address Ranges pages in your inventory.

### **Attribution Reason field**

Indicates whether an asset was attributed to your organization because it is **Registered to You** or **Has Your Content**. This field is included on the **External IP Address Ranges** page in your inventory.

### **Asset Attribution Evidence**

To review more detailed attribution evidence for an asset, click on an asset in the External Surface inventory to display the asset details and find the **Asset Attribution Evidence** section.

For each asset, Cortex provides the seed term that was used to attribute the asset to your organization and the specific piece of scan data that we matched to the seed term. A seed term is a text string that our research team generated and associated with your organization. For example, seed terms for Cortex Xpanse might include: Xpanse, Cortex Xpanse, Palo Alto Networks, PANW, PAN, etc. We use machine learning models as well as manual research to match the seed terms with our scan data to attribute assets to your organization.

Depending on the asset type and scan data, most assets will have one or more pieces of attribution evidence. Assets that don't have attribution evidence do not have a seed term match. The following are reasons we may not have a seed term match:

* The domain or IP range is provided by the customer and cannot be externally validated using public data.
* The domain registration information is redacted, blank, or private. We attribute these through manual routing.
* The domain is attributed by an associated website (e.g. example.com is attributed to Example Corp because the website at www.example.com shows clear evidence of belonging to Example Corp).
* The domain is attributed based on a DNS record.

If you have questions about a specific asset, reach out to Customer Success.
