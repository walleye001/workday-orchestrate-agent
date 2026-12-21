# Workday Orchestrate Developer Agent

This directory contains a native Workday Custom Agent definition and skill,
adapted from the VS Code Orchestrate agent:

- `agents/orchestrate-developer.agent`
- `agents/orchestrate-development.agentskill`

These are component drafts, not a complete App Hub app or a validated upload
package. They have not been imported, validated, deployed, registered, or
tested in Workday. No app manifest, tenant identifiers, credentials, or
tenant-specific tool WIDs are included.

## Use in Workday

1. Create an Agent app in Workday App Builder and connect an approved
   development tenant. Follow Workday's
   [custom agent instructions](https://developer.workday.com/doc/GUID-c2e04f80-557a-4968-8957-9f1210156908-enHYPHENus.md).
2. Add an agent and skill using App Builder's supported component editor,
   using the corresponding local files as the source. Set their component
   names to match the `name` fields and ensure the agent references the
   skill. Use the Builder-generated app manifest for any later app upload;
   this directory alone is not an app upload package.
3. Validate in App Builder. This draft intentionally declares empty tool
   lists; whether a tool-free skill is accepted must be confirmed there.
   If Workday requires a tool, discover a suitable one and its actual WID,
   configure both lists, and validate again; do not invent IDs.
4. After separate approval, save and deploy to a development tenant,
   configure and activate the agent in Agent System of Record, and test with
   sanitized inputs and appropriate security.

## Capabilities and limits

Without configured tools, the agent can advise on supplied information and
draft proposed changes. It cannot access VS Code, run WDCLI, browse the
documentation links, inspect App Hub, create or modify an orchestration,
deploy an app, or execute a test. References are for the developer to consult
unless a suitable supported tool is configured.

To enable actions, identify appropriate Workday Agent-Ready MCP tools or
Custom Agent Actions, discover the actual names and WIDs in the target
environment, configure `allowed-tools` and `tool-wids`, and verify
permissions and behavior. No documented tools for editing Orchestrate
source have been established for this draft. Workday's native runtime does
not give this agent the local VS Code and WDCLI capabilities of the original
agent automatically.

See Workday's [sample artifacts](https://developer.workday.com/doc/GUID-7e74bb3c-7459-4516-bda7-abe03b7aa456-enHYPHENus.md),
[tool reference](https://developer.workday.com/doc/GUID-518c7fda-2746-4b4b-86d0-64fe8e7b2852-enHYPHENus.md),
and [tool discovery instructions](https://developer.workday.com/doc/GUID-f86470b2-4283-48e6-8d7e-18c91c470878-enHYPHENus.md).
