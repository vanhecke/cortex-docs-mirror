# Threat intel management
> Learn how to manage threat intelligence feeds, indicators, verdicts, and sharing in Cortex XSIAM.
Applies to: XSIAM
Other versions: AGENTIX `../../detect-investigate-and-respond-to-threats/threat-intel-management.md`; AGENTIX `../../insights-and-tips-cortex-agentix/threat-intel-management.md`; XSIAM `../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management.md`
src: cortex-xsiam/insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/threat-intel-management

Threat Intel Management (TIM) aggregates indicators from feeds, enrichment, and your own investigations.

### Feeds

* **Sources:** Palo Alto Networks threat intelligence, plus commercial and open-source feeds from the Marketplace.
* **Formats:** Feed integrations support common standards and formats, including STIX/TAXII, JSON, CSV, and MISP. The supported format depends on the feed integration.
* **Ingestion:** Configure feeds in the UI, or push indicators with the API.
* **Fetch interval:** Set the **Feed Fetch Interval** for each feed integration instance.

See [Configure Threat Intelligence feed integrations](../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration/configure-threat-intelligence-feed-integrations.md).

### Verdicts and source reliability

Each indicator has one verdict (Unknown, Benign, Suspicious, or Malicious), so the same indicator from several feeds isn't duplicated.

* The source with the highest **source reliability** determines the verdict. Manual verdicts rank highest, then reputation scripts, then third-party enrichment, then feeds (A to F).
* If equally reliable sources disagree, the more severe verdict is used.
* For other fields, the most reliable source wins. If reliability is tied, the most recent value wins. Tags and multi-select values are appended.

See [Indicator verdict](../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-investigation/indicator-verdict.md).

### Expiration

Set the **Indicator Expiration Method** for each feed instance: by indicator type, after a time interval, never, or when the indicator is removed from the feed. Expired indicators are kept for historical context but no longer treated as active. See [Indicator configuration](../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration.md).

### Relationships and sharing

Indicators can be linked by relationships (for example, a file that communicates with a domain), so you can pivot across related intelligence. Indicator fields include TLP, tags, and expiration, which you can use to control how indicators are shared and pushed to enforcement points such as firewalls.

**Note:**
Use the Threat Intel agent to analyze threat reports, extract indicators and CVEs, and check asset exposure.
