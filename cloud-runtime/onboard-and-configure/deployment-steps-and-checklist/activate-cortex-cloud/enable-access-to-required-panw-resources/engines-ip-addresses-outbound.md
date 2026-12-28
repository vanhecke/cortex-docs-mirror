---
description: >-
  Find Cortex Cloud engine outbound IP addresses for allowing automation
  playbook and script access to internal resources.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Engines IP addresses (outbound)

These are specific regional IP addresses used for engines. If your automation playbooks or scripts need to access On-prem resources (for example, querying Active Directory, connecting to an internal GitLab instance), the traffic will originate from these IPs. Engine outbound refers to the traffic originating from these engines and directed toward your network.

APP-ID: None

{% tabs %}
{% tab title="Americas" %}
<table data-header-hidden><thead><tr><th width="257.5"></th><th></th></tr></thead><tbody><tr><td><strong>Region</strong></td><td><strong>IP Addresses</strong></td></tr><tr><td>United States (US)</td><td>35.225.156.101, 34.69.88.119</td></tr><tr><td>Canada (CA)</td><td>35.203.57.162, 35.203.90.79</td></tr></tbody></table>
{% endtab %}

{% tab title="EMEA (Europe, the Middle East, and Africa)" %}
| REGION                   | REGION                        |
| ------------------------ | ----------------------------- |
| France (FA)              | 34.155.197.131, 34.155.5.100  |
| Germany (DE)             | 34.107.83.197, 34.159.53.97   |
| Israel (IL)              | 34.165.46.47, 34.165.17.246   |
| Italy (IT)               | 34.154.173.134, 34.154.229.60 |
| Netherlands/ Europe (EU) | 34.147.67.188, 34.90.16.31    |
| Poland (PL)              | 34.118.92.214, 34.116.223.119 |
| Qatar (QT)               | 34.18.39.0, 34.18.32.96       |
| Saudi Arabia (SA)        | 34.166.58.243, 34.166.54.238  |
| South Africa (ZA)        | 34.35.70.193, 34.35.80.189    |
| Spain (ES)               | 34.175.255.99, 34.175.230.35  |
| Switzerland (CH)         | 34.65.222.25, 34.65.233.60    |
| United Kingdom (UK)      | 34.142.3.42, 34.142.44.136    |
{% endtab %}

{% tab title="JPAC (Asia-Pacific)" %}
| REGION           | REGION                        |
| ---------------- | ----------------------------- |
| Australia (AU)   | 35.244.73.76, 35.201.22.63    |
| India (IN)       | 35.244.5.205, 34.93.118.113   |
| Indonesia (ID)   | 34.101.125.66, 34.101.218.184 |
| Japan (JP)       | 34.146.60.215, 34.84.93.160   |
| Singapore (SG)   | 35.240.144.192, 35.240.255.15 |
| South Korea (KR) | 34.64.189.205, 34.64.45.118   |
| Taiwan (TW)      | 104.199.223.229, 34.81.38.132 |
{% endtab %}
{% endtabs %}
