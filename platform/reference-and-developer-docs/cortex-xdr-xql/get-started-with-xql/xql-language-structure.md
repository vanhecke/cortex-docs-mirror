# XQL Language Structure
> Learn more about the Cortex Query Language structure when creating a query.
Applies to: XDR CLOUD-PM CLOUD-RT
Other versions: AGENTIX `../../cortex-agentix-xql/get-started-with-xql/xql-language-structure.md`; XSIAM `../../cortex-agentix-xql/get-started-with-xql/xql-language-structure~xsiam.md`
src: cortex-xdr/reference-and-developer-docs/cortex-xdr-xql/get-started-with-xql/xql-language-structure, cortex-cloud-posture-management/cortex-cloud-xql/get-started-with-xql/xql-language-structure, cortex-cloud-runtime-security/cortex-cloud-xql/get-started-with-xql/xql-language-structure

Cortex Query Language (XQL) queries usually begin by defining a data source, be it a dataset or a preset. After that, you use zero or more stages to form the XQL query. Each stage is delimited using a pipe (|). The function performed by each stage is identified by the stage keyword that you provide.

**Note:**
Specifying a dataset is not required because Cortex uses `xdr_data` as the default dataset. If you have more than one dataset or lookup, you can change your default dataset by navigating to Settings → Configurations → Data Management → Dataset Management, right-click on the appropriate dataset, and select Set as default.

In the simplest case, you can specify a dataset using one of the following formats.

*   Hot Storage queries are performed on a dataset using the format `dataset = <dataset name>`. This is the default option.

[only XDR]

    ```
    dataset = xdr_data
    ```
*   Cold Storage queries are performed using the format `cold_dataset = <dataset name>`.

    ```
    cold_dataset = xdr_data
    ```

[/only]

[only CLOUD-PM CLOUD-RT]

    ```programlisting
    dataset = xdr_data
    ```
*   Cold Storage queries are performed using the format `cold_dataset = <dataset name>`.

    ```programlisting
    cold_dataset = xdr_data
    ```

[/only]

**Note:**
You can also build a query that investigates data in both a cold dataset and hot dataset in the same query. In addition, as the hot storage dataset format is the default option and represents the fully searchable storage, this format is used throughout this guide. For more information on hot and cold storage, see [Dataset management](https://docs-cortex.paloaltonetworks.com/r/GD6sG6FlxDWxAn13_eZuUQ/bu1py7~24rxqQ3_KKrnbLw).

When using the hot storage default format, this returns every `xdr_data` record contained in your Cortex instance over the time range that you provide to the XQL Search user interface. This can be a large amount of data, which might take a long time to retrieve. You can use a `limit` stage to specify how many records you want to retrieve.

[only XDR]

```
dataset = xdr_data | limit 5
```

[/only]

[only CLOUD-RT]

```programlisting
dataset = xdr_data | limit 5
```

[/only]

[only XDR CLOUD-RT]

The records resulting from this query, or the result set, are returned in unsorted order. Every time you run the query, it will probably return a different set of records in no specific order. To create a predictable result set, use other stages to define [sort](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-98b93682-2835-7aee-8174-f1bd6f21a77a) order, [filter](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-c2ee089b-8a9a-ea95-fdd5-38f72ffdc976) the result set to identify exactly what records you want returned, to [create fields containing aggregations](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-77669b3a-76bd-4a63-d9ed-90abc0cdc477), and more.

There is no practical limit to the number of stages that you can specify. See [Stages](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-255fc0bd-00d7-9105-149d-787a574ebd12) for information on all the supported stages.

[/only]

[only CLOUD-PM]

```programlisting
dataset = xdr_data | limit 5
```

The records resulting from this query, or the result set, are returned in unsorted order. Every time you run the query, it will probably return a different set of records in no specific order. To create a predictable result set, use other stages to define sort order, filter the result set to identify exactly what records you want returned, to create fields containing aggregations, and more.

There is no practical limit to the number of stages that you can specify. See Stages for information on all the supported stages.

[/only]

In the `xdr_data` dataset, every user field included in the raw data, for network, authentication, and login events, has an equivalent normalized user field associated with it that displays the user information in the following standardized format:

`<company domain>\<username>`

For example, the `login_data` field has the `login_data_dst_normalized_user` field to display the content in the standardized format. We recommend that you use these `normalized_user` fields when building your queries to ensure the most accurate results.

### **Adding comments in queries**

You can add comments in any section when building a query in Cortex Query Language (XQL).

*   Comments are added on a single line using the following syntax.

    ```programlisting
     //<comments>
    ```

    For example,

    ```programlisting
    dataset = xdr_data
    | filter event_type=1
    //ENUM.process
    and event_sub_type = 1
    //ENUM.execution
    ```
*   To write a comment that extends over multiple lines use the following syntax.

    ```programlisting
    /*multi-line <comments> */
    ```

    For example,

    ```programlisting
    dataset = xdr_data 
    | filter 
    /*multi-line Adding comments is a great thing.
    Here is an example */ 
    event_type=1
    ```
