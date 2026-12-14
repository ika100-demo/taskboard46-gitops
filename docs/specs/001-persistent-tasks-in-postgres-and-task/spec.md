---
spec_id: 001-persistent-tasks-in-postgres-and-task
title: Persistent tasks in Postgres and task board in the web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres and task board in the web UI

## Problem

The Task API of taskboard46 keeps its tasks in memory: every restart or redeploy of the API loses all tasks, and two API instances would each see different tasks. The web UI exists but shows nothing yet, so people can reach tasks only by calling the API by hand. Now that the API can create and list tasks, keeping them in a database and giving people a page to see and create them turns the system into something usable.

## Stories

As a person using taskboard46, I want the tasks I created to still be there after the system restarts or is redeployed, so that I can rely on it to remember my work.
**Repos:** taskboard46-gitops, taskboard46-api

As a person using taskboard46, I want to open the web UI and see all tasks with their due dates, so that I know what needs doing without calling the API.
**Repos:** taskboard46-web, taskboard46-api

As a person using taskboard46, I want to create a task with a title and an optional due date in the web UI, so that I can record work without a command-line tool.
**Repos:** taskboard46-web, taskboard46-api

## Acceptance criteria

- **AC-001.1** Given tasks were created through `POST /tasks` of the Task API, when every API instance is restarted or replaced by a redeploy, then `GET /tasks` still returns every one of them with the same `id`, `title` and `due_date`, oldest first.
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through one request, then every following `GET /tasks`, whichever instance answers it, includes that task.
- **AC-001.3** Given the database cannot be reached, when a client sends `POST /tasks` or `GET /tasks`, then the response is 503 with a JSON body holding a `detail` message, no task is created, and the API's readiness check reports not ready until the database is reachable again; afterwards both requests work again without a restart.
- **AC-001.4** Given tasks exist, when a person opens the start page of the web UI, then it lists every task, oldest first, showing its title and its due date as `YYYY-MM-DD`, or the text `No due date` when it has none.
- **AC-001.5** Given no tasks exist, when a person opens the start page of the web UI, then it shows the text `No tasks yet` instead of a list.
- **AC-001.6** Given the start page of the web UI, when a person enters a title of 1 to 200 characters and, optionally, picks a due date and submits the form, then the new task appears in the list without reloading the page by hand, the form is cleared, and `GET /tasks` of the Task API returns the task with the same title and due date.
- **AC-001.7** Given the create form, when a person submits a title that is empty, only whitespace or longer than 200 characters, then the form shows `Title must be 1 to 200 characters` next to the title field, keeps the entered values, and no task is created.
- **AC-001.8** Given the Task API cannot be reached or answers with an error, when a person opens the start page, then it shows `Tasks could not be loaded. Please try again later.`; and when a person submits the create form, then it shows `The task could not be saved. Please try again.` and keeps the entered values.

## Non-goals

- Editing, completing or deleting tasks, in the API or in the web UI.
- Filtering, sorting options, search or paging of the list.
- Users, ownership, sign-in or authentication: anyone who can reach the web UI or the API may see and create all tasks (as decided for the Task API's first spec).
- Live updates: tasks created elsewhere appear when the page is loaded again.
- Database backups and restore.
- Changing the Task API's request and response format or its input rules.

## Assumptions

- **A1** The system gets one new Postgres database resource, used by the Task API only; the web UI reads and writes tasks through the Task API, never the database directly (other option: the web UI reads the database too; affects AC-001.1, AC-001.2, AC-001.6).
- **A2** Tasks held in memory by the running API at the switch are not carried over; they would be lost on the next restart anyway, and the database starts empty (other option: export and import them once; affects AC-001.1).
- **A3** A database outage answers 503 with a `detail` message and makes the API report not ready, and the API recovers by itself once the database is back (other option: 500, or the API stays live but ready; affects AC-001.3).
- **A4** The web UI is one page, the start page, holding both the list and the create form (other option: a separate "new task" page; affects AC-001.4 to AC-001.8).
- **A5** Due dates are shown as stored, `YYYY-MM-DD`, and picked with the browser's date input; tasks without a due date show `No due date` (other option: a localized date format; affects AC-001.4, AC-001.6).
- **A6** The web UI checks the title rule (1 to 200 characters after trimming) before sending and shows the API's own rejection the same way, so the two never disagree (other option: rely on the API's answer only; affects AC-001.7).
- **A7** The wording of the UI texts is `No tasks yet`, `No due date`, `Title must be 1 to 200 characters`, `Tasks could not be loaded. Please try again later.` and `The task could not be saved. Please try again.` (other option: other wording; affects AC-001.4, AC-001.5, AC-001.7, AC-001.8).
- **A8** The feature runs wherever the components run (today dev only); `environments:` is left open so later promotion is not refused (other option: limit to dev; affects all criteria).

## Notes for the architect

- AC-001.1 and AC-001.2 change criterion AC-001.4 ("a freshly started service with no tasks created returns `[]`") and the non-goal "durable storage" of the Task API's spec `001-create-and-list-in-memory-tasks` in the taskboard46-api repo; the API's component spec derived from this plan should supersede AC-001.4 there.
- The Task API's existing contract (`POST /tasks`, `GET /tasks`, fields `id`, `title`, `due_date`, 422 naming the field) stays as it is; the web UI builds on it.

## Open questions


<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-14 created
- 2026-12-14 priority P1 proposed: P1: normal bug or feature
- 2026-12-14 approved
- 2026-12-14 building
- 2026-12-14 done
