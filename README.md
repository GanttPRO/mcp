<img src="https://cdn.ganttpro.com/statics/media/favicon/android-chrome-512x512.png" width="96" height="96" alt="GanttPRO logo">

# GanttPRO MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ganttpro-mcp-f267cfaf/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ganttpro-mcp-f267cfaf)


The official [Model Context Protocol](https://modelcontextprotocol.io) server of [GanttPRO](https://ganttpro.com), the online Gantt chart software for project planning. Connect it to your AI assistant to ask about live project data and to change your plans from the same conversation.

<img src="https://raw.githubusercontent.com/GanttPRO/mcp/main/images/ganttpro-mcp.gif" width="796" alt="An AI assistant connects to GanttPRO and finds late tasks on the Gantt chart">

- **Server URL:** `https://mcp.ganttpro.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth, with your GanttPRO account. No API key.
- **Plans:** all GanttPRO plans, including the free trial
- **MCP Registry:** `com.ganttpro/mcp`

The server is hosted by GanttPRO: there is nothing to install. This repository holds its public description, not the source code.

## Connect

| Assistant | How |
|---|---|
| Claude | Open [GanttPRO in the Claude directory](https://claude.ai/directory/ganttpro) and connect it |
| ChatGPT | Open [GanttPRO in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6afb2ed0a58c8191a2c28fae1a36ff52) and install it |
| Gemini, Microsoft Copilot, Cursor and other MCP clients | Add a custom connector (MCP server) with the server URL above |

Then sign in to GanttPRO, choose your team and approve access.

<img src="https://raw.githubusercontent.com/GanttPRO/mcp/main/images/sign-in.png" width="560" alt="Connecting Claude to GanttPRO: choose a team and approve access">

For clients configured with a JSON file, such as Cursor:

```json
{
  "mcpServers": {
    "ganttpro": {
      "url": "https://mcp.ganttpro.com/mcp"
    }
  }
}
```

In a company workspace, an administrator may need to add or allow the connector first.

### Claude Code plugin

This repository is also a Claude Code plugin. It connects the server and adds two skills:

- `project-status-report` writes a status report from live project data. It only reads.
- `build-project-plan` turns a goal or brief into a plan with stages, tasks, milestones and dependencies. It shows you the plan before creating it.

The plugin runs no code on your computer. It connects only to `https://mcp.ganttpro.com/mcp`, where you sign in with your GanttPRO account.

### Gemini CLI

```bash
gemini extensions install https://github.com/GanttPRO/mcp
```

The extension connects the same server and adds the same two skills.

## Things to ask

<img src="https://raw.githubusercontent.com/GanttPRO/mcp/main/images/ask-in-chat.png" width="560" alt="A task added to a GanttPRO project from an AI chat">

- Are we on track for the product launch? What is overdue?
- What is assigned to Anna this week?
- Draft a status report for stakeholders based on this week's progress.
- Add a go-to-market review before launch and assign it to Steven.
- Move the beta testing deadline to next Friday.

## Access and safety

<img src="https://raw.githubusercontent.com/GanttPRO/mcp/main/images/permissions.png" width="49%" alt="The assistant explains what your role allows in a project"> <img src="https://raw.githubusercontent.com/GanttPRO/mcp/main/images/history.png" width="49%" alt="Changes in the project History can be undone">

- The assistant signs in as you and follows your role and permissions. It cannot see or change what you cannot.
- Changes are saved in the project's History and can be undone there. Comments are posted under your name.
- A person with the right permissions in your team can turn off changes for all assistants in **Settings → MCP**.
- GanttPRO MCP keeps no separate copy of your project data. Your AI client handles your conversations under its own policies.
- To disconnect, remove the GanttPRO connector in your assistant.

## Tools

### Projects (read only)

| Tool | What it does |
|---|---|
| `list_projects` | List every project you can open, most recently changed first. |
| `get_project_overview` | Dates, progress, task counts by status, overdue and unassigned work, stages and assignees of one project. |
| `get_project_outline` | The structure of a plan as a tree: stages and phases with dates, progress and task counts. |
| `get_project_calendar` | Working days, working hours and holidays of a project. |
| `find_bottlenecks` | Risks in a project: overdue and blocked work, milestones in danger. |
| `get_my_access` | Your role in a project and what you may change there. |
| `get_mcp_settings` | What your team allows AI assistants to do. |

### Tasks (read only)

| Tool | What it does |
|---|---|
| `search_tasks` | List tasks of a project by status, assignee, dates, overdue or words. |
| `find_tasks` | Find tasks by keywords across all your projects. |
| `resolve_task` | Turn a task name into a task id. |
| `get_task` | One task in full. |
| `aggregate_tasks` | Count and split tasks by status, priority, assignee, type or a custom field, with totals. |
| `list_task_comments` | Comments of a task, newest first. |
| `search` | Search projects and tasks by words. |
| `fetch` | Read a project or a task as text. |

### People and workload (read only)

| Tool | What it does |
|---|---|
| `find_people` | Find people and resources by name or email. |
| `list_assigned_tasks` | Open tasks of one person across projects. |
| `list_project_people` | Who is on a project, their role and how much open work they have. |
| `get_resource_workload` | Workload of one person over a period. |
| `get_team_workload_summary` | Assigned hours, capacity and free hours of everyone on a project. |
| `get_overload_periods` | Periods when people have more work than working hours. |
| `get_task_workload_breakdown` | How the hours of a task fall on each person and day. |
| `get_resource_calendars` | Working hours, vacations and days off of people. |

### Custom fields and colors (read only)

| Tool | What it does |
|---|---|
| `list_custom_fields` | Custom fields of a project and their options. |
| `get_custom_field_values` | Custom field values of tasks, with filters and totals. |
| `find_custom_fields` | Custom fields of the whole team, to avoid duplicates. |
| `list_colors` | Colors available for tasks and resources. |

### Changes

| Tool | What it does |
|---|---|
| `create_project` | Create a project. |
| `update_project` | Change the name or description of a project. |
| `create_tasks` | Create up to 50 tasks or milestones at once. |
| `update_tasks` | Change up to 50 tasks at once: dates, status, priority, progress, custom fields and more. |
| `delete_tasks` | Delete tasks of a project. |
| `manage_dependencies` | Add, change and remove links between tasks. |
| `manage_assignments` | Assign people and resources to tasks, with an optional preview. |
| `add_resources` | Add virtual resources, such as a crew or equipment, to a project. |
| `add_custom_fields` | Add custom fields to a project. |
| `add_comment` | Comment on a task under your name. |
| `edit_comment` | Edit your own comment. |

## Links

- [GanttPRO MCP](https://ganttpro.com/mcp/)
- [Video: how GanttPRO MCP works](https://www.youtube.com/watch?v=KGtiVEwCCNA)
- [Help Center](https://help.ganttpro.com/)
- [Security](https://ganttpro.com/security/)
- [Privacy Policy](https://ganttpro.com/privacy-policy/)
- [Terms of Use](https://ganttpro.com/terms-of-use/)
- Support: [support@ganttpro.com](mailto:support@ganttpro.com)

## License

The files in this repository are available under the [MIT License](LICENSE). The license does not cover the GanttPRO service, name and logo. Use of the service is subject to the [Terms of Use](https://ganttpro.com/terms-of-use/).
