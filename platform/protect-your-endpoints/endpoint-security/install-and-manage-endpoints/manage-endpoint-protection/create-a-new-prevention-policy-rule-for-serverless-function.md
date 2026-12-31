# Create a new prevention policy rule for serverless function
> Create Cortex prevention policy rules for serverless functions.
Applies to: XSIAM CLOUD-RT
Other versions: XDR `../../../install-and-manage-endpoints/manage-endpoint-protection/create-a-new-prevention-policy-rule-for-serverless-function.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/create-a-new-prevention-policy-rule-for-serverless-function, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/create-a-new-prevention-policy-rule-for-serverless-function

From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, right-click the profile and select **Create a new policy rule using this profile**.

[only XSIAM]

Cortex XSIAM automatically populates the Platform selection based on your profile configuration as well as the Restricitons selection with the selected profile.

[/only]

[only CLOUD-RT]

```
Cortex Cloud automatically populates the Platform selection based on your profile configuration as well as the Restricitons selection with the selected profile.
```

[/only]

For **Policy Name**, enter a meaningful name, and optionally, add a description for the policy rule, and then click **Next**.

Use the filters to define criteria for the policy rule to apply, and then click **Next**.

#### Select from the following function parameters:

[only XSIAM]

* Cloud provider
* Region
* Runtime
* Function version
* Endpoint name

[/only]

[only CLOUD-RT]

```
* Cloud provider
* Region
* Runtime
* Function version
* Endpoint name
```

[/only]

Review the policy rule summary, and then click **Done**.

[only XSIAM]

**Note:**
The filter is stored within the policy definition and assessed during runtime to extract the functions that match the filter criteria.

[/only]

[only CLOUD-RT]

**Note:**
**Note:**
The filter is stored within the policy definition and assessed during runtime to extract the functions that match the filter criteria.

[/only]
