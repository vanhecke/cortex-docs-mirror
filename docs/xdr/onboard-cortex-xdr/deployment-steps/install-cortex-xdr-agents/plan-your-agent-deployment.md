# Plan your agent deployment

Path: Cortex XDR Documentation > Onboard Cortex XDR > Deployment steps > Install Cortex XDR agents > Plan your agent deployment
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/deployment-steps/install-cortex-xdr-agents/plan-your-agent-deployment
Products: cortex-xdr
Summary: Plan a Cortex XDR agent rollout for your endpoints and environment.
You typically deploy Cortex XDR agent software to endpoints across a network after an initial proof of concept (POC), which simulates your corporate production environment. During the POC or deployment stage, you analyze security events to determine which are triggered by malicious activity and which are due to legitimate processes behaving in a risky or incorrect manner. You also simulate the number and types of endpoints, the user profiles, and the types of applications that run on the endpoints in your organization, and, according to these factors, you define, test, and adjust the security policy for your organization.

The goal of this multi-step process is to provide maximum protection to the organization without interfering with legitimate workflows.

After the successful completion of the initial POC, we recommend a multi-step implementation in the corporate production environment for the following reasons:

* The POC doesn't always reflect all the variables that exist in your production environment.
* There is a rare chance that the XDR agent will affect business applications, which can reveal vulnerabilities in the software as a prevented attack.
* During the POC, it is much easier to isolate issues that appear and provide a solution before full implementation in a large environment where issues could affect a large number of users.

A multi-step deployment approach ensures a smooth implementation and deployment of the Cortex XDR

Cortex XDR solution throughout your network. Use the following steps for better support and control over the added protection.

- 1. Calculate the bandwidth required to support the number of agents you plan to deploy.: As needed — For every 100,000 agents, allocate 120 Mbps of bandwidth. The bandwidth requirement scales linearly. For example, to support 300,000 agents, plan to allocate 360 Mbps of bandwidth (three times the amount required for 100,000 agents).
- 2. Set up Cortex XDR access services: Firewall configuration: Enable access to Cortex XDR communication servers, storage buckets, and resources.
- 2. Set up Cortex XDR access services: Required certificates to establish secure communication
- 2. Set up Cortex XDR access services: Enable access for Windows CRL checks (Windows only)
- 2. Set up Cortex XDR access services: Enable peer-to-peer content updates
- 2. Set up Cortex XDR access services: Validate compatibility with third-party security products
- 3. Install the Cortex XDR agent on a pilot group of endpoints: 1 week — Decide which agent type each group of endpoints needs (Standard, Cloud Optimized, or Targeted) before you [create installation packages](create-an-installation-package.md). The agent type is set in the installation package.
Install the Cortex XDR agent on a small number of endpoints (3 to 10).
Test the expected behavior of the Cortex XDR agents (collection and policy) and confirm that there is no change in the user experience.
Review Where can I install the cortex XDR agent for supported versions and operating systems.
- 4. Expand the Cortex XDR deployment.: 2 weeks — Gradually expand agent distribution to larger groups that have similar attributes (hardware, software, and users). At the end of two weeks, you can have Cortex XDR deployed on up to 100 endpoints.
- 5. Complete the Cortex XDR installation.: 2 or more weeks — Broadly distribute the Cortex XDR agent throughout the organization until all endpoints are protected.
- 6. Define corporate policy and protected processes.: Up to 1 week — Add protection rules for third-party or in-house applications and then test them.
- 7. Refine corporate policy and protected processes.: Up to 1 week — Deploy security policy rules to a small number of endpoints that use the applications frequently. Fine-tune the policy as needed.
- 8. Finalize corporate policy and protected processes.: A few minutes — Deploy protection rules globally.
