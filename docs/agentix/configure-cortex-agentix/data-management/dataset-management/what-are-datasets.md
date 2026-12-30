# What are datasets?

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Data management > Dataset management > What are datasets?
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/data-management/dataset-management/what-are-datasets
Products: cortex-agentix
Summary: Learn how datasets store, organize, and retain security data in Cortex AgentiX.
> **Warning:** ### Prerequisite
>
> **Warning:** Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).
>
> **Warning:** * Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
> * Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

Cortex AgentiX runs every Cortex Query Language (XQL) query against a dataset. A dataset is a collection of column:value sets. If you do not specify a dataset in your query, Cortex AgentiX runs the query against the default datasets configured, which is by default `xdr_data` for a dataset query. For a Cortex Data Model (XDM) query, unless specific datasets are specified, a query will run against all mapped datasets. You can always change the default datasets using the set to default option. You can also upload datasets as a CSV, TSV, or JSON file that contains the data you are interested in querying. These uploaded datasets are called lookup datasets.

It's also possible to create dataset views, which provide a virtual representation of data from one or more datasets, based on the Cortex Query Language (XQL) query defined. Dataset views enhance data efficiency and security. For example, by segregating data for specific user needs or access privileges through the Role-based access control (RBAC) settings. For more information, see [Dataset management]().

To query other datasets, you have the following options:

* Set a dataset as default, which enables you to query the datasets without specifying them in the query.
* Name a specific dataset at the beginning of your query with the `dataset` stage command.

**Dataset types**

The type of dataset is based on the method used to upload the data. The possible types include:

* **Correlation**: A dataset containing data saved from a correlation rule.
* **Lookup**: A dataset containing key-value pairs that can be used as a reference to correlate to events. For example, a user list with corresponding access privileges. You can import or create a lookup dataset, and then reference the values for a certain key, run queries and take action. For more information, see [Lookup datasets](lookup-datasets.md).
* **System**: Cortex AgentiX datasets that are created out-of-the-box.
* **User**: If saved by a query using the **`target`** command, the **Type** can be either **User** or **Lookup**.

**Datasets in XQL**

Cortex Query Language (XQL) supports using different languages for dataset and field names. In addition, when setting up your XQL query, it is important to keep in mind the following:

* **Enforcement**: XQL Search suggestions and execution respect object-level permissions. You will only see and be able to query datasets that you own, that have been shared with you, or that are marked as **Public**. Additionally, executing the target stage command requires **Editor** or **Owner** permissions on the target dataset. If you have only **Viewer** access, the query will not be allowed to execute and will return a permission error.
* Query against a dataset by selecting it with the `dataset` command when you create an XQL query. For more information, see [Create XQL query](../../../reference-and-developer-docs/cortex-agentix-xql/build-xql-queries/how-to-build-xql-queries.md).
* After your query runs, you can always save your query results as a dataset using the target stage command. The system dynamically creates the dataset, assigns you as the **Owner**, and applies the initial access state defined in your tenant-level settings (**Restricted** by default). For more information on the `target` stage syntax, see target.
* Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

**Managing datasets and dataset views**

You can manage your datasets and dataset views in Cortex AgentiX from the **Settings** → **Configurations** → **Data Management** → **Dataset Management** page.

Below are some of the main tasks available for all dataset types by right-clicking a particular dataset or dataset view listed in either the **Datasets** or **Dataset Views** table. Only tasks that need further explanation are explained below. Datasets and dataset views can only be deleted if there are no other dependencies. For example, if a Correlation Rule is based on a dataset or dataset view or dataset view, you wouldn't be able to delete the dataset or dataset view until you removed the dataset view from the XQL query of the Correlation Rule.

&gt; **Note:** ### Note
&gt;
&gt; **Note:** For more information on tasks specific to lookup datasets, see [Lookup datasets](lookup-datasets.md).

#### **Share**

Select **Share** to grant specific users or user groups **Viewer** or **Editor** access to the dataset. You can also toggle the **General access** between **Restricted** and **Public**. This option is only available if permitted by your role and tenant-level settings.

#### **Change Owner**

Administrators can select **Change Owner** to reassign the dataset or dataset view to another user. This is an administrative-only action.

#### View Schema

Select **View Schema** to view the schema information for every field found in the dataset or dataset view result set in the Schema tab after running the query in XQL. Each system field in the schema is written with an underscore (`_`) before the name of the field in the FIELD NAME column in the table.

&gt; **Note:** ### Note
&gt;
&gt; **Note:** Schema changes to datasets may not be reflected in the autocomplete suggestions and deﬁnitions as you type in real time the XQL query and can appear with a slight delay.

#### Set as default

Select Set as default to query the dataset without having to specify it in your queries in XQL by typing `dataset = <name of="" dataset="">`. Once configured, the DEFAULT QUERY TARGET column entry for this dataset is set to Yes in the Datasets table. By default, `xdr_data` is the only dataset configured as the DEFAULT QUERY TARGET. Once you Set as default another dataset, you can always remove it by right-clicking the dataset and selecting Remove from defaults. When setting multiple default datasets, your query does not need to mention any of the dataset names, and Cortex AgentiX queries the default datasets using a `join`. This option is only relevant for datasets.

#### Copy text to clipboard

Select **Copy text to clipboard** to copy the name of the dataset or dataset view to your clipboard.

</name>
