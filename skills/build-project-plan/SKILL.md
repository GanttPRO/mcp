---
name: build-project-plan
description: Build a project plan in GanttPRO from a goal, brief or list of work, with stages, tasks, durations, milestones and dependencies. Use when the user wants to create a Gantt chart or a new project plan in GanttPRO.
---

# Build a project plan

1. Learn what the plan needs: the goal, the start date, the deadline if there is one, and the main stages. Ask only for what is missing and changes the plan.
2. Draft the plan in the chat: stages, tasks with durations, milestones and what depends on what. Wait for the user to approve it before you create anything.
3. Create the project with `create_project`, passing the start date. To add to an existing project, find it with `list_projects` and check `get_project_overview` for what the user may change there.
4. Create the rows with `create_tasks`, up to 50 in one call. Give each stage a `ref` and put its tasks under it with `parentRef`. Use `duration` for work and `type` `milestone` for key dates.
5. Link the tasks with `manage_dependencies`, using the ids returned for each `ref`. Link tasks to tasks, never to the project's top row.
6. To assign people, find them with `find_people` or `list_project_people`, then use `manage_assignments`. Do not invent people.
7. Check the result with `get_project_overview`. Tell the user the planned finish, and say so if it is later than their deadline.

If a call is refused, read the reason and tell the user what stands in the way. Do not delete or change existing tasks unless the user asks for it.
