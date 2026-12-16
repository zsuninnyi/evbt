# Plan

Build one site for a single language teacher: a public introduction, timeslot booking, then a student area for exercises. React and Node.js, both TypeScript, share one domain model. Persistence goes through repository interfaces. PostgreSQL is the production database.

Design references and exercise types are attached later. They change presentation and block renderers. They do not change routes, tables, or repositories.

## Product shape

One application, three audiences (visitor, student, teacher). Details of each flow are in [functionality.md](functionality.md).

```mermaid
flowchart LR
  visitor[Visitor] --> intro[Introduction]
  visitor --> book[Booking]
  student[Student] --> book
  student --> portal[EducationPortal]
  teacher[Teacher] --> admin[Admin]
  book --> reservations[(Reservations)]
  admin --> reservations
  admin --> students[(Students)]
  admin --> exercises[(Exercises)]
  portal --> exercises
  portal --> submissions[(Submissions)]
```

Public routes:

- `/` home
- `/teach` teaching
- `/about` biography and practical details
- `/contact` contact form
- `/book` open slots. Visitors enter name and email. A signed-in student sends only an optional note; name and email come from the account
- `/login` teacher and student sign-in

Student routes, after sign-in:

- `/portal` own lesson requests and assigned exercises, with a link to request a slot
- `/portal/exercises/:id` answer and submit
- `/portal/password` replace the temporary password

Teacher routes, after sign-in:

- `/admin` overview
- `/admin/availability` weekly rules and exceptions
- `/admin/reservations` week view. Each pending request can be approved, denied, or deleted. An approved lesson can be marked completed or deleted
- `/admin/messages` contact form messages
- `/admin/students` create and delete students
- `/admin/exercises` drafts, publish, assign
- `/admin/exercises/:id` edit one exercise and read submissions
- `/admin/password` change the teacher password

A student who still has a temporary password can only change it or sign out.

## Architecture

```mermaid
flowchart TB
  web[React_SPA]
  api[Fastify_API]
  services[Domain_services]
  ports[Repository_interfaces]
  pg[PostgreSQL_adapter]
  web --> api
  api --> services
  services --> ports
  pg --> ports
```

- The browser talks only to the HTTP API.
- Route handlers validate input, call a service, and map errors to status codes.
- Services depend on repository interfaces. They do not import a database driver.
- The process wires the PostgreSQL adapter at startup.
- The web app and the API share Zod schemas for every request and response that crosses the network.

In production the SPA and the API share one origin: `/` for the app, `/api` for Fastify. The session cookie stays first-party.

Locally, Postgres runs in Docker. The Vite dev server proxies `/api` to Fastify so the cookie works on the dev origin too.

## Data

Core tables:

- `users` — teacher and students, role, password hash, must-change-password flag
- `sessions` — hashed session token and expiry
- `teacher_settings` — timezone, lesson length, booking window
- `availability_rules` — weekday and local start/end minutes
- `availability_exceptions` — blocked ranges and extra openings
- `reservations` — requester name and email, optional student link, UTC start/end, status (`requested`, `confirmed`, `denied`, `completed`), nullable payment status. Delete removes the row
- `exercises` — title, description, draft or published, versioned JSON document
- `exercise_assignments` — one student, or every student
- `submissions` — answers JSON, status, nullable score and feedback
- `contact_messages` — name, email, message

Booking overlap is a database constraint on pending and approved reservations (`requested` and `confirmed`). A denied or deleted request does not hold the slot.

Exercise documents:

```ts
type ExerciseDocument = {
  schemaVersion: 1;
  blocks: Array<{ id: string; type: string; prompt: string; config: unknown }>;
};
```

The only block type in this build is `short_text`. Further types plug into the same document.

## Delivery order

1. **Foundation.** Monorepo, shared schemas, API health check, route shell, database schema, PostgreSQL adapter, repository interfaces, first teacher account seeded from the environment.
2. **Introduction.** Home, teaching, about, and contact. The contact form writes `contact_messages`. Neutral layout and placeholder copy.
3. **Booking.** Settings, weekly rules, exceptions, slot list, visitor request (name and email), student request (account identity, no name or email fields), admin approve, deny, and delete. Overlap rejected by the database. Students see their own requests.
4. **Accounts.** Teacher creates a student, temporary password, forced password change, cookie session, role guards.
5. **Exercises.** Draft, publish, assign, student renderer registry, save draft, submit. `short_text` proves the pipeline.
6. **Design pass.** When URLs and examples arrive, restyle the existing sections. No database change expected.

Technologies, the database interface, infrastructure, and the build sequence are in [implementation.md](implementation.md).
