# Cloud workload policies
> Choose a policy type based on the kind of security violation you want to detect or prevent.
Applies to: K8S
Topics: kspm
Other versions: XSIAM CLOUD-PM CLOUD-RT `../cloud-security/rules-and-policies/cloud-workload-policies-and-rules/cloud-workload-policies.md`
src: kubernetes-security/cloud-workload-policies-and-rules/cloud-workload-policies

Each cloud workload policy has a type that decides what it checks. Choose the type that matches the violation you want to find, then set the scope, evaluation stage, and action. Depending on the type and stage, a policy can create an issue or prevent the violation and create an issue.

* **Misconfiguration policies:** Check workloads for misconfigurations against security standards and your organization's guidelines. These policies can include both default and custom rules.
* **Malware policies:** Detect malicious files in workloads, based on attributes such as file name, path, size, and detection method.
* **Secret policies:** Find sensitive information, such as API keys and credentials, in workloads.
* **Trusted image policies:** Make sure the container images and VMs deployed to your Kubernetes environments are authentic and untampered, for example, by limiting the allowed image sources.
* **Admission Security policies:** Check each request to create or update a Kubernetes resource against threat rules from the Palo Alto Networks security research team, grouped into categories such as container escape and cryptominers. Misconfiguration policies check how a resource is configured, but Admission Security policies look for threats. For each rule category, you choose whether a match creates an issue or blocks the request and creates an issue. These policies don't scan resources that are already running.
