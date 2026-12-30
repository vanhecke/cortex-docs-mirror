# Expected results when querying fields

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Build XQL queries > How to build XQL queries > Expected results when querying fields
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/expected-results-when-querying-fields
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Understand expected results when querying fields with XQL.

The following are returned when querying fields:

* If specific fields are stated in the [fields](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-88956ca1-cc42-b52a-e957-9e560ffe95c6) stage, those exact fields will be returned.
* The `_time` system field will not be added to queries that contain the `comp` stage.
* All current system fields will be returned, even if they are not stated in the quer
* Each new column in the result set created by the [alter](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-6278bf25-5c3c-0705-423e-82d0003b0c67) stage will be added as the last column. You can specify a different column order by modifying the field order in the [fields](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-88956ca1-cc42-b52a-e957-9e560ffe95c6) stage of the query.
* Each new column in the result set created by the [comp](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-bab9ca82-561c-c7a9-8a37-f9c42a06e8f3) stage will be added as the last column. Other fields that are not in the `group by / calculated` column will be removed from the result set, including the core fields and `_time` system field.
* When no limit is explicitly stated in a `datamodel` query, a maximum of 1000 results are returned (default). When this limit is applied to results using the [limit](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-249ba72e-75b0-7363-9b5f-6ba225c597f8) stage, it will be indicated in the user interface.
