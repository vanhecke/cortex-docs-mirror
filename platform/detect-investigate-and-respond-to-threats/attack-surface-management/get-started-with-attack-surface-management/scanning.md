# Scanning
> Learn how Cortex ASM scans internet-facing assets, monitors known assets, and identifies exposed services.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: attack-surface-management
src: cortex-xsiam/detect-investigate-and-respond-to-threats/attack-surface-management/get-started-with-attack-surface-management/scanning, cortex-xdr/detect-investigate-and-respond-to-threats/attack-surface-management/get-started-with-attack-surface-management/scanning, cortex-cloud-posture-management/cloud-attack-surface-management/cloud-asm-concepts/scanning, cortex-cloud-runtime-security/cloud-attack-surface-management/cloud-asm-concepts/scanning

Attack Surface Management (ASM) in Cortex uses data collected from global internet scans as well open-source intelligence about the internet to maintain a complete inventory of all the internet-facing assets that belong to an organization. The following topics describe the scans that Cortex uses to map and monitor your attack surface.

## **Scanning cadences**

Cortex scans the internet to discover new services at varying cadences depending on several factors such as port, protocol, cloud provider ranges, and customer-attributed assets. All responsive services are monitored regularly.

Below is a list of our targeted scanning cadences:

* **Discovery Scans**
  * **Global Base**— twice per week discovery of approximately 250 of the most common ports on all IPv4 space.
  * **Global Extended**—low background rate discovery of the remaining 65k ports, excluding those covered in KAM base and KAM extended.
  * **KAM (Known Assets Monitoring) Base**—daily discovery of approximately 300 of the most common ports on customer-attributed assets.
  * **KAM Extended**—weekly discovery of approximately 2800 of the most common ports on customer-attributed assets. These do not overlap with KAM Base.
* **Monitoring Scans**
  * Daily on all responsive services.
* **Attack Surface Testing Scans**
  * Daily on configured services.

[only XSIAM XDR]

## **Known Assets Monitoring**

[/only]

[only XSIAM]

Cortex XSIAM performs global scans twice a week on a limited set of ports by default. For customers who opt in, Cortex XSIAMperforms targeted scanning of known assets daily. Known Assets Monitoring (KAM) brings three significant benefits to the data delivered by Cortex XSIAM:

[/only]

[only XDR]

Cortex XDR performs global scans twice a week on a limited set of ports by default. For customers who opt in, Cortex XDR performs targeted scanning of known assets daily. Known Assets Monitoring (KAM) brings three significant benefits to the data delivered by Cortex XDR:

[/only]

[only XSIAM XDR]

* Additional ports and protocols
  * Port/protocol pairs not included in global scans, including port 25/SMTP, 500/UDP
  * SMB version enumeration
* TLS/SSL scanning
  * Determination of supported cipher suites and protocol versions for TLS/SSL services
* Frequent scanning and data delivery
  * Faster data delivery for reduced time to notification of new exposures

### **Opting in to Known Assets Monitoring**

Note the following prerequisites for Known Assets Monitoring (KAM):

* KAM uses more exhaustive payloads than global scans, so we recommend validating your network before opting in. KAM will be turned on once we have consent from the network owner that all identified ranges have been validated.
* We recommend verifying that KAM source IP addresses are not blocked on your automated intrusion prevention system (IPS), intrusion detection system (IDS), or firewalls and that anti-scanning and DDoS rules do not apply to these specific IP ranges.
  * Cortex scans your external attack surface only, so we do not need any access inside your network.
  * The amount of traffic you receive from our scanners depends on the KAM configuration (basic or extended) and the total amount of IP space owned by your organization.
* Contact your Customer Success Team to learn more and opt in to KAM.

[/only]

## **Scanning ports and protocols**

Cortex detects protocol-validated services on the IPv4 and IPv6 space of the internet through a series of specialized payloads that target specific port-protocol pairs. Following are examples of some of the protocols and ports on which Cortex checks for active services throughout a standard global scan.

**Note:**
The following lists are not exhaustive. For current and complete lists, contact your customer success team.

* **Sample protocols**: SSL, FTS, SSH, Telnet, HTTP, POP3, RDP, FTP, XMPP, Postgres, VNC, UDP, etc
* **Sample Ports**: 0, 20, 21, 22, 23, 25, 53, 67, 68, 80, 81, 82, 83, 88, 110, 111, 118, 123, 135, 137, 138, 139, 143, 161, 179, 389, 401, 443, 444, 445, 465, 500, 502, 554, 587, 593, 808, 873, 888, 943, 987, 990, 993, 995, 1000, 1024, 1025, 1026, 1028, 1112, 1234, 1250, 1433, 1434, 1443, 1521, 1717, 1723, 1900, 1911, 2001, 2002, 2078, 2080, 2082, 2083, 2084, 2085, 2086, 2087, 2096, 2121, 2160, 2161, 2222, 2323, 2443, 2483, 2484, 2525, 3000, 3052, 3306, 3333, 3388, 3389, 3390, 3443, 3493, 3905, 3909, 3917, 3929, 3975, 3978, 4002, 4100, 4117, 4172, 4343, 4430, 4433, 4443, 4444, 4500, 4506, 4567, 4786, 4911, 5000, 5001, 5060, 5061, 5222, 5269, 5351, 5353, 5432, 5443, 5555, 5632, 5800, 5900, 5901, 5902, 5903, 5904, 5905, 5906, 5907, 5908, 5909, 5910, 5916, 5984, 5985, 5986, 6001, 6002, 6363, 6379, 6443, 7001, 7080, 7170, 7443, 7547, 7777, 8000, 8005, 8008, 8009, 8010, 8015, 8020, 8080, 8081, 8082, 8083, 8085, 8088, 8090, 8094, 8139, 8140, 8159, 8194, 8195, 8196, 8197, 8198, 8209, 8210, 8211, 8212, 8213, 8214, 8215, 8216, 8217, 8218, 8219, 8220, 8282, 8290, 8291, 8292, 8293, 8294, 8333, 8443, 8444, 8530, 8531, 8800, 8880, 8887, 8888, 8899, 8991, 8999, 9000, 9002, 9042, 9080, 9091, 9092, 9100, 9200, 9418, 9443, 9444, 9595, 9983, 9997, 10000, 10010, 10443, 11211, 11495, 11553, 12345, 16010, 17185, 17516, 17778, 18080, 18574, 20249, 21242, 22460, 25789, 25827, 27017, 28080, 30005, 30006, 30010, 30083, 30303, 32400, 37443, 37777, 38080, 38520, 40000, 40005, 42713, 44344, 44818, 47001, 47693, 47808, 49501, 49502, 50001, 50067, 50070, 50580, 50805, 50995, 50996, 50997, 51005, 51007, 51200, 51401, 52200, 52311, 52590, 52869, 53300, 53524, 53631, 54041, 54498, 54528, 55918, 56222, 58000, 58603, 60000, 60243, 60443, 61337, 62078

## **Scanning activity**

[only XSIAM]

Cortex Xpanse at Palo Alto Networks takes an outside-in approach to network security and asset management. We continuously scan the global internet to monitor our customers' internet-facing attack surface and discover emerging threats.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Palo Alto Networks Cortex ASM takes an outside-in approach to network security and asset management. We continuously scan the global internet to monitor our customers' internet-facing attack surface and discover emerging threats.

[/only]

Our scanning activity on the ranges below is CFAA-compliant. You can mark our ranges as non-malicious in your system so that you stop getting alerts, or configure your firewall to drop traffic from our ranges.

**Web Crawler IP address ranges**

```programlisting
34.9.68.172/32
34.10.239.243/32
34.27.211.173/32
34.27.225.155/32
34.30.190.3/32
34.41.11.186/32
34.59.252.78/32
34.61.250.66/32
34.68.144.43/32
34.70.92.31/32
34.72.176.129/32
34.122.147.229/32
34.123.2.157/32
34.123.170.104/32
34.134.147.26/32
34.135.21.42/32
34.170.62.41/32
34.172.231.216/32
35.188.181.143/32
35.225.160.130/32
35.226.154.235/32
35.253.67.164/32
104.197.69.115/32
136.64.85.154/32
136.65.232.232/32
136.71.30.226/32
136.112.50.228/32
136.116.116.163/32
```

[only XSIAM]

**Core Xpanse scanning ranges**

[/only]

[only XDR CLOUD-PM CLOUD-RT]

**Core ASM scanning ranges**

[/only]

```programlisting
35.203.210.0/23
144.86.173.0/24
147.185.132.0/23
162.216.149.0/24
162.216.150.0/24
172.105.147.0/24
198.235.24.0/24
205.210.31.0/24
216.25.88.0/21

2604:a940:300:5b6::/64
2604:a940:301:225::/64
2604:a940:302:118::/64
```

[only XSIAM]

If you believe you have discovered abuse associated with Cortex Xpanse scans, please contact us at scaninfo@paloaltonetworks.com.

[/only]

[only XDR]

If you believe you have discovered abuse associated with Cortex ASM scans, please contact us at scaninfo@paloaltonetworks.com.

[/only]

[only CLOUD-PM CLOUD-RT]

If you believe you have discovered abuse associated with Cortex attack surface management scans, please contact us at scaninfo@paloaltonetworks.com.

[/only]
