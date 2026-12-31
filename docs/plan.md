# Plan

Build one site for a single language teacher, **Az ÉN angolom**: a public landing page, timeslot booking with cancel and reschedule, then a student area for animated exercises. React and Node.js, both TypeScript, share one domain model. Persistence goes through repository interfaces. PostgreSQL is the production database.

Behavior and layout come from the notes in `docs/sample` and from [functionality.md](functionality.md). The sites named in those notes are visual references.

## Product shape

One application, three audiences (visitor, student, teacher). Details of each flow are in [functionality.md](functionality.md).

```mermaid
flowchart LR
  visitor[Visitor] --> intro[Landing]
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

- `/` landing for Az ÉN angolom. Dark gradient hero, buttons **Időpont** and **Tanulói oldal**, three info boxes, the introduction “Mit nyújt neked az ÉN Angolom?”, a description of the interactive exercises, and the free first conversation. **online angol** in the header jumps to that conversation section
- `/contact` contact form
- `/book` three sections: **Foglalás**, **Lemondás, módosítás**, **Hogyan működik?**. Open times only, as chips on a Budapest week grid. Visitors enter name and email. A signed-in student sends only an optional note
- `/login` teacher and student sign-in

Student routes, after sign-in:

- `/portal` own lesson requests and assigned exercises, with a link to request a slot
- `/portal/exercises/:id` explanation, animated speak-the-line blocks, written tasks, then submit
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
- Booking and the student portal are feature flags. Visible copy goes through translation catalogs, Hungarian first.

In production the SPA and the API share one origin: `/` for the app, `/api` for Fastify. The session cookie stays first-party.

Locally, Postgres runs in Docker. The Vite dev server proxies `/api` to Fastify so the cookie works on the dev origin too.

## Data

Core tables:

- `users` — teacher and students, role, password hash, must-change-password flag
- `sessions` — hashed session token and expiry
- `teacher_settings` — timezone, lesson length, booking window
- `availability_rules` — weekday and local start/end minutes
- `availability_exceptions` — blocked ranges and extra openings
- `reservations` — requester name and email, optional student link, kind (`lesson` or `intro`), UTC start/end, status (`requested`, `confirmed`, `denied`, `cancelled`, `completed`), visitor manage-token hash, nullable payment status. Delete removes the row
- `exercises` — title, description, draft or published, versioned JSON document
- `exercise_assignments` — one student, or every student
- `submissions` — answers JSON, recording media keys, status, nullable score and feedback
- `contact_messages` — name, email, message

Booking overlap is a database constraint on pending and approved reservations (`requested` and `confirmed`). A denied, cancelled, or deleted request does not hold the slot. A reschedule writes the new time and returns the row to `requested`.

Exercise documents:

```ts
type ExerciseDocument = {
  schemaVersion: 1;
  blocks: Array<{ id: string; type: string; prompt: string; config: unknown }>;
};
```

Block types in this build are `explanation`, `speak_line`, and `short_text`. Further practice tasks plug into the same document. Model audio and student recordings go through a `MediaStore`, not into Postgres.

## Delivery order

1. **Foundation.** Monorepo, shared schemas, API health check, route shell, database schema, PostgreSQL adapter, repository interfaces, first teacher account seeded from the environment.
2. **Landing.** The Az ÉN angolom page from the first sample note, plus the contact form. Hero sentence stays a placeholder.
3. **Booking.** Settings, weekly rules, exceptions, the week grid of open slots, visitor and student requests, cancel and reschedule, emails to both people, admin approve, deny, and delete. Overlap rejected by the database.
4. **Accounts.** Teacher creates a student, temporary password, forced password change, cookie session, role guards.
5. **Exercises.** Draft, publish, assign, then `explanation`, `speak_line` (hover bubble, click-to-speak, microphone recording), and `short_text`. Draft save and submit. Teacher can play recordings.
6. **Copy pass.** Replace the hero placeholder when the center line is chosen. No database change expected.

Screen layout, type, and color are in [design.md](design.md).

## Visual references

- Landing mood: [onlineangoltanar.hu](https://www.onlineangoltanar.hu/)
- Booking grid: [angolora-foglalas](https://www.onlineangoltanar.hu/angolora-foglalas/)
- Animated lines: [animatedspanishbook.com/sample-page](https://animatedspanishbook.com/sample-page)
- Practice tasks after the explanation: [interaktiv-angol-gyakorlok](https://www.onlineangoltanar.hu/interaktiv-angol-gyakorlok/)

Technologies, the database interface, infrastructure, and the build sequence are in [implementation.md](implementation.md).
