# How policies and rules work together
> Understand how Cortex cloud workload rules detect violations and policies create issues or apply preventive actions.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/cloud-security/rules-and-policies/cloud-workload-policies-and-rules/how-policies-and-rules-work-together, cortex-cloud-posture-management/rules-and-policies/cloud-workload-policies-and-rules/how-policies-and-rules-work-together, cortex-cloud-runtime-security/rules-and-policies/cloud-workload-policies-and-rules/how-policies-and-rules-work-together

[only XSIAM]

Cloud Workload Policies serve as enforcement mechanisms that govern the responses to the identified findings, whereas Cloud Workload Rules establish the criteria for evaluation but do not initiate any actions unless incorporated within a policy.

[/only]

[only CLOUD-PM CLOUD-RT]

_Cloud Workload Policies_ serve as enforcement mechanisms that govern the responses to the identified findings, whereas _Cloud Workload Rules_ establish the criteria for evaluation but do not initiate any actions unless incorporated within a policy.

[/only]

In the absence of an associated policy, rules exist solely as evaluative criteria and do not generate alerts or trigger any response actions. Policies determine how findings from rules are escalated to issues or preventive measures.
