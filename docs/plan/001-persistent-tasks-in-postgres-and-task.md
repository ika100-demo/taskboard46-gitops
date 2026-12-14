---
plan_id: 001-persistent-tasks-in-postgres-and-task
spec: 001-persistent-tasks-in-postgres-and-task
feature: Persistent tasks in Postgres and task board in the web UI
gitops_app: ika100-demo/taskboard46-gitops
status: draft
repos:
  - id: taskboard46-gitops
    shape: gitops-app
    summary: Postgres for the Task API, 2 API replicas in dev, API URL for the web UI
    acs: [AC-001.1, AC-001.2, AC-001.4, AC-001.6]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard46-api}
      - {replicas: 2, component: taskboard46-api, instance: dev}
      - {env: {TASKBOARD46_API_URL: 'http://taskboard46-api'}, component: taskboard46-web}
    depends_on: []
    done: false
  - id: taskboard46-api
    shape: service-python
    summary: Persistent tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.6]
    criteria:
      - "Given a reachable Postgres database named by `DATABASE_URL` that holds no tasks table, when the service starts, then it creates its schema itself, `GET /ready` answers 200 and `GET /tasks` answers 200 with `[]` (system AC-001.1) (replaces AC-001.4)"
      - "Given tasks were created through `POST /tasks`, when the service process is stopped and a new one is started on the same database, then `GET /tasks` answers 200 with every one of them with the same `id`, `title` and `due_date`, oldest first (system AC-001.1)"
      - "Given two service instances on the same database, when a task is created through `POST /tasks` of one of them, then `GET /tasks` of either instance includes it, and the list of both is the same, oldest first (system AC-001.2)"
      - "Given a `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2027-01-31\"}` was answered 201, when `GET /tasks` follows on any instance, then it holds a task with that `id`, `title` `\"Buy milk\"` and `due_date` `\"2027-01-31\"` (system AC-001.6)"
      - "Given the database cannot be reached, when a client sends `POST /tasks` or `GET /tasks`, then the response is 503 with JSON `{\"detail\": \"Task storage is unavailable. Please try again later.\"}` within 6 seconds, and no task is stored (system AC-001.3)"
      - "Given the database cannot be reached, when `GET /ready` is called, then it answers 503 while `GET /health` keeps answering 200 (system AC-001.3)"
      - "Given the database was unreachable and is reachable again, when `GET /ready`, `POST /tasks` and `GET /tasks` are called without restarting the service, then they answer 200, 201 and 200 (system AC-001.3)"
    arguments: |
      Connection settings come only from `DATABASE_URL` (the gitops entry injects it with `uses: [postgres]`); tests run against a real Postgres.
      The request, response and 422 formats of spec 001-create-and-list-in-memory-tasks stay unchanged.
      Oldest first means by a stored creation order (a sequence or creation timestamp plus sequence), not by `id`.
    depends_on: []
    done: false
  - id: taskboard46-web
    shape: web-nextjs
    summary: Task board start page with list and create form
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given `GET /tasks` of the Task API answers 200 with tasks, when a person opens the start page, then it lists every task in the order returned, each with its `title` and its `due_date` as `YYYY-MM-DD`, or the text `No due date` when `due_date` is `null` (system AC-001.4)"
      - "Given `GET /tasks` answers 200 with `[]`, when a person opens the start page, then it shows the text `No tasks yet` and no list (system AC-001.5)"
      - "Given the start page, when a person enters a title of 1 to 200 characters after trimming, optionally picks a due date in the date input, and submits, then the web UI sends `POST /tasks` with `title` and `due_date` (`YYYY-MM-DD` or `null`), and on 201 the new task appears in the list without a manual reload and the form is cleared (system AC-001.6)"
      - "Given the create form, when a person submits a title that is empty, only whitespace or longer than 200 characters after trimming, then the form shows `Title must be 1 to 200 characters` next to the title field, keeps the entered values and sends no `POST /tasks` (system AC-001.7)"
      - "Given `POST /tasks` answers 422 with a `detail` entry whose `loc` ends in `title`, when a person submits the form, then the form shows `Title must be 1 to 200 characters` next to the title field and keeps the entered values (system AC-001.7)"
      - "Given `GET /tasks` cannot be reached, takes longer than 5 seconds, or answers anything but 200 with a JSON array, when a person opens the start page, then it shows `Tasks could not be loaded. Please try again later.` (system AC-001.8)"
      - "Given `POST /tasks` cannot be reached, takes longer than 5 seconds, or answers anything but 201 or a 422 naming `title`, when a person submits the form, then it shows `The task could not be saved. Please try again.` and keeps the entered values (system AC-001.8)"
    arguments: |
      The Task API base URL comes from the environment variable `TASKBOARD46_API_URL` (in the cluster `http://taskboard46-api`); the Next.js server calls the API (server component and server action or route handler), the browser never calls it directly.
      Rendering is dynamic (no build-time caching of the task list).
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard46-api
    overlay: dev
    apply_after: taskboard46-api
    note: the API with Postgres storage can run on its own once the database and DATABASE_URL are in place (gitops entry first)
  - service: taskboard46-web
    overlay: dev
    apply_after: merge_of_all
    note: the board needs the persistent API behind TASKBOARD46_API_URL to show and keep tasks
---

## taskboard46-gitops — Postgres for the Task API, 2 API replicas in dev, API URL for the web UI

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.4, AC-001.6 · **Depends on:** []

The system has no database yet. This entry declares the new `postgres` database resource (A1: used by the Task API only), wires it into `taskboard46-api` with `uses`, which injects `DATABASE_URL` and the `PG*` variables, runs the API with 2 replicas in dev (the 2 instances of AC-001.2; dev is the only environment the components run in today, A8) and gives `taskboard46-web` the API's in-cluster address `http://taskboard46-api` as `TASKBOARD46_API_URL`, which the start page (AC-001.4) and the create form (AC-001.6) call. It lands before the component PRs merge, so the API's first Postgres build finds its database.

## taskboard46-api — Persistent tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.6 · **Depends on:** []

The API swaps its in-memory store for Postgres: tasks survive restarts and redeploys (AC-001.1) and every replica sees the same list (AC-001.2). It owns the outage behaviour of AC-001.3 (503 with `detail`, readiness not ready, recovery without restart) and the API half of AC-001.6 (a created task is returned by `GET /tasks`). Its spec supersedes AC-001.4 of `001-create-and-list-in-memory-tasks` ("a freshly started service returns `[]`") and drops the non-goal "durable storage" there, as the system spec's notes ask. The request and response formats and input rules stay as they are (non-goal). Tasks in memory at the switch are not carried over (A2).

## taskboard46-web — Task board start page with list and create form

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The web UI gets its first real page: the start page holds the task list and the create form (A4), talks only to the Task API (A1), shows due dates as stored (A5), checks the title rule before sending and maps the API's 422 on `title` to the same text (A6), and uses the exact texts of A7. It needs no `depends_on`: the contract below fixes the API it builds and tests against, and the current API already serves it.

One decomposition: two component repos plus the gitops entry. The database is reached by the API only, so the web UI changes nothing in storage, and no shared library is needed because the contract is two endpoints with three fields.

## Contract

The Task API (`taskboard46-api`) is JSON over HTTP; in the cluster the web UI reaches it at `http://taskboard46-api` (env `TASKBOARD46_API_URL`). The format is the one of the API's spec `001-create-and-list-in-memory-tasks`, unchanged; new is only the 503 answer and the readiness behaviour.

**Task object:** `{"id": string, "title": string, "due_date": string | null}`; `id` is opaque and unique, `title` is the trimmed title (1 to 200 characters), `due_date` is a calendar date `YYYY-MM-DD` or `null`.

| Call | Request | Answers |
|---|---|---|
| `POST /tasks` | JSON `{"title": string, "due_date": "YYYY-MM-DD" \| null}` (`due_date` optional; other fields ignored) | 201 with the created task object; 422 on invalid input (see Errors); 503 when the database cannot be reached |
| `GET /tasks` | none | 200 with a JSON array of every task object, oldest first (by stored creation order), `[]` when there are none; 503 when the database cannot be reached |
| `GET /ready` | none | 200 `{"status": "ready"}` when the database answers; 503 when it does not (Kubernetes readiness probe) |
| `GET /health` | none | 200 always while the process runs (liveness; never depends on the database) |

**503 body:** `{"detail": "Task storage is unavailable. Please try again later."}` (`detail` is a string here, unlike the 422 list). No task is stored when 503 is answered.

**Web UI side:** the Next.js server makes both calls; the browser talks only to the web UI. After a 201 the web UI shows the list including the new task (from the 201 body or a fresh `GET /tasks`) without a manual reload. Events: none.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard46-api
    consumers: [taskboard46-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard46-api
    consumers: [taskboard46-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard46-api
    consumers: [taskboard46-web]
```

Lengths count after trimming surrounding whitespace: a title of only whitespace violates `title-min`. `due_date` must be a calendar date `YYYY-MM-DD` (422 naming `due_date` otherwise); the web UI sends it only from the browser's date input, so it checks no format of its own.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard46-web: fixed}
```

The web UI shows the spec's fixed texts (A7): a 422 whose `detail` entry has a `loc` ending in `title` shows `Title must be 1 to 200 characters` at the title field. Every other answer the contract does not list for the call (a 422 naming another field, 503, any other 4xx or 5xx, a body that is not the expected JSON, no connection, a timeout) is treated as failure: on `POST /tasks` the form shows `The task could not be saved. Please try again.` and keeps the entered values; on `GET /tasks` the start page shows `Tasks could not be loaded. Please try again later.`. The web UI logs the status and the call, never the task title.

### Timeouts

- Web UI to `GET /tasks`: 5 seconds, no retry; a timeout or a refused connection (for example both API replicas not ready, so the Service has no endpoints) shows `Tasks could not be loaded. Please try again later.`.
- Web UI to `POST /tasks`: 5 seconds, no retry (a retry could create the task twice); a timeout shows `The task could not be saved. Please try again.` and keeps the values.
- API to Postgres: connect timeout 3 seconds, statement timeout 3 seconds; a failed or timed-out database call answers 503 within 6 seconds. Connections are taken from a pool that reconnects by itself, so the API recovers without a restart once the database is back.
- `GET /ready`: checks the database with a 1 second timeout and answers 503 when it fails; `GET /health` never touches the database, so an outage takes the pods out of the Service but never restarts them.

## gitops-app PR

The gitops entry (`/system:ship` applies it before the component PRs merge): `resource postgres --type database`, `uses: [postgres]` on `taskboard46-api`, `replicas: 2` for `taskboard46-api` in dev, `TASKBOARD46_API_URL: http://taskboard46-api` on `taskboard46-web`; then `devbox run render`. The CloudNativePG operator is cluster-level (`operators/root.yaml`); on the local cluster `/system:ship` applies it once, elsewhere a person does.

Pins: `taskboard46-api` in dev after its own PR merges; `taskboard46-web` in dev after all merge. Libraries: none.

After Argo reconciles dev, verify: the Postgres cluster is healthy and its Secret exists; 2 `taskboard46-api` pods are ready (`/ready` 200) with `DATABASE_URL` set; `POST /tasks` then `GET /tasks` through `taskboard46-api.taskboard46-dev.localhost` returns the task, and still does after a rollout restart of the API; `taskboard46-web.taskboard46-dev.localhost` lists it and creates a new one.
