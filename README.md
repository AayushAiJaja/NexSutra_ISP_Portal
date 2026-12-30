# NexSutra ISP Portal

The ISP Portal is the web interface for ISP staff to monitor and manage the NexSutra camera service in their own deployment.

## Purpose

Give authorized ISP operators a single place to understand service health, manage subscriber services and device assignments, and review operational actions. Each ISP operates its own NexSutra deployment. The same portal release should be configurable for each deployment.

## Proposed pilot scope

| Area | Intended capabilities |
| --- | --- |
| Dashboard | Service health, active subscribers, and online/offline device counts |
| Subscribers | View and manage subscriber service accounts |
| Device inventory | View cameras and gateways and manage their subscriber assignments |
| Service management | Activate, suspend, and configure camera services |
| Health monitoring | View connectivity, errors, and availability |
| Audit history | Review authorized operator actions and configuration changes |

Service plans and limits can be added when the backend contract and pilot needs are confirmed.

## Boundaries

- ISP staff cannot view live customer feeds, recordings, or snapshots through the portal. The portal must not request or receive media access tokens.
- The subscriber viewing experience belongs to a separate interface.
- Backend services own authorization, business rules, and persistent state. The portal uses authorized management APIs. Hiding UI controls does not enforce access restrictions.
- Camera Platform owns camera sessions and media authorization. Legacy Gateway owns edge connectivity and camera integration.
- Infrastructure and container management own deployment operations. Software update and maintenance workflows remain outside the initial portal scope.

## Integration approach

Map each portal operation to an existing backend API before implementing it. Record missing capabilities and assign ownership explicitly. A dedicated management API may be needed if existing interfaces cannot safely support these operations. Authentication and operator roles must be enforced by the backend, with auditable changes.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── scope.md
│   └── api-integration.md
├── web/
│   └── README.md
├── tests/
│   └── README.md
└── deploy/
    └── README.md
```

## Status

Initial scope and repository structure. The UI framework, API contracts, identity integration, and deployment packaging remain to be decided. No application implementation is included yet.

## Engineering framework

This repository uses [NEAF](https://github.com/NexSutra/NexSutra_Engineering_Agentic_Framework) for engineering governance and [NexSutra Agent Kits](https://github.com/NexSutra/NexSutra_Agent_Kits) for IoT and camera domain guidance. Both are pinned Git submodules.

Initialize the dependencies with `git submodule update --init --recursive` and verify the pins with `git submodule status`. Read [AGENTS.md](AGENTS.md) and [project context](.agents/project-context.md) before work. See [plugin selection](.agents/plugins.json) and [skill selection](.agents/skills.json) for the applicable guidance.

Use scoped tasks, risk-appropriate verification and independent review where required. Human acceptance and release decisions remain with the owner. The guidance does not technically enforce permissions.
