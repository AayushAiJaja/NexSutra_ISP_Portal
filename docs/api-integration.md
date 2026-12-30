# API integration

The portal requires authorized management APIs. Existing endpoint availability has not yet been verified.

| Portal capability | Backend owner to confirm | Status |
| --- | --- | --- |
| Service health | Camera Platform and gateway management | To map |
| Subscriber service accounts | Management backend | To map |
| Camera and gateway inventory | Camera Platform and gateway management | To map |
| Device assignment | Management backend | To map |
| Service activation and suspension | Management backend | To map |
| Operator audit history | Management backend | To map |

For each operation, record the owning service, endpoint and schema, required role, error responses, audit behavior and integration tests. Identify missing capabilities before proposing new backend endpoints. Do not expose media grants or camera credentials to the portal.
