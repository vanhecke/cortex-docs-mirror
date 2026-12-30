# XTI indicators

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Threat management > Extended Threat Intelligence > XTI indicators
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence/xti-indicators
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/threat-management/extended-threat-intelligence/xti-indicators
Applies to: Cortex XSIAM, Cortex Cloud
Products: cortex-xsiam
Summary: Investigate, manage, and enrich threat indicators, including domains, IP addresses, URLs, and file hashes.

XTI indicators help you identify and investigate suspicious or malicious activity.

## Indicator concepts

XTI indicators are observables, structured representations of stateful properties or measurable events within a cyber environment, such as IP addresses and file hashes. Unlike the threat objects in the Threat Intel Library, indicators are high-volume, and, in some cases, frequently changing items that are used to identify malicious or suspicious activity, or other activity associated with security issues. XTI indicators include indicators of compromise (IOCs) and other non-malicious indicators.

### Indicator types

XTI currently supports the following indicator types:

* Domains
* File hashes (SHA-256 only)
* IP addresses (IPv4 only)
* URLs

### Common indicator data model

XTI indicators share a set of common fields, such as _Verdict_, _Creation Method_, _Tags_, _First Seen_, and _Last Seen_. Additionally, each indicator type includes unique fields; for example, _File Type_ and _File Size_ are specific to file hashes.

### Indicator verdict

XTI assigns an indicator verdict according to the verdict returned by the source with the highest reliability.

Indicators are assigned the following verdicts:

* Unknown
* Benign
* Suspicious
* Malicious

Users can modify the verdict.

When multiple sources with the same reliability score return different verdicts for the indicator, XTI uses the most severe verdict. When the most reliable source returns an Unknown verdict, the verdict from the second most reliable source is used. If a user changes the verdict, the user-created verdict is used.

### Indicator input sources

There are three primary sources for adding indicators to the XTI Indicators dataset:

| Source | Description |
| --- | --- |
| **Source** | **Description** |
| Unit 42 first-party data ingestion | First-party indicators are powered by high-fidelity Unit 42 data and are sourced from the entire Palo Alto Networks product suite. Unit 42 indicators are added through periodic feed ingestion every 24 hours. |
| Automated extraction | Potential indicators are automatically extracted from Issue objects, enriched with Unit 42 and third-party intelligence, and added to the XTI Indicators dataset. Indicators extracted from issues are added in near real-time as issues are processed. |
| Third party intelligence integration | Third-party indicators are sourced from external marketplace integrations. XTI performs aggregation and normalization, seamlessly merging third party intelligence alongside Unit 42 data, extracted indicators, and user-created indicators, applying unified lifecycle controls and aggregation logic. |
| User creation | Users can manually create or import indicators, adding them to the XTI Indicators dataset. |

## Indicator lifecycle

Indicator lifecycle management defines how indicators evolve, how conflicting data is handled, and how metadata remains accurate over time.

It consists of several core automated and manual processes:

- **Step**: **Details**
- Automatic ingestion and enrichment: Indicators are continuously managed through periodic feed ingestion from Unit 42 and 3rd party feeds. To keep metadata fresh, the system performs periodic background enrichments.
- Normalization, deduplication, and aggregation: Because indicators can come from multiple sources, the system normalizes the data and deduplicates it into a single "golden record" based on the indicator's value and type. When different sources provide conflicting data, the system applies aggregation logic to display a union of all fields, prioritizing values from the most reliable sources and the newest updated timestamps.The same logic applies to ingestion and enrichment.
- User overrides (verdict and expiration): Verdict
- User overrides (verdict and expiration): Expiration
- User overrides (verdict and expiration): Tags
- Creation of indicators by user: Users can manually add indicators, entering the specific domain, file hash, IP address or URL associated with the indicator and optionally specifying the verdict.
- Indicator expiration: If it is observed again within a threat feed or via enrichment.
- Indicator expiration: If its verdict is manually updated.
- Indicator expiration: If its associated tags are edited.

### Edit an indicator verdict

You can edit the verdict of an indicator.

1. Go to **Threat Management → Threat Intelligence → Indicators**.
2. Select a specific indicator to go to its Overview.
3. Position the cursor over the **Verdict** field until an edit tooltip appears next to it.
4. Select the edit tooltip next to the Verdict.
5. Provide the following information:
   1. **Verdict**: Select a new verdict.
   2. **Verdict Change Reason**: Select the reason for the verdict change (**False Positive** or **Other**).
   3. **Additional Comments** (Optional): You can provide additional information.
6. Select **Apply**.

After the verdict update is complete, position the cursor over the **Verdict** field and you should see “Verdict set by {user name}”.

### Apply a verdict update

If a user manually changed the verdict for an indicator, when a new verdict update is available for that indicator from the upstream threat intel source, a user can review and apply the update.

### Expire indicators

You can expire a single indicator or “bulk-expire” multiple selected indicators.

1. Go to **Threat Management → Threat Intelligence → Indicators**.
2. Select one or more indicators.
3. Select the **Expire** button, or right-click an indicator and select **Expire**.

After an indicator has expired, its Expiration Status changes from “Active” to “Expired”.

### Tag indicators

You can apply tags to indicators to provide context for filters, XQL queries, and playbooks.

1. Go to **Threat Management → Threat Intelligence → Indicators**.
2. Select a specific indicator to go to its Overview.
3. In the **Tags** section, select the edit tooltip to modify tags.
4. Add the tags and select **Apply**.

### Add an indicator

To add a user-managed indicator:

1. Go to **Threat Management → Threat Intelligence → Indicators**.
2. Select **+Add New Indicator**.
3. **Single indicator** tab is pre-selected. Provide the following information:
   1. **Type**: Select one of the supported indicator types (Domain, File hash, IP address, URL).
   2. **Value:** Enter the specific domain, file hash, IP address or URL associated with the indicator. If an indicator with that value already exists, the UI returns an error message.
   3. **Verdict** (Optional): Select one of the following: Unknown, Benign, Suspicious, Malicious
4. Select **Add**.
