# Network configuration

Path: Cortex XSIAM APIs > Broker VM (On-Appliance) > Network configuration
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/broker-vm-on-appliance/network-configuration
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/broker-vm-on-appliance/network-configuration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Server: https://{broker_host}
API version: 1.0.0

Configure the on-appliance network stack: physical interfaces, Docker internal subnet, outbound proxy, NTP servers, SSL serving certificate, trusted CA bundle. All six endpoints carry a 1/sec/IP rate limit and several are ⚠️ Operationally Dangerous (see per-operation descriptions).


## Parts

- [Part 2](network-configuration--02-configure-or-disable-a-physical-network-interface.md)
- [Part 3](network-configuration--03-configure-the-outbound-http-socks-proxy.md)
- [Part 4](network-configuration--04-install-a-custom-trusted-ca-bundle.md)
