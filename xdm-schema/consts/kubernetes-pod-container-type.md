---
tags:
  - cortex-xsiam
---

# XDM\_CONST.KUBERNETES\_POD\_CONTAINER\_TYPE

The Kubernetes pod container type

| Original | Mapped                                               | Description                                                                                                                                                         |
| -------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MAIN     | XDM\_CONST.KUBERNETES\_POD\_CONTAINER\_TYPE\_MAIN    | A main application container defined in pod.spec.containers.                                                                                                        |
| INIT     | XDM\_CONST.KUBERNETES\_POD\_CONTAINER\_TYPE\_INIT    | An init container defined in pod.spec.initContainers that runs to completion before main containers start.                                                          |
| SIDECAR  | XDM\_CONST.KUBERNETES\_POD\_CONTAINER\_TYPE\_SIDECAR | A sidecar container (Kubernetes 1.28+) defined in pod.spec.initContainers with restartPolicy=Always, running alongside main containers for the lifetime of the pod. |
