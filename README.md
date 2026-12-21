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
   establish access. Use the **Workday references** below and follow company
   data handling and sharing policies.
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

## Workday references

- [Workday Developer documentation index](https://developer.workday.com/llms.txt):
  current documentation and links to individual Markdown pages.
- [Creating Integrations Using Workday Orchestrate course manual](https://doc.workday.com/workday-education/en-us/course-manuals/creating-integrations-using-workday-orchestrate/creating-integrations-using-workday-orchestrate-co.html?toc=0):
  app lifecycle, Builder, RaaS, WQL, APIs, validation, error handling, and
  suborchestrations. Access may depend on Workday and company permissions.
- [DevCon Orchestrate examples](https://github.com/pkalyanig/devcon2026/tree/main/docs/orchestrate):
  examples for Agent Actions, SFTP, connectors, and Developer Copilot. Verify
  release, tenant entitlement, and app-type applicability against Workday docs.
- [RaaS request](https://developer.workday.com/doc/GUID-bd5c7437-7ad2-4917-8dfa-cf886aa22ff2.md),
  [text functions](https://developer.workday.com/doc/GUID-2a9723f2-a711-4b67-bdba-9951ccf52064.md),
  [text templates](https://developer.workday.com/doc/GUID-e2785ee9-6d55-4f43-b375-a2e546da6503.md),
  [Branch on Conditions](https://developer.workday.com/doc/GUID-925c6c89-cd46-4d9d-858d-cc07fe5d2b8b.md),
  and [Validate](https://developer.workday.com/doc/GUID-db7922c4-80e9-4ecc-939f-ee862af0a046.md).
- [Create integration attributes](https://developer.workday.com/doc/GUID-7c31d30e-c5cc-491c-9dff-0601d4d8ce7c.md)
  and [assign values](https://developer.workday.com/doc/GUID-fa77cf35-9c39-4c02-b463-8acf1cd9a0d3.md).
- [Local Disk Sync for Integration Apps](https://developer.workday.com/doc/GUID-9de9bb2f-434c-4e89-8c1e-bcc9746bb6de-enHYPHENus.md)
  and [Local Disk Sync setup](https://developer.workday.com/doc/GUID-b301c530-04b0-4976-a937-62d51f29d4f7-enHYPHENus.md).
  Workday requires an Extend SKU for Integration Apps.

To ground the agent, an authorized maker can add supported public website
URLs under **Configure > Knowledge > Enter URL**, or select permitted,
organization-approved files in SharePoint or OneDrive. Microsoft currently
limits public website sources to four URLs, at most two path levels, with no
query parameters: individual deep links above, including the course URL, may
not be accepted. A root URL such as `https://developer.workday.com` may be
entered, but adding it does not guarantee indexing or access to every page.
Do not copy restricted materials into a shared location unless authorized.
After sources are ready, test representative questions and citations in
**Try it**; provide permitted excerpts when a source cannot be accessed.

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
