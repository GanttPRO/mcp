---
name: project-status-report
description: Write a status report for a GanttPRO project from its live data. Use when the user asks how a project is going, what is late or at risk, or wants an update for stakeholders.
---

# Project status report

Use the GanttPRO tools. This skill only reads: do not change the project.

1. Find the project with `list_projects`. If several match the name, ask which one.
2. Call `get_project_overview` for dates, progress, task counts, overdue and unassigned work.
3. Call `find_bottlenecks` for overdue and blocked tasks, milestones at risk and overloaded people.
4. If the user wants the report by stage, call `get_project_outline` with `depth` 1.
5. When a list matters to the report and the answer is partial (`more` is not empty), make the call it gives.

Write the report in the user's language:

- **Summary:** one or two sentences: on track or not, and why.
- **Progress:** percent done, planned finish, stages that are finished or late.
- **Risks:** the few that matter most, each with the task name, its date and the person assigned.
- **Next steps:** what has to happen next and who does it.

Take every number and date from the tools. Say when the role of the signed-in person shows only part of the project. If something is not in the data, say so and do not guess.
