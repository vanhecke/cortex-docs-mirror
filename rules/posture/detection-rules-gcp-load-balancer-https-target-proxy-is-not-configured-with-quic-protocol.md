# GCP Load balancer HTTPS target proxy is not configured with QUIC protocol
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_LOAD_BALANCER_TARGET_HTTPS_PROXY
Clouds: GCP
FID: 60000275
FType: GCP Load balancer HTTPS target proxy is not configured with QUIC protocol
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-load-balancer-https-target-proxy-is-not-configured-with-quic-protocol

## Description

GCP Load Balancer HTTPS target proxies lacking QUIC protocol configuration present a security risk. This misconfiguration can lead to slower connection establishment times and reduced resilience against network congestion. The QUIC protocol offers several performance and security enhancements over traditional TCP. Disabling QUIC exposes the load balancer to potential performance bottlenecks and increased latency, impacting application responsiveness. Attackers might exploit these performance weaknesses for denial-of-service attacks or to gain an advantage in network-based attacks. Without QUIC, applications served by the load balancer may experience slower response times, impacting user experience and potentially affecting business operations. Enabling QUIC improves connection speed and reliability, enhancing the overall security posture by mitigating performance-based attacks and improving the user experience. Faster and more reliable connections reduce the window of vulnerability for attacks. To mitigate this misconfiguration, explicitly enable the QUIC protocol in all GCP Load Balancer HTTPS target proxy configurations.

## Remediation

Login to GCP Portal Go to Network services (Left Panel) Select Load balancing Select the reported load balancer Click on the 'EDIT' button on the top Select 'Frontend configuration', Click on "HTTP/3 (QUIC) negotiation" under ADDITIONAL CERTIFICATES section Select 'Enabled' from the dropdown Click on 'Done' Click on 'Update'
