# Useful XQL user interface features

Path: Cortex Cloud Posture Management > Cases and issues > Investigation and response > Build XQL queries > How to build XQL queries > Useful XQL user interface features
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/build-xql-queries/how-to-build-xql-queries/useful-xql-user-interface-features
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/build-xql-queries/how-to-build-xql-queries/useful-xql-user-interface-features
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/build-xql-queries/how-to-build-xql-queries/useful-xql-user-interface-features
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud-posture, cortex-cloud
Summary: Use Query Builder interface features to build and refine queries.

The user interface contains several useful features for querying data and viewing results:

*   **XQL query**: The XQL query field is where you define the parameters of your query. To help you create an effective XQL query, the search field provides suggestions and definitions as you type.

    > **Note:**
> Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

    > **Note:**
> TipWhen creating XQL queries, you can:
> - Use the up and down arrow keys to navigate through the auto-suggestion command suggestions and definitions.
> - Select an auto-suggestion command by pressing either the Enter or Tab key.
> - Press Shift+Enter to add a new line, and easily ignore the auto-suggestion output.
> - Close the auto-suggestion output by pressing the Esc key.

* **Translate to XQL**: Converts your existing Splunk queries to the XQL syntax. When you enable **Translate to XQL**, both an **SPL query** field and an **XQL query** field are displayed. You can easily add a Splunk query, which is converted automatically into XQL in the **XQL query** ﬁeld. This option is disabled by default.
* **Query Results**: After you create and run an XQL query, you can view, filter, and visualize your **Query Results.**
* **XQL Helper**: Describes common stage commands and provides examples that you can use to build a query.
* **Query Library**: Contains common, predefined queries that you can use or modify to your liking. In addition, there is a personal query library for saving and managing your own queries so that you can share with others, and queries can be shared with you. For more information, see [Manage your personal query library](../manage-your-personal-query-library.md).
* **Schema**: Contains schema information for every field found in the result set. This information includes the field name, data type, descriptive text (if available), and the dataset that contains the field. Contains the list of all the fields of all the datasets that were involved in the query.
