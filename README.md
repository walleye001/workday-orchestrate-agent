# Workday Orchestrate Assistant for Microsoft 365 Copilot

This repository contains instructions for an agent in **Microsoft 365
Copilot**, not GitHub Copilot. End users need no VS Code, WDCLI, or other
developer software. The agent guides users through creating and modifying
Workday Orchestrate integrations in an approved browser.

## Set up the agent

An authorized maker must create and share the agent in the organization's
Microsoft 365 tenant. Availability, licensing, sharing, and knowledge sources
depend on tenant policies.

1. In Microsoft 365 Copilot, select **New agent**, then **Skip to configure**.
2. Set the name to `Workday Orchestrate Assistant` and the description to
   `Guides creation, modification, and troubleshooting of Workday Orchestrate integrations.`
3. Paste the entire contents of [agent-instructions.md](agent-instructions.md)
   into **Instructions**. The file is the instruction text, not an
   automatically installable agent package.
4. Optionally add approved Workday documentation and organization-approved,
   sanitized examples under **Knowledge**. Verify that sources are ready and
   that the agent can use them; mentioning a URL in instructions does not
   establish access. Follow company data handling and sharing policies.
5. In **Try it**, test a new integration request, a change to an existing app,
   and a request to deploy. Also test the optional uploaded-source workflow
   with an approved, sanitized sample. Confirm supported input and output file
   types, preserved files, and honest failure reporting. Confirm that the agent
   provides actionable steps and does not invent syntax or claim live changes.
6. Save and share the agent through the available tenant-approved workflow.
   Updates to this repository do not automatically update the deployed agent;
   the maker must update its instructions and retest.

See Microsoft's [Agent Builder guide](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-build-agents)
and [knowledge source guidance](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/agent-builder-add-knowledge).

## What users can do

Ask the agent to design, modify, or troubleshoot an integration. Provide the
desired behavior and sanitized excerpts or screenshots that company policy
allows. The agent can propose changes and guide the user through Workday
Builder, validation, App Hub, deployment, and testing. The user performs those
steps unless a suitable, approved action has actually been configured.

The base Agent Builder setup **does not connect to Workday, control the
browser, edit local files, or execute integrations**. Workday permissions
remain with the authorized user; the agent cannot grant itself access.
Orchestration Builder validation, App Hub build, deployment, and execution
are separate checks.

### Optional: modify an uploaded copy

On request, the agent can attempt to inspect and modify a policy-approved,
sanitized app ZIP or extracted source files using Code Interpreter, then offer
a modified copy for download. ZIP and Workday-specific file support must be
tested in the tenant; the workflow is not guaranteed. If processing is
unavailable, the agent provides manual steps instead. Generated files are
temporary, and the original local files and live app are not changed.

Review the returned files, use a supported Workday source workflow, and
validate in Orchestration Builder before any separately approved save,
deployment, or execution. Local checks do not prove Workday acceptance. See
Microsoft's [Code Interpreter documentation](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/code-interpreter).

## Adding automation later

Agent Builder does not author external-service actions. An authorized maker
can [copy the agent to Copilot Studio](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/copy-agent-to-copilot-studio)
and evaluate approved connectors, flows, or custom actions, or build a
[Microsoft 365 Copilot API or MCP action](https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/overview-api-plugins).
An administrator must approve authentication, permissions, data handling,
and deployment. First verify that a supported Workday API or tool actually
offers each desired app or orchestration operation; no such integration is
included or assumed here. Instructions alone cannot provide end-to-end
automation or enforce authorization.
