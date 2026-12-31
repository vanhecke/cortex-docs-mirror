# Security controls
> Use Cortex security controls to assess compensating-control effectiveness and residual exposure risk.
Applies to: XSIAM XDR CLOUD-RT
Topics: exposure-management
src: cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/security-controls, cortex-xdr/detect-investigate-and-respond-to-threats/exposure-management/security-controls, cortex-cloud-runtime-security/exposure-management/exposure-management/security-controls

**Security controls** allow you to reduce visibility gaps by providing a clear, granular picture of the security mechanisms deployed in your cloud environment. This helps you go from managing inherent risk (theoretical danger in a vacuum) to quantifying residual risk, meaning the actual danger remaining after your defenses do their job. With Security Controls you can move beyond counting defects and alert fatigue to a more accurate view of your risk landscape that takes into account the defenses you already have in place.

Before you proceed with implementation and rollout, it is important to understand the following key concepts:

* **Security control**: This is the security measure or technology you have deployed, for instance, a Palo Alto Networks Next Generation Firewall (NGFW). You can inform Cortex about the existence of risk mitigation devices or custom security controls.
* **Compensating control**: This is the effectiveness of a technology against a specific finding, for instance, NGFW's effectiveness in mitigating against Log4Shell. You can specify how effective a control is to mitigate risk for specific findings and issues, using states like Effective, Partially Effective or Not Effective.

**Note:**
Control changes do not occur in real time. Updates are triggered only when a Findings update takes place.

[only XSIAM XDR]

The Cortex platform can automatically detect current security controls you may already have in place. The effectiveness of these controls is calculated without any additional effort on your part. Based on your environment's current topology and configuration, Cortex can asses the effectiveness of security controls such as Cortex XDR Agent and VM-Series NGFW (Next-Generation Firewall).

**Note:**
Auto-detection of controls is supported when certain constraints regarding topology and configuration are met. Learn more about [Network Exposure Detection](../../cloud-security/network-exposure-detection/internet-exposure-detection.md).

[/only]
