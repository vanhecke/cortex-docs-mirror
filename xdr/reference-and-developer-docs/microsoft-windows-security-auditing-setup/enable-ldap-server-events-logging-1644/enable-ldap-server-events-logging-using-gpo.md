---
description: Enable LDAP server event logging using Group Policy.
tags:
  - cortex-xdr
---

# Enable LDAP server events logging using GPO

1. On a domain controller or a system with Remote Server Administration Tools (RSAT) installed, open the **Group Policy Management Console** (GPMC).
2. Create a new Group Policy Object (GPO): Right-click on the domain or organizational unit (OU) where your domain controllers reside, then select **Create a GPO in this domain, and Link it here...**. Give it a descriptive name, e.g. Domain Controller Registry Settings.
3. Edit the GPO.
   1.  Right-click on the newly created GPO and select **Edit**.

       ![image33.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-b7c4ac4a3ac3a49c48b677c76a509c8aa64c96e0%2F2b80decb3d1e81a0260d2b48f393a043c314f18933bf817a83c77b5ee8108c3e.png?alt=media)
   2.  In the **Group Policy Management Editor**, navigate to **Computer Configuration** → **Preferences** → **Windows Settings** → **Registry**.

       ![image18.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-f321353771877172429f929a592f7c9fd0f1a368%2F120e7d50fd89ada8a6819c8aa213a7cd5c0d26326a087fe4a9bec3e5bc8665c6.png?alt=media)
   3.  Add Registry Items: Right-click on **Registry** and select **New** → **Registry Item**.

       ![image36.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-719de7fa2bfec6a7442cf81f85d205a7fb790fe5%2F905a448ef901ed8a67a456033a9d7bd2682fd5e05c08da1694a94c86cbcbeb20.png?alt=media)
   4. Configure Registry Keys: For each of the registry keys you want to set, create a new Registry Item.

<details>

<summary>\[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics\]</summary>

Create the following Registry item:

**15 Field Engineering**

* **Action:** Update
* **Hive:** HKEY\_LOCAL\_MACHINE
* **Key Path:** SYSTEM\CurrentControlSet\Services\NTDS\Diagnostics
* **Value name:** 15 Field Engineering
* **Value type:** REG\_DWORD
* **Value data:** 5

</details>

<details>

<summary>\[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\NTDS\Parameters\]</summary>

Create the following Registry items:

**Expensive Search Results Threshold**

* **Action:** Update
* **Hive:** HKEY\_LOCAL\_MACHINE
* **Key Path:** SYSTEM\CurrentControlSet\Services\NTDS\Parameters
* **Value name:** Expensive Search Results Threshold
* **Value type:** REG\_DWORD
* **Value data:** 1

**Inefficient Search Results Threshold**

* **Action:** Update
* **Hive:** HKEY\_LOCAL\_MACHINE
* **Key Path:** SYSTEM\CurrentControlSet\Services\NTDS\Parameters
* **Value name:** Inefficient Search Results Threshold
* **Value type:** REG\_DWORD
* **Value data:** 1

**Search Time Threshold (msecs)**

* **Action:** Update
* **Hive:** HKEY\_LOCAL\_MACHINE
* **Key Path:** SYSTEM\CurrentControlSet\Services\NTDS\Parameters
* **Value name:** Search Time Threshold (msecs)
* **Value type:** REG\_DWORD
* **Value data:** 1

</details>

4. Close the **Group Policy Management Editor**.
5.  To link the GPO to the OU where your domain controllers reside, in **Group Policy Management**, right-click the OU, select **Link an Existing GPO**, then select the GPO you just created.

    ![image22.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-1c03042d6faed3ca77df481f00ec19fc198ce328%2F9d607e0b7856784769c9e84485109429cc58216c77ae82fd1aa347e5c4a58579.png?alt=media)
6. Force Group Policy Update: Force a Group Policy update using the `gpupdate /force` command on each domain controller or by restarting them.
