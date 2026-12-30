# NexSutra ISP Portal — project context

- Repository: NexSutra/NexSutra_ISP_Portal
- Accountable owner: Rupesh Basnet
- Tier-1 NEAF: v0.3.0 (`f01db2281ae71482fc3ffc4bc4128634cf6a6cbb`)
- Tier-2 Agent Kits: v1.0.0_iot_camera_kits (`1f2bc93fe9eb917e0412e3ed6cad89fc0e51f50b`)
- Current lifecycle: initial portal scope and framework adoption. Product implementation requires a scoped task and owner direction.

## Write boundaries

No unattended implementation is authorized by this context. Obtain a bounded assignment or direct supervised owner instruction before editing. The submodules are read-only. Sibling repositories, production deployment, credentials and live customer data are outside scope.

## Product boundaries

The portal serves ISP operators managing and monitoring camera services in a deployment owned by each ISP. It never requests or displays customer media, recordings, snapshots or media grants. The backend owns authorization and persistent business rules. Use authorized management APIs and synthetic fixtures. Keep subscriber viewing, gateway protocols and infrastructure orchestration separate.

## Specifications and verification

Read [scope](../docs/scope.md) and [API integration](../docs/api-integration.md). API coverage and UI tooling remain to be established. For documentation changes check links, JSON parsing, the Git diff and submodule pins. Select runtime checks and independent review according to each authorized task's risk.
