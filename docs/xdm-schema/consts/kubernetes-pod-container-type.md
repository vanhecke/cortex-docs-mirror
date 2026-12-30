# XDM_CONST.KUBERNETES_POD_CONTAINER_TYPE

Path: XSIAM Data Model Schema > XDM Consts > XDM_CONST.KUBERNETES_POD_CONTAINER_TYPE
Source: https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/consts/kubernetes-pod-container-type
Products: cortex-xsiam
The Kubernetes pod container type

| Original | Mapped | Description |
| --- | --- | --- |
| MAIN | XDM_CONST.KUBERNETES_POD_CONTAINER_TYPE_MAIN | A main application container defined in pod.spec.containers. |
| INIT | XDM_CONST.KUBERNETES_POD_CONTAINER_TYPE_INIT | An init container defined in pod.spec.initContainers that runs to completion before main containers start. |
| SIDECAR | XDM_CONST.KUBERNETES_POD_CONTAINER_TYPE_SIDECAR | A sidecar container (Kubernetes 1.28+) defined in pod.spec.initContainers with restartPolicy=Always, running alongside main containers for the lifetime of the pod. |
