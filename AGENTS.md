# ISP Portal engineering instructions

Before planning or editing, read the pinned Tier-1 `.neaf/neaf/AGENTS.md` and `.neaf/neaf/docs/WORKFLOW.md`, the Tier-2 rules under `.agent_kits/nexsutra-agent-kits/plugins/` selected by `.agents/plugins.json`, the skills selected in `.agents/skills.json`, and `.agents/project-context.md`.

Verify both submodule pins against the parent Git tree. Stop if a dependency, scoped authorization, baseline or required review is missing. Follow NEAF specification-first engineering and risk-proportionate verification. Keep builder and reviewer separate. Use the pinned `iot-subagent-dispatch` guidance for specialist work.

The portal is for ISP service management and monitoring. ISP operators must have no access to customer live feeds, recordings, snapshots or media grants. Backend authorization is mandatory. Each ISP operates its own deployment. Use synthetic fixtures only. Do not expose device credentials or connect to live systems without explicit authorization.

Use task branches and reviewed pull requests. Do not merge, deploy, alter shared pins or enable CI without the applicable human authorization. These instructions are procedural and do not enforce permissions.
