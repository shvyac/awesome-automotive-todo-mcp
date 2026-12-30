# Awesome Automotive ToDo MCP

**English** | [日本語](README.ja.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of GitHub resources for an automotive-development ToDo system: break a requirement tree into ToDos, assign owners and change milestones dynamically, run PDCA to revise rules and accumulate know-how, and operate it all through MCP (Model Context Protocol).

Maintained under the **shvtech** brand. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b). Categorization reflects search results and the maintainer's judgment.

## Contents

- [Concept](#concept)
- [1. Requirements Tree & Traceability](#1-requirements-tree--traceability)
- [2. ToDo & Project Management](#2-todo--project-management)
- [3. Schedules & Milestones](#3-schedules--milestones)
- [4. Dynamic Assignment & Workload Analysis](#4-dynamic-assignment--workload-analysis)
- [5. PDCA, Rule Revision & Know-how Accumulation](#5-pdca-rule-revision--know-how-accumulation)
- [6. MCP Servers](#6-mcp-servers)
- [7. Obsidian Integration](#7-obsidian-integration)
- [8. General ToDo & Task Management](#8-general-todo--task-management)
- [Related Awesome Lists](#related-awesome-lists)
- [Gaps](#gaps)
- [Contributing](#contributing)
- [License](#license)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## Concept

```
INPUT (requests, designs, drawings) ──▶ ToDo ──▶ OUTPUT (minutes, reports, data, drawings, specs)
                                         ▲ ▲
                       Rule / Guide / Know-how   Tools / Resources
                                  │
   PDCA (assignee → reviewer/chief → manager/leader) → Rule revision / Tool improvement
```

| Element | Description |
|---|---|
| Requirement tree | Decompose market requirements into a multi-level tree and manage it as a hierarchy diagram |
| ToDo | Defined by four elements: Input / Rule & know-how / Tools / Output |
| Dynamic operation | Change assignees and milestones as the situation changes |
| PDCA | Revise rules and improve tools from results, accumulated across all vehicle models |
| Knowledge delivery | From "knowledge you search for" (system = Passive, user = Active) to "knowledge that reaches you" (system = Active, user = Passive). Don't list everything; curate and deliver only what the current ToDo needs. Humans make the final call |
| MCP | An AI (e.g., Claude) reads, writes, and re-plans all of the above |

## 1. Requirements Tree & Traceability

- [doorstop](https://github.com/doorstop-dev/doorstop) ![](https://shvyac.github.io/b/doorstop-dev/doorstop.svg) - Manage requirements in Git with traceability.
- [TestLink](https://github.com/TestLinkOpenSourceTRMS/testlink-code) ![](https://shvyac.github.io/b/TestLinkOpenSourceTRMS/testlink-code.svg) - Test and requirements management system.

For managing very large requirement trees (whole vehicle, whole corporate systems), post-development updates (as-built sync, baselines), and AI/MCP operation, see the sibling list [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/shvyac/awesome-requirements-system-ai.svg).

## 2. ToDo & Project Management

- [OpenProject](https://github.com/opf/openproject) ![](https://shvyac.github.io/b/opf/openproject.svg) - A leading open-source PM tool. Parent/child tasks and Gantt. Built-in MCP server since 17.2 (Enterprise add-on, Professional plan and higher); 18.0 released in December 2026.
- [Kaneo](https://github.com/usekaneo/kaneo) ![](https://shvyac.github.io/b/usekaneo/kaneo.svg) - Board and Gantt, GitHub integration, time tracking, MCP support.
- [Plane](https://github.com/makeplane/plane) ![](https://shvyac.github.io/b/makeplane/plane.svg) - Open-source Jira / Linear alternative: work items, cycles (sprints), modules, pages and a timeline (Gantt) view. Self-hostable.
- [It's a Plan](https://github.com/croffasia/itsaplan) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/croffasia/itsaplan.svg) - Open-source (AGPL-3.0), self-hosted Linear / Plane alternative: issues, cycles, Gantt, initiatives and Docs, with AI agents working beside people and an MCP server (OAuth sign-in). Some features are in paid Team / Pro plans.
- [Planka](https://github.com/plankanban/planka) ![](https://shvyac.github.io/b/plankanban/planka.svg) - Self-hosted kanban.
- [Kanboard](https://github.com/kanboard/kanboard) ![](https://shvyac.github.io/b/kanboard/kanboard.svg) - Lightweight kanban.
- [Leantime](https://github.com/Leantime/leantime) ![](https://shvyac.github.io/b/Leantime/leantime.svg) - Goal-driven project management. The MCP server plugin (v3.18) exposes to-dos, wiki, goals and standups to AI assistants; imports from Jira and CSV.
- [Taiga](https://github.com/taigaio/taiga-back) ![](https://shvyac.github.io/b/taigaio/taiga-back.svg) - Agile (Scrum / Kanban).

## 3. Schedules & Milestones

- [OpenProject](https://github.com/opf/openproject) ![](https://shvyac.github.io/b/opf/openproject.svg) - Gantt with dependencies.
- [Kaneo](https://github.com/usekaneo/kaneo) ![](https://shvyac.github.io/b/usekaneo/kaneo.svg) - Lightweight Gantt view.

## 4. Dynamic Assignment & Workload Analysis

- [Paca](https://github.com/Paca-AI/paca) ![](https://shvyac.github.io/b/Paca-AI/paca.svg) - Humans and AI agents collaborate on the same board and sprints; Gantt view and refinement drafts by an analyst agent. MCP support.
- [scrumboy](https://github.com/markrai/scrumboy) ![](https://shvyac.github.io/b/markrai/scrumboy.svg) - Cross-project workload and flow analysis. MCP / agent automation.

## 5. PDCA, Rule Revision & Know-how Accumulation

- [atlas-mcp-server](https://github.com/cyanheads/atlas-mcp-server) ![](https://shvyac.github.io/b/cyanheads/atlas-mcp-server.svg) - Three-tier Projects / Tasks / Knowledge structure (Neo4j); close to ToDo plus know-how accumulation. No updates since July 2025.
- [storybloq](https://github.com/Storybloq/storybloq) ![](https://shvyac.github.io/b/Storybloq/storybloq.svg) - Keeps plans, handovers, and review evidence in the repo so work resumes across sessions. Records rulings (decisions), capabilities and a glossary.
- [Task Orchestrator](https://github.com/jpicklyk/task-orchestrator) ![](https://shvyac.github.io/b/jpicklyk/task-orchestrator.svg) - MCP server with persistent work items, dependency graphs, quality gates and actor attribution; schemas define what agents must produce before a step is accepted. 5.0 (December 2026) makes decisions, seats and run steps explicit and declared in config.

## 6. MCP Servers

- [Plane MCP Server](https://github.com/makeplane/plane-mcp-server) ![](https://shvyac.github.io/b/makeplane/plane-mcp-server.svg) - Official MCP server for Plane (work items, cycles, modules, projects; v0.3.7 adds dashboards, saved views and member management).
- [openproject-mcp-server (AndyEverything)](https://github.com/AndyEverything/openproject-mcp-server) ![](https://shvyac.github.io/b/AndyEverything/openproject-mcp-server.svg) - Integrates with OpenProject API v3.
- [openproject-mcp (kar-thik)](https://github.com/kar-thik/openproject-mcp) ![](https://shvyac.github.io/b/kar-thik/openproject-mcp.svg) - 89 tools (work packages, time tracking, reports, etc.). Per-user API keys for HTTP deployments (v0.5.1).
- [openproject-ce-mcp (jtauschl)](https://github.com/jtauschl/openproject-ce-mcp) ![](https://shvyac.github.io/b/jtauschl/openproject-ce-mcp.svg) - For OpenProject Community Edition.
- [op-mcp (LS-Instruments)](https://github.com/LS-Instruments/op-mcp) ![](https://shvyac.github.io/b/LS-Instruments/op-mcp.svg) - OpenProject API v3 MCP server (formerly openproject-mcp-server; the old links redirect). Work packages, attachments, versions, projects (copy from template) and wiki pages; available on PyPI and as a Claude Desktop extension.
- [todoist-mcp-server](https://github.com/abhiz123/todoist-mcp-server) ![](https://shvyac.github.io/b/abhiz123/todoist-mcp-server.svg) - Todoist integration. No updates since April 2025.
- [mcp-tasks (flesler)](https://github.com/flesler/mcp-tasks) ![](https://shvyac.github.io/b/flesler/mcp-tasks.svg) - Task management in Markdown / JSON / YAML.
- [mcp-github-project-manager (kunwarVivek)](https://github.com/kunwarVivek/mcp-github-project-manager) ![](https://shvyac.github.io/b/kunwarVivek/mcp-github-project-manager.svg) - MCP server that turns GitHub Projects into a PM layer: PRD-to-issues, milestones and sprints, requirements traceability, critical path and agent task check-out (v7.0.0).

## 7. Obsidian Integration

- [obsidian-tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) ![](https://shvyac.github.io/b/obsidian-tasks-group/obsidian-tasks.svg) - Task management plugin for Obsidian.
- [vault-cortex](https://github.com/aliasunder/vault-cortex) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/aliasunder/vault-cortex.svg) - Standalone Obsidian MCP server (local or remote, OAuth 2.1) with hybrid search, structured memory and task management, so an AI can read and update ToDos kept in a vault.

## 8. General ToDo & Task Management

- [Vikunja](https://github.com/go-vikunja/vikunja) ![](https://shvyac.github.io/b/go-vikunja/vikunja.svg) - ToDo-centric, REST API.
- [tududi](https://github.com/chrisvel/tududi) ![](https://shvyac.github.io/b/chrisvel/tududi.svg) - GTD-oriented task and project management. OAuth sign-in for MCP clients (v2.1.8).
- [Super Productivity](https://github.com/super-productivity/super-productivity) ![](https://shvyac.github.io/b/super-productivity/super-productivity.svg) - With timeboxing and time tracking; integrates with Jira / GitLab / GitHub / OpenProject / Azure DevOps.
- [Taskwarrior](https://github.com/GothenburgBitFactory/taskwarrior) ![](https://shvyac.github.io/b/GothenburgBitFactory/taskwarrior.svg) - Command-line task manager.

## Related Awesome Lists

- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/shvyac/awesome-requirements-system-ai.svg) - OSS for managing and updating hierarchical requirement trees (whole vehicle, corporate IT) with AI/MCP. (Sibling list)
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - Has "Task Management & To-do Lists" and "Software Development - Project Management" categories.
- [awesome-project-management (shahedbd)](https://github.com/shahedbd/awesome-project-management) ![](https://shvyac.github.io/b/shahedbd/awesome-project-management.svg) - General PM resources.
- [awesome-project-management (brianjking)](https://github.com/brianjking/awesome-project-management) ![](https://shvyac.github.io/b/brianjking/awesome-project-management.svg)
- [awesome-agile-essentials](https://github.com/SaadAAkash/awesome-agile-essentials) ![](https://shvyac.github.io/b/SaadAAkash/awesome-agile-essentials.svg) - Agile resources.

## Gaps

At the time of research, no repository was found that combines all of the following:

- [ ] Automatic milestone recalculation (reflecting dependencies, workload, and delays)
- [ ] Automatic assignment (considering skills, workload, and dependencies)
- [ ] Reflecting PDCA results into rules with version control (e.g., Rule 1.0 → 1.1 → 1.2)
- [ ] A cross-model results DB with search
- [ ] Automatic expansion of a requirement tree into ToDos
- [ ] Automatically delivering only the rules and know-how each ToDo needs, curated

## Contributing

Pull requests and issues are welcome. Added resources should meet at least one of:

- Deals with requirements, ToDos, schedules, assignment, PDCA, or know-how
- Supports MCP, or can be operated through MCP

## License

This work is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Credit: **shvtech**.

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
