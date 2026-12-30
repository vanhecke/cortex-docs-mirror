# Graph Search examples

Path: Cortex XSIAM Documentation > Reference and developer docs > Graph Search > Graph Search examples
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/graph-search/graph-search-examples
Products: cortex-xsiam
Summary: Explore Graph Search query examples for investigations in Cortex XSIAM.
> **Note:** Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.
>
> **Note:** Graph Search requires **View** or **View/Edit** RBAC permissions for **Graph Search** under **Investigation & Response** → **Search**.

Review the following topics:

* [Get started with Graph Search queries](get-started-with-graph-search-queries.md)
* [How to build Graph Search queries?](how-to-build-graph-search-queries.md)
* [Understand Graph Search query results](understand-graph-search-query-results.md)
* [Create Graph Search query](create-graph-search-query.md)

The best way to learn how to create Graph Search queries is to try out a few examples. The examples below provide a good guide to creating Graph Search queries.

> **Note:** If you try these queries in your own environment, the search results may differ according to your collected data.

This example takes you through building a query with asset nodes. The query looks at the virtual machines (VMs) in your network that are connected to the Internet, attached to a Network Interface, are contained in a subnet, and are part of a virtual private cloud (VPC).

#### Search for all VMs on your network

Select **Compute** → **Virtual Machine**, and click **Search**.

**Graph Search results:** A graph displaying all virtual machines in your network. Some are connected to the internet, and some are not connected to the internet.

#### Filter the VMs to only display the ones connected to the Internet

1. Click **Edit Query**, and define the following **WHERE** statement:
   * **Select field** = **Internet Exposed**
   * Leave the equal (**=**) operator.
   * **Select values** = **true**.
2. Click **Search**.

**Graph Search results:** A graph displaying all the virtual machines in your network that are connected to the Internet.

#### Display the VM connected to the Internet with an attachment to a Network Interface

1. Click **Edit Query** and then **+**.
2. Define the **THAT** statement by selecting **Network** → **Network Interface**.
3. Click **Search**.

**Graph Search results:** A graph displaying all the virtual machines in your network that are connected to the Internet with a network interface attached.

#### Display the VM that is connected to the Internet with an attachment to a Network Interface and is contained in a subnet

1. Click **Edit Query** and then **+**.
2. Define the **THAT** statement by selecting **Network** → **Subnet**.
3. Click **Search**.

**Graph Search results:** A graph displaying virtual machines in your network that are connected to the internet with a network interface attached and are contained in a subnet.

#### Display the VM connected to the Internet with an attachment to a Network Interface that is contained in a subnet, and is part of a VPC

1. Click **Edit Query** and then **+**.
2. Define the **THAT** statement by selecting **Network** → **VPC**.
3. Click **Search**.

**Graph Search results:** A graph displaying all virtual machines in your network that are connected to the internet with a network interface attached, are contained in a subnet, and are part of a VPC.
