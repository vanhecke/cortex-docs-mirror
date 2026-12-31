# Expected results when querying fields
> Understand expected XQL field query results in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT AGENTIX
Other versions: XDR `../../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields.md`; XDR `../../../cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields.md`; XSIAM `../../../../detect-investigate-and-respond-to-threats/investigation-and-response/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields.md`
src: cortex-xsiam/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields, cortex-agentix/reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields

The following are returned when querying fields:

[only XSIAM AGENTIX]

* If specific fields are stated in the [fields](../../../../../reference/xql/readme/stages/fields.md) stage, those exact fields will be returned.
* If no fields are stated in the query, the `xdm_core` fieldset will be returned.
* Unmapped fields are treated as NULL. An unmapped field is an `xdm` field that hasn't been mapped from the relevant datasets using a Data Model Rule.
* By default, the `_time` system field will be added to all data model queries. Yet, the `_time` system field will not be added to queries that contain the `comp` stage.
* For dataset queries, all current system fields will be returned, even if they are not stated in the query.
* For UNION between XDM and dataset, each part of the UNION will return its own fields.
* Each new column in the result set created by the [alter](../../../../../reference/xql/readme/stages/alter.md) stage will be added as the last column. You can specify a different column order by modifying the field order in the [fields](../../../../../reference/xql/readme/stages/fields.md) stage of the query.
* Each new column in the result set created by the [comp](../../../../../reference/xql/readme/stages/comp.md) stage will be added as the last column. Other fields that are not in the `group by / calculated` column will be removed from the result set, including the core fields and `_time` system field.
* When no limit is explicitly stated in a `datamodel` query, a maximum of 1000 results are returned (default). When this limit is applied to results using the [limit](../../../../../reference/xql/readme/stages/limit.md) stage, it will be indicated in the user interface.

[/only]

[only CLOUD-PM CLOUD-RT]

* If specific fields are stated in the [fields](../../../../../reference/xql/readme/stages/fields.md) stage, those exact fields will be returned.
* The `_time` system field will not be added to queries that contain the `comp` stage.
* All current system fields will be returned, even if they are not stated in the quer
* Each new column in the result set created by the [alter](../../../../../reference/xql/readme/stages/alter.md) stage will be added as the last column. You can specify a different column order by modifying the field order in the [fields](../../../../../reference/xql/readme/stages/fields.md) stage of the query.
* Each new column in the result set created by the [comp](../../../../../reference/xql/readme/stages/comp.md) stage will be added as the last column. Other fields that are not in the `group by / calculated` column will be removed from the result set, including the core fields and `_time` system field.
* When no limit is explicitly stated in a `datamodel` query, a maximum of 1000 results are returned (default). When this limit is applied to results using the [limit](../../../../../reference/xql/readme/stages/limit.md) stage, it will be indicated in the user interface.

[/only]
