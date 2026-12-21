# Workday Orchestrate Copilot Agent

A GitHub Copilot custom agent for developing Workday Orchestrate integration
apps from VS Code. It works outside Workday and uses the local workspace,
available Copilot tools, Workday documentation, and WDCLI when available.

## Install

The agent is in `.github/agents/workday-orchestrate.agent.md`. It is available
when this repository is open in VS Code. To use it across projects with the
Copilot harness, copy that file to `~/.copilot/agents/`, then start a new
Copilot session and select **Workday Orchestrate Builder** in the agent picker.
Alternatively, copy it to `.github/agents/` in an integration app's workspace.
See [VS Code custom agent locations](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference#_custom-agent-file-locations).
An agent with the same filename in a workspace takes precedence over the
user-level copy.

Install updates by copying the file again after reviewing your existing copy.
The agent file contains instructions, not a Workday app or a grant of access.
Tool availability and approval prompts depend on your Copilot configuration.

## Prerequisites

- VS Code with GitHub Copilot and access to the required local tools.
- A Workday account with appropriate App Hub and tenant permissions for
  actions you request. Sign in interactively when needed; never share tokens.
- [WDCLI](https://developer.workday.com/doc/GUID-fab8db7c-9305-41d2-8606-64aa81ce2e68-enHYPHENus.md)
  is optional. The agent asks whether it is available and permitted before
  using it; no CLI installation is required for the browser workflow.
- An existing app source download or a supported app-creation workflow.
  Workday's [Local Disk Sync](https://developer.workday.com/doc/GUID-b301c530-04b0-4976-a937-62d51f29d4f7-enHYPHENus.md)
  is an optional way to edit an existing App Hub app alongside Builder, subject
  to entitlement, an approved Chromium-based browser, and corporate policy.

## Without WDCLI

Create the app in Workday Builder if necessary, save it to App Hub, then
download its source in the browser and extract it to a local folder. Open that
folder in Copilot. When Local Disk Sync is available, open the same folder in
Builder; local edits then appear in Builder. Confirm before editing a live
synced folder. Validate in Builder and separately approve any App Hub save,
deployment, or execution. If sync or browser automation is unavailable, the
agent provides manual Builder steps rather than claiming they were performed.

## What it can do

Ask the agent to create, change, review, or troubleshoot an integration. Give
it the intended behavior and, for an existing app, identify the authoritative
local folder or App Hub app and version. It can inspect and edit local source,
consult documentation, and use supported WDCLI commands when authorized.

Workday access comes from the signed-in user's permissions, not this agent.
The agent cannot grant itself Workday permissions or guarantee that a
particular action is available. App Hub writes, deployment, and integration
execution require separate approval. Local checks and WDCLI App Builder
validation do not replace Orchestration Builder validation or tenant tests.
When a required operation is not supported or accessible, the agent reports
the blocker and the next manual step rather than claiming success.
