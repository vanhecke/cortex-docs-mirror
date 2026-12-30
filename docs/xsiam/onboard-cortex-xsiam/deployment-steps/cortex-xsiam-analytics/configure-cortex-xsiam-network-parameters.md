# Configure Cortex XSIAM network parameters

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > Cortex XSIAM - Analytics > Configure Cortex XSIAM network parameters
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/cortex-xsiam-analytics/configure-cortex-xsiam-network-parameters
Products: cortex-xsiam, analytics-and-detection
Summary: Configure Cortex XSIAM internal IP address ranges and domain suffixes for network asset identification, tracking, and analysis.
Define your internal IP address ranges and domain names to enable Cortex XSIAM to identify, track, and analyze network assets.

### **Define internal IP address ranges**

The **IP Address Ranges** page displays the address ranges that Cortex XSIAM Analytics monitors. Addresses are pre-populated with the default IPv4 and IPv6 address spaces. The names you define appear when investigating the network-related events in Cortex XSIAM.

You can add a new IP address range manually or upload IP address ranges from a CSV file.

How to define internal IP address ranges

1. Select **Inventory** → **Assets** → **Network Configuration** → **Internal IP Address Ranges**.
2.  Do one of the following:

**Add a new IP address manually**
- Do this: 1. Click **Add New Range** → **Create New**, and then enter the IP address name and IP address range or CIDR values.
By default, Cortex XSIAM creates Private Network ranges that specify reserved industry-approved ranges. Private Network ranges are marked with a  icon and you can only edit the name.
> **Note:**
> You can add a range that is fully contained in an existing range; however, you cannot add a new range that partially intersects with another range.
2. Click **Save**.
 |
    | Upload IP address ranges from a CSV file | 1. Select **Inventory**+Assets → Network Configuration → **IP Address Ranges**.
2. Click **Add New Range** → **Upload from File**.
3. Locate the CSV file you want to upload, and then click **Add**.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |

### **Define internal domain names**

1. Select **Inventory** → **Assets** → **Network Configuration** → **Internal Domain Suffixes**.
2. Type the domain suffix you want to include as part of your internal network, for example, **`acme.com`**.
3. Select [image: network-mapper-enter.png] to add the suffix to the **Domains List**.
