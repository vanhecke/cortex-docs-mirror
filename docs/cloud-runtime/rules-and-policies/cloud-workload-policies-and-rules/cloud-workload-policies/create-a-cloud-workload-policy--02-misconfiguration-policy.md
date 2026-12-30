# Create a cloud workload policy

Path: Cortex Cloud Runtime Security > Rules and Policies > Cloud Workload Policies and Rules > Cloud workload policies > Create a cloud workload policy
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/rules-and-policies/cloud-workload-policies-and-rules/cloud-workload-policies/create-a-cloud-workload-policy
Products: cortex-cloud-runtime, cortex-cloud
Summary: Create a cloud workload policy to apply rules to selected workloads.
Part: 2 of 3
## Misconfiguration Policy
1. Enter a unique name and description. Note that these are mandatory fields.
2.  The **Evaluation Stage** will be selected as **Runtime**.

    > **Note:**
> NoteThe Evaluation stage for Misconfiguration policies is supported only in the Runtime SDLC stage and is enforceable through the Kubernetes Admission Controller for clusters on-boarded using the Posture Management (KSPM) Connector.

3. Click **Next**
4. The **Summary** section on the right displays a real-time, interactive view of all policy configurations as users progress through the wizard. It **automatically updates** to reflect the current selections and settings, enabling seamless navigation between fields from any step in the wizard. It includes the following sections:
   * **General** – Policy name and description.
   * **Rules** – No. of selected rules and the asset types relevant to the selected rules.
   * **Scope** - The defined scopes included in the policy and SDLC stage.
5. In the **Rules** section:
   *   Click on **Add Rules** to select the rules that identify the violations that you want to track.

       A new window opens, displaying a list of all the existing predefined OOTB rules. See Rules filters for details on applying filters to refine the list of rules.

       > **Note:**
> Use [Create a new custom detection rule](../cloud-workload-rules/create-a-new-custom-detection-rule.md) to define and add new custom rules as required.

   * After completing your selection, click **Select** to confirm. The chosen rules are displayed in the **Rules** section, where you can toggle between the **Cards** and **Grid** view to display the rules in your preferred layout.
   *   In the **Rules** section, you can select one or more rules to modify the **Severity**, **Policy Action** and **Remediation** values, either individually or in bulk.

       > **Note:**
> NoteEach rule may support different actions. While some include both **Create an Issue** and **Prevent and Create an Issue**, others provide only the **Create an Issue option.**

6.  In the Scope section, for the Scope Selection Method , select Asset Groups or Default Asset Scopes, depending on your preference.

    1. If you select Asset Groups, you can choose between the following options:

    **Select existing Asset groups**

    The displayed list shows all Asset Groups available in the Runtime SDLC stage. You can select the asset group to which you want this policy to apply.

    Click Preview Selection to view all relevant Compute Assets associated with the selected asset groups.

    All non-relevant (non-compute) assets are automatically excluded from the included asset list.

    **Add Group**

    Click on Add Group. A new window opens to create a new **Compute Asset group**.

    * Enter a unique Group name and Description.
    *   The displayed list of **Compute Assets** in the table is **pre-filtered** to show only the **relevant assets** based on the **rules selected in the previous section**. The **asset list is dynamically updated** and restricted to the applicable asset types of the selected rules, ensuring that users can select only valid and compatible assets for the new Compute Asset Group.

        You can filter these assets using the Show filter Panel button based on the fields Asset ID, Name, Provider and more.
    * When only an **asset filter** is defined, the system creates a **dynamic asset group**, that automatically includes assets that meet the specified filter criteria.

    > **Note:**
> Dynamic asset groups for Kubernetes Prevent Policies support these attributes:
> - **Kubernetes Resource Cluster**: The cloud identifier for the cluster.
> - **Kubernetes Resource Namespace**: The namespace where the resource is located.
> - **Kubernetes Resource Labels**: The labels assigned to the resource.
> - **Kubernetes Resource Category**: The category of the resource (Identity, Workload, Configuration, or Network).
> - **Kubernetes Resource Creation Time**: The time the resource was created.
> - **Kubernetes Resource Name**: The name of the resource.
> When **specific assets are manually selected** from the asset list, a **static asset group is created**, containing only the explicitly chosen assets.

    b. On selecting Default Asset Scopes, you can further select the Assets Scope from the predefined **Asset Scopes** that are filtered based on the **selected rules in the previous section** and their applicable **Asset Types**. The Scope options are dynamically updated and limited to the applicable asset types of the selected rules, ensuring that users can select only valid and compatible scopes.
7. Click Done to complete the process and create the new Misconfiguration Workload Policy.

## Malware Policy
1. Enter a unique name and description. Note that these are mandatory fields.
2. Select an **SDLC Evaluation Stage**. The following options are available.
   * **CI**
   * **Runtime**
   * **Deploy**
3. Click **Next**.
4. The **Summary** section on the right provides a real-time, readable view of all policy configurations as users progress through the wizard. It automatically updates to reflect current selections and settings. It includes the following sections:
   * **General** – Policy name and description.
   * **Conditions** – Selected rule filter and exclusion criteria.
   * **Scope** - The defined scopes included in the policy and SDLC stage.
   * **Actions** - Selected action type.
5. Configure the settings specific to the evaluation stage you select.

**CI**

* In the **Conditions** section, define the detection rule by specifying the criteria to identify relevant malware findings. You may also include exclusion criteria to filter out any malware findings that meet specific conditions you wish to exclude from this policy.
* Click **Next**.
* In the **Scope** section, select the checkbox to confirm that this selection applies the policy and its detection rules to **All Cloud Workload Build Container Image** asset types available at the CI SDLC stage.
* Click **Next**.
* In the **Action** section:
  *   For **Select an action**, choose the option to **Create an issue** to log an issue if the policy is violated or **Prevent and create an issue** to prevent and create an issue.

      &gt; **Note:**
&gt; NoteSee Cloud Workload Preventive Action, to learn more about the Prevent action behavior and prerequisites.
&gt; If the **Prevent and create an issue** action is selected, the preventive actions in the CI pipeline will trigger a Fail Pipeline by returning an exit code of 2 in the CI tool.

  * Under **Issue Severity**, choose **Critical, High, Medium or Low** to define the issue severity.
  * In the **Remediation Guidance** field, enter the optional remediation instructions.
* Click **Done** to complete the process and create the new Cloud Malware Workload Policy.

**Runtime**

* In the Conditions section, define the detection rule by specifying the criteria to identify relevant malware findings. You may also include exclusion criteria to filter out any malware findings that meet specific conditions you wish to exclude from this policy.
* Click Next.
* In the Scope section, for the Scope Selection Method, select Asset Groups or Default Asset Scopes, depending on your requirement.
  *   If you select Asset Groups, you can choose between the following options:

      **Select existing Asset groups**

      The displayed list contains all the asset groups for the Cloud Workload Container Images, Container Instances, Hosts (VM Instances), Serverless Functions or Kubernetes Workloads asset types that are available at the Runtime SDLC stage.

      **Add Group**

      * Click on Add Group. A new window opens to create a new **Compute Asset group**.
      *   The displayed list of **Compute Assets** in the table is **pre-filtered** to show only the **Compute asset types** as Cloud Workload Container Images, Container Instances, Hosts (VM Instances), Serverless Functions or Kubernetes Workloads asset types, ensuring that users can select only valid and compatible assets for the new Compute Asset Group.

          You can filter these assets using the Show filter Panel button based on the fields Asset ID, Name, Provider and more.
      *   When only an **asset filter** is defined, the system creates a **dynamic asset group**, that automatically includes assets that meet the specified filter criteria.

          When **specific assets are manually selected** from the asset list, a **static asset group is created**, containing only the explicitly chosen assets.

      You can then select the asset group to which you want this policy to apply.
  * On selecting Default Asset Scopes, you can further select the Asset Scopes as:
    *   All Cloud Workload Assets

        Choosing this option results in the automatic selection of all other asset scopes in the list.
    * All Cloud Workload Hosts(VM Instances)
    * All Cloud Workload Container Images
    * All Cloud Workload Container Instances
    * All Cloud Workload Kubernetes Workloads
    * All Cloud Workload Serverless Functions
* Click Next.
* In the Action section:
  *   For Select an Action, choose the option to Create an issue to log an issue if the policy is violated or Prevent and create an issue to prevent and create an issue.

      See [Cloud Workload Preventive Action](cloud-workload-preventive-action.md), to learn more about the Prevent action behavior and prerequisites.
  * Under Issue Severity, choose **Critical, High, Medium or Low** to define the issue severity.
  * In the Remediation Guidance field, enter the optional remediation instructions.
* Click Done to complete the process and create the new Cloud Malware Workload Policy.

**Deploy**

* In the Conditions section, define the detection rule by specifying the criteria to identify relevant malware findings. You may also include exclusion criteria to filter out any malware findings that meet specific conditions you wish to exclude from this policy.
* Click Next.
* In the Scope section, for the Scope Selection Method select Registry Images in Cloud Workload Asset Groups or the All Cloud Workload Registry Images, depending on your requirement.
  * If you select Registry Images in Cloud Workload Asset Groups ,this policy applies only to Cloud Workload Container Registry Images asset types in those groups that are available at the Deploy SDLC stage. A list of all these available asset groups is displayed. You can then select the asset group to which you want this policy to apply.
  * On selecting All Cloud Workload Registry Images, the policy and its detection rules will apply to All Cloud Workload Container Registry Images asset types available at Deploy SDLC Stage.
* Click Next.
* In the Action section:
  * For Select an Action, the default option is Create an issue to log an issue if the policy is violated.
  * Under Issue Severity, choose **Critical, High, Medium or Low** to define the issue severity.
  * In the Remediation Guidance field, enter the optional remediation instructions.
* Click Done to complete the process and create the new Cloud Malware Workload Policy.

## Secret Policy
* Enter a unique name and description. Note that these are mandatory fields.
* Select an **SDLC Evaluation Stage**. The following options are available.
  * **CI**
  * **Runtime**
  * **Deploy**
* Click **Next**.
* The **Summary** section on the right provides a real-time, readable view of all policy configurations as users progress through the wizard. It automatically updates to reflect current selections and settings. It includes the following sections:
  * **General** – Policy name and description.
  * **Conditions** – Selected rule filter and exclusion criteria.
  * **Scope** - The defined scopes included in the policy and SDLC stage.
  * **Actions** - Selected action type.
* Configure the settings specific to the evaluation stage you select.

**CI**

* In the **Conditions** section, define the detection rule by specifying the criteria to identify relevant malware findings. You may also include exclusion criteria to filter out any malware findings that meet specific conditions you wish to exclude from this policy.
* Click **Next**.
* In the **Scope** section, select the checkbox to confirm that this selection applies the policy and its detection rules to **All Cloud Workload Build Container Images** asset types available at the CI SDLC stage.
* Click **Next**.
* In the **Action** section:
  * For **Select an action**, choose the option to **Create an issue** to log an issue if the policy is violated or **Prevent and create an issue** to prevent and create an issue.
  * Under **Issue Severity**, choose **Critical, High, Medium or Low** to define the issue severity.
  * In the **Remediation Guidance** field, enter the optional remediation instructions.
* Click **Done** to complete the process and create the new Cloud Malware Workload Policy.

**Runtime**

* In the **Conditions** section, define the detection rule by specifying the criteria to identify relevant malware findings. You may also include exclusion criteria to filter out any malware findings that meet specific conditions you wish to exclude from this policy.
* Click **Next**.
*   In the **Scope** section, for the **Scope Selection Method**, select **Asset Groups** or **Default Asset Scopes**, depending on your requirement.

    * If you select **Asset Groups**, you can choose between the following options:

    **Select existing Asset groups**

    The displayed list contains all the asset groups for the **Cloud Workload Container Images, Container Instances, Hosts (VM Instances), Serverless Functions or Kubernetes Workloads** asset types that are available at the Runtime SDLC stage.

    **Add Group**

    * Click on **Add Group**. A new window opens to create a new Compute Asset group.
    *   The displayed list contains all the asset groups for only the **Compute asset types** as **Cloud Workload Container Images, Container Instances, Hosts (VM Instances), Serverless Functions or Kubernetes Workloads**, ensuring that users can select only valid and compatible assets for the new Compute Asset Group.

        You can filter these assets using the Show filter Panel button based on the fields Asset ID, Name, Provider and more.
    *   When only an asset filter is defined, the system creates a **dynamic asset group** that automatically includes assets that meet the specified filter criteria.

        When **specific assets are manually selected** from the asset list, **a static asset group is created,** containing only the explicitly chosen assets.

    You can then select the asset group to which you want this policy to apply.

    * On selecting **Default Asset Scope**, you can further select the **Asset Scopes** as
      *   **All Cloud Workload Assets**

          &gt; **Note:**
&gt; NoteChoosing this option results in the automatic selection of all other asset scopes in the list.

      * **All Cloud Workload Hosts(VM Instances)**
      * **All Cloud Workload Container Images**
      * **All Cloud Workload Container Instances**
      * **All Cloud Workload Kubernetes Workloads**
      * **All Cloud Workload Serverless Functions**
    * Click **Next**.
* In the **Action** section:
  *   For **Select an action**, choose the option to **Create an issue** to log an issue if the policy is violated or **Prevent and create an issue** to prevent and create an issue.

      &gt; **Note:**
&gt; NoteSee Cloud Workload Preventive Action, to learn more about the Prevent action behavior and prerequisites.

  * Under **Issue Severity**, choose **Critical, High, Medium or Low** to define the issue severity.
  * In the **Remediation Guidance** field, enter the optional remediation instructions.
* Click **Done** to complete the process and create the new Cloud Malware Workload Policy.

**Deploy**

* In the **Conditions** section, define the detection rule by specifying the criteria to identify relevant malware findings. You may also include exclusion criteria to filter out any malware findings that meet specific conditions you wish to exclude from this policy.
* Click **Next**.
* In the **Scope** section, for the **Scope Selection Method** select **Registry Images in Cloud Workload Asset Groups** or the **All Cloud Workload Registry Images**, depending on your requirement.
  * If you select **Registry Images in Cloud Workload Asset Groups** ,this policy applies only to Cloud Workload Container Registry Images asset types in those groups that are available at the Deploy SDLC stage. A list of all these available asset groups is displayed. You can then select the asset group to which you want this policy to apply.
  * On selecting **All Cloud Workload Registry Images**, the policy and its detection rules will apply to All Cloud Workload Container Registry Images asset types available at Deploy SDLC Stage.
* Click **Next**.
* In the **Action** section:
  * For **Select an Action**, the default option is **Create an issue** to log an issue if the policy is violated.
  * Under **Issue Severity**, choose **Critical, High, Medium or Low** to define the issue severity.
  * In the **Remediation Guidance** field, enter the optional remediation instructions.
* Click **Done** to complete the process and create the new Cloud Malware Workload Policy.

