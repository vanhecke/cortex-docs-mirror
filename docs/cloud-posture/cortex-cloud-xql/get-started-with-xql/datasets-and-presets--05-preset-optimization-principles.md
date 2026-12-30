# Datasets and presets

Path: Cortex Cloud Posture Management > Cortex Cloud XQL > Get started with XQL > Datasets and presets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-xql/get-started-with-xql/datasets-and-presets
Products: cortex-cloud-posture, cortex-cloud
Summary: The Cortex Query Language supports built-in datasets, custom datasets, and presets.
Part: 5 of 5


|
| Windows DHCP using Elasticsearch Filebeat                                                                                                              | `microsoft_dhcp_raw`
|
| Windows DNS Debug using Elasticsearch Filebeat                                                                                                         | Raw Data
- `microsoft_dns_raw`
Normalized Stories
- `xdr_data` with the preset called `network_story`.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Workday                                                                                                                                                | `workday_workday_raw`
|
| Zscaler Cloud Firewall                                                                                                                                 | ZIA
- Firewall logs: `zscaler_nssfwlog_raw`
- Web logs: `zscaler_nssweblog_raw`
ZPA
- `zscaler_zpa_raw`
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

</cefproduct></cefvendor><table name=""></table></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor></product></vendor>

**Presets**

Presets provide predefined collections of `xdr_data` fields organized for specific use cases, such as authentication, network traffic, or file operations. Presets act as predefined views or "stories" (for example, `authentication_story` and `network_story`) that combine disparate events and logs into a common, easy-to-read schema.

#### Preset optimization principles

While presets offer convenience by pre-grouping fields, they are designed to provide "well-decorated" results rather than prioritized performance.

* **Performance vs. convenience**: For specific use cases where performance is the priority, it is often better to query `| dataset = xdr_data` directly with explicit filters (such as `filter event_type = ...`).
* **Best practices**: To optimize any query, always apply `filter` stages as early as possible and use the `fields` stage to select only the necessary columns.
* **Sorting**: Presets are sorted at random by the first one million results found.

#### Available story presets

Story presets stitch together agent events and log files into a common schema. You can now choose between standard and performance-optimized versions:

* **`authentication_story` and `network_story`**: Standard presets that include a de-duplication process to ensure unique results.
*   **`authentication_story_v2` and `network_story_v2`**: New versions designed for a major performance boost while preserving the exact same data structure.

    &gt; **Warning:**
&gt; ImportantThe V2 presets achieve faster processing times by avoiding the de-duplication process. Consequently, some queries may return more rows (representing older versions of a story) compared to the standard presets. You can choose the preset version that best fits your needs, whether you prioritize de-duplicated data or raw processing speed.

You use the `preset` keyword to specify a dataset in your query.
