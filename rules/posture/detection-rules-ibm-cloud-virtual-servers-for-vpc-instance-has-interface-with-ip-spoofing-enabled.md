# IBM Cloud Virtual Servers for VPC instance has interface with IP-spoofing enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: IBM_VIRTUAL_SERVER_VPC_INSTANCE
Clouds: IBM_CLOUD
FID: 60000752
FType: IBM Cloud Virtual Servers for VPC instance has interface with IP-spoofing enabled
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1498.002 (T1498.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/ibm-cloud-virtual-servers-for-vpc-instance-has-interface-with-ip-spoofing-enabled

## Description

Virtual Servers for VPC instances running with IP spoofing permitted on a network interface can emit traffic using source addresses they do not own, breaking the assumption that a packet's source address identifies its sender. By default a network interface may send only packets whose source address matches its own, and the platform silently drops anything else. Allowing IP spoofing disables that check for the interface. A compromised workload can then forge its source address to impersonate another host, bypass controls that permit traffic based on source address, and conduct on-path or reflection attacks against peers in the same virtual network. The forged traffic also frustrates investigation, because flow records and application logs attribute the activity to whichever address the attacker chose. Loss of source address integrity undermines every network control expressed in terms of source, including security group rules, access control lists and application allowlists. Attribution during incident response becomes unreliable, so an intrusion can be traced to the wrong workload or missed entirely. The setting is normally required only by routing or network appliance software, so where it appears on a general purpose workload it is usually unnecessary and represents avoidable exposure. Disable IP spoofing on interfaces attached to workloads that do not route traffic on behalf of others. Where a genuine routing or appliance function requires it, isolate that instance in a dedicated subnet, restrict which peers accept its traffic, and record the exception so it is reviewed.

## Remediation

Manual steps: IBM Virtual Server VPC Instance - Manual remediation steps: Log in to the IBM Cloud Console Click on 'Menu Icon' and navigate to 'VPC Infrastructure' and then 'Virtual server instances' Select the 'Virtual server instance' reported in the alert Under 'Network interfaces' tab, click on edit icon and set 'Allow IP spoofing' to disabled for each network interface. Click on 'Save'
