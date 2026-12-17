# Capabilities and architecture

[简体中文](./WORKBENCH.md) · [Overview](../README.md) · [Research cases](./CASES.md)

SciForge supports research that needs repeated analysis, multiple contributors and reviewable results. It connects execution engines, scientific tools, project collaboration and evidence records so that one delivery can become a checkable input to the next task.

## Desktop, cloud and execution engines

| Layer | Responsibility |
| --- | --- |
| Desktop workbench | Local sessions, files, scientific previews, tool execution and human review. |
| Execution engines | Pi, Codex, Claude Code or DSH handle agent work through a shared adapter contract. |
| Cloud services | Projects, membership, assignments, delivery versions, human decisions and managed document spaces. |
| Feishu and mobile messaging | With messaging services configured, inspect status, receive notifications and respond to human requests. Feishu groups can query progress and assign work directly. |
| Domain extensions and resource connections | Integrate tools and authorized data through plugins, Skills, MCP and governed capabilities. |

This repository maintains the client and shared contracts; servers are deployed separately. Local execution and cloud project access are configured separately. The public source currently defaults to Codex and includes a separate Pi adapter. Each adapter declares its supported operations; support is not identical across engines.

## Cross-role research collaboration

A project defines its goals, roles, inputs and delivery requirements before contributors begin local work. Submissions retain their versions, and the project owner accepts them or requests revision. Revised results remain associated with the review that prompted them. Tasks are assigned to users, with execution ownership recorded by the cloud when a device claims the task, helping prevent duplicate execution.

Users, enrolled devices and local agents have distinct identities. Human requests bind to specific tasks and versions; ordinary chat replies do not become formal authorization. An AI coordinator can organize plans and progress, while researchers retain control over assignments, consequential approvals and acceptance. Subsequent work continues from recorded task state and materials.

The collaboration overview lists, per project, adoption progress, blocked tasks, work in progress and deliveries awaiting confirmation, along with the decisions waiting on the current user. The inbox lists the user's own decisions first, ordered by how many downstream modules each blocks and how long it has waited, and shows both. Project activity lives in the timeline with member and type filters. Stale or offline data is labelled as such rather than shown as zero.

Implementation: [Collaboration domain](../packages/domains/collaboration/README.md) · [Identity and access context](./contexts/identity-access/CONTEXT.md).

## Feishu group collaboration (in progress)

This feature is still being built. What follows is what is available so far.

Each Feishu group is bound to one project and to its owner's agent. Authorized members mention the bot in the group to check progress or assign work; in a private chat they first choose a project from the list. `/进展`, `/谁在做` and `/卡住了` read the current state from the linked repository's issues and pull requests, and a weekly report can be posted to the group.

Group reply drafts and issue drafts go to the owner's inbox and are sent only after the owner reviews and signs them on the desktop. In groups with meeting minutes enabled, the bot turns the Feishu minutes linked in the message into key points, decisions and to-dos, and attaches the original transcript. It reads only authorized documents and minutes linked in the current message and does not store meeting audio or video.

## Shared cloud documents

The embedded SiYuan editor can sit beside a conversation or dock on the left, at the bottom or in the main area. Managed mode uses the signed-in account's personal space and project memberships, with access enforced by the service. Custom SiYuan deployments are configured separately and retain their deployment-specific permissions.

Reading, searching, editing and commenting use the same cloud-note capability surface. Agent edits bind to the resource and version previously read; changed versions require a fresh read. Locked regions, write receipts and deletion confirmation help protect reviewed content and reconcile repeated requests. Single-document sharing supports controlled access and revocation through the corresponding service.

The editor's native AI rewrite and polish actions use SciForge's local Model Router. Provider keys are not sent to the shared SiYuan page or note server. Selected text is sent to the model provider configured by the user. This path requires an API-mode text model.

Implementation: [Cloud notes domain](../packages/domains/siyuan-content-space-provider/README.md).

## Scientific evidence and review

The session-level Evidence DAG and cross-session Project DAG organize sources, versioned artifacts, claims and reviews. Researchers can navigate from a claim to its material and source location. Review snapshots preserve the basis of an earlier judgment, while upstream changes identify results that need another check.

Evidence review operates on recorded materials and selected snapshots, examining missing sources, version changes and the support connecting analyses to conclusions. It raises findings through a read-only side chain for researchers to assess. Record completeness, file integrity and scientific validity remain distinct checks.

Implementation: [Evidence DAG](../packages/domains/evidence-dag/README.md) · [Project DAG](../packages/domains/project-dag/README.md) · [Research checkpoints](../packages/domains/research-checkpoints/README.md).

## Laboratory resources and extension

Domain packages own their UI and backend contracts. Plugins, Skills and MCP can integrate analysis programs, data retrieval and laboratory services. Calls use governed entry points with resource permissions and human approvals. Scientific previews provide shared context for sequences, molecules, omics, spectra and imaging.

Teams can adapt these interfaces to internal data systems, compute resources and business tools. Resource accounts, accessible data and connectors require configuration for the laboratory environment. Material collection and weekly reporting can reuse task and approval mechanisms; business-specific rules and on-site integration belong to the deployment.

Desktop application control currently has two integrations under evaluation; one will remain afterwards. The first uses DeepSeek Harness Computer Use on macOS 14 or later and Windows 11: the agent writes a program that observes and operates applications, and DeepSeek-V4.1-Flash-1214 (API model `deepseek-flash`) is trained for these tasks. Before each program runs, SciForge shows its description, the applications it will use and its full code for the user to confirm. Only confirmed applications receive access for the session, and grants are not kept across sessions. Programs run in the current workspace and can write only there. The second uses Cua Driver on macOS, whose side panel previews a window and clicks or types into a selected element, with every action confirmed.

Implementation: [Domain package architecture](./domain-package-architecture.zh-CN.md) · [Plugins](../plugins/README.md) · [Model access](./model-access-and-tracing.md).

## Workspace data boundary

The data boundary has three layers. The first keeps raw data in an owner-only vault outside the agent workspace, so the agent never sees a raw path it can read. The second checks every tool call against a data manifest before it runs; unlisted paths, paths outside the workspace, unknown objects and agent shell access are denied by default. The third identifies copies by content hash at egress: raw and restricted data never leave, and non-public derived data needs a recorded approval before reaching a strict sink.

Only enrolled workspaces are under the boundary. An enrolled workspace with a missing or invalid policy, or an unreadable enrollment registry, fails closed rather than open. The boundary does not redact content and does not replace service-side permissions.

## What to check when reviewing a claim

The [four studies in the technical report](./CASES.md) illustrate how the review question determines which records to inspect.

| Review question | Records to compare |
| --- | --- |
| A · Does the plotting fix preserve error bars? | Compare single-panel and multi-panel figures for the same input. Check public tests, held-out tests and rollback records separately. |
| B · Does the selected image location match the measurement? | Match the annotation to the local measurement record. Compare the confidence ranking with the structural deviation ranking. |
| C · Does the speedup include input validation? | Check the timing boundaries. Report prevalidated replay and per-call validation separately. |
| D · Why did two enrichment estimates differ? | Check the treatment of coverage near the boundary. Then check whether the summary weights spots or patients equally. |

## Versions and deployment

Public source, installers and report cases have separate versions. Cases document research and review in their recorded environments. Use release notes for installation and the case's pinned commit and dependencies for reproduction. The Pi adapter in this repository does not make Pi the default or imply that every installer contains identical capabilities.

Data protection depends on service permissions, device configuration and the execution environment together. Multiple accounts alone do not establish physical isolation or compliance certification. Verify authorization and egress policies in the actual deployment before connecting private data.
