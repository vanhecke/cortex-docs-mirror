# Create a new prevention policy rule for serverless function

Path: Cortex Cloud Runtime Security > Endpoint security > Install and manage endpoints > Manage endpoint protection > Create a new prevention policy rule for serverless function
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/create-a-new-prevention-policy-rule-for-serverless-function
Products: cortex-cloud-runtime, cortex-cloud
Step 1

From Inventory → Endpoints → Policy Management → Prevention → Profiles, right-click the profile and select Create a new policy rule using this profile.

```
Cortex Cloud automatically populates the Platform selection based on your profile configuration as well as the Restricitons selection with the selected profile.
```

Step 1

For Policy Name, enter a meaningful name, and optionally, add a description for the policy rule, and then click Next.

Step 2

Use the filters to define criteria for the policy rule to apply, and then click Next.

Select from the following function parameters:

```
* Cloud provider
* Region
* Runtime
* Function version
* Endpoint name
```

Step 1

Review the policy rule summary, and then click Done.

> **Note:** **Note:**
>
> **Note:** The filter is stored within the policy definition and assessed during runtime to extract the functions that match the filter criteria.
