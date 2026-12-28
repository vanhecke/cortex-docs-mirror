---
tags:
  - cortex-cloud
  - cortex-cloud-posture
---

# Changed Features

These features have been modified or removed in this release.

| FEATURE           | DESCRIPTION                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Access Management | <ul><li><strong>Role setting transition</strong>: Role permissions for Report Templates, Scripts, Playbooks, and Saved Queries have changed to allow for managing access at the individual custom object level.</li><li><strong>“Restricted” access</strong>: All newly created custom objects are now <strong>Restricted</strong> by default, meaning only the user who created them can access them. The access can then be changed to <strong>Public</strong> for those customers who do not require per-object access.</li><li><strong>Owner-only deletion</strong>: Only the object <strong>Owner</strong> (the user who created them) or an Administrator can delete a custom object; <strong>Editors</strong> cannot.</li></ul> |
