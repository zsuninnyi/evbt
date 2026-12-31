# Implementation plan

How to build the portal described in [plan.md](plan.md) and [functionality.md](functionality.md).

## Technologies

Monorepo, pnpm workspaces, Node.js 20 or newer.

| Piece | Choice |
| --- | --- |
| Web | React 19, TypeScript, Vite, React Router |
| Server state | TanStack Query |
| Validation | Zod schemas shared by web and API |
| Copy | i18next and react-i18next. Hungarian ships first. Other languages are added as catalogs |
| Feature flags | Environment flags for booking and the student portal, read by the API and the web app |
| Styling | Tailwind. Landing tokens follow the sample: dark purple-gray gradient, centered hero, three cards. Booking is a week of time chips |
| API | Node.js, TypeScript, Fastify |
| Passwords | Argon2id |
| Session | HTTP-only cookie, `SameSite=Lax`, token stored only as a hash |
| Data access | Drizzle ORM behind repository interfaces |
| Database | PostgreSQL 16 |

### Repository layout

```text
evbt/
  apps/web/             React application
  apps/api/             Fastify application and domain services
  packages/shared/      Zod schemas, DTOs, slot generation, repository interfaces, feature-flag types
  packages/i18n/        Message catalogs and the i18next setup
  packages/db/          Drizzle schema, SQL migration, PostgreSQL adapter
  docker-compose.yml    Local PostgreSQL
  docs/                 Functionality, plan, implementation
```

`apps/api` composes the adapter at startup. Domain services import interfaces from `packages/shared` and never import Drizzle or a driver.

## Feature flags

Booking and the student portal can be switched off without removing the code. The flags live in the environment and are the same on the API and the web app.

| Flag | Default | When off |
| --- | --- | --- |
| `FEATURE_BOOKING` | `true` | Hide **Időpont**, `/book`, and the free-conversation booking link. Booking, cancel, reschedule, availability, and reservation admin routes return `404`. |
| `FEATURE_STUDENT_PORTAL` | `true` | Hide **Tanulói oldal** and `/portal`. Student login, student creation, exercises, assignments, and submissions return `404`. Teacher login and the rest of admin stay available. |

The two flags are independent. Booking can ship while the portal stays off. The portal can ship while booking stays off; the portal then omits lesson requests and the link to `/book`.

`GET /api/config` is public and returns the active flags and the default locale. The web app loads that once at startup, then hides routes and navigation from the result. A hidden page redirects to `/`. The API still checks the same flags on every matching route, so a closed feature cannot be reached by calling the URL directly.

Teacher admin follows the flags: availability and reservations appear only when booking is on; students, exercises, and submissions appear only when the student portal is on. Contact messages stay available either way.

## Translations

Visible copy is not written into components. Each string has a key in `packages/i18n`. The first catalog is Hungarian, matching the current pages. A later language is a second catalog with the same keys.

- `i18next` holds the catalogs. `react-i18next` reads them in the web app.
- The default locale is `hu`. `DEFAULT_LOCALE` can change that. The first build does not need a language switcher.
- Dates and times still use `Europe/Budapest`. The translation layer formats the labels around those times.
- API errors stay machine codes plus a stable message key. The web app translates the key. Emails use the same keys, starting with the Hungarian catalog.
- Exercise content written by the teacher stays in the language the teacher entered. Only the surrounding UI chrome is translated.

Add a language by adding a catalog and, later, a switcher. Do not fork pages per language.

```mermaid
flowchart TB
  browser[Browser]
  caddy[Caddy_HTTPS]
  web[Static_React_build]
  api[Fastify_API]
  pg[(PostgreSQL)]
  browser --> caddy
  caddy --> web
  caddy --> api
  api --> pg
```

## Database proposals

One adapter ships: PostgreSQL. The application talks to repositories, so another engine can be added without rewriting services.

### PostgreSQL — production

Students, reservations, and assignments need relations and constraints. Exercise documents fit in `jsonb`. A range exclusion constraint stops two active bookings on the same time even under concurrent requests. One small instance is enough for a single teacher.

The constraint uses `btree_gist`:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE reservations
  ADD CONSTRAINT reservations_no_overlap
  EXCLUDE USING gist (
    tstzrange(starts_at, ends_at, '[)') WITH &&
  )
  WHERE (status IN ('requested', 'confirmed'));
```

An insert that loses the race raises exclusion violation `23P01`. The API turns that into a conflict response.

### SQLite — local alternative, not in this build

The same SQL shape can run on SQLite through a second Drizzle adapter and the same interfaces. Concurrent booking writes are weaker, so it is not the production target. Use it later only for a zero-server demo.

### Document database — not the primary store

Exercise JSON fits a document store. Slot conflicts, one student per email, and submissions that belong to an assignment would then live in application code. The repository interface could still wrap it. Do not start there.

## Repository interface

Services may call only these ports. The PostgreSQL adapter in `packages/db` implements them.

```ts
interface ReservationRepository {
  listSlots(range: TimeRange): Promise<TimeSlot[]>;
  create(input: CreateReservation): Promise<Reservation>;
  updateStatus(id: string, status: ReservationStatus): Promise<Reservation>;
  reschedule(id: string, startsAt: Date): Promise<Reservation>;
  delete(id: string): Promise<void>;
  listForStudent(studentId: string): Promise<Reservation[]>;
  listInRange(range: TimeRange): Promise<Reservation[]>;
  findByManageToken(tokenHash: string): Promise<Reservation | null>;
}

interface ExerciseRepository {
  save(exercise: Exercise): Promise<Exercise>;
  publish(id: string): Promise<Exercise>;
  listAssigned(studentId: string): Promise<AssignedExercise[]>;
  listAll(): Promise<Exercise[]>;
}

interface SubmissionRepository {
  saveDraft(input: SaveSubmission): Promise<Submission>;
  submit(id: string): Promise<Submission>;
  listForExercise(exerciseId: string): Promise<Submission[]>;
}

interface MediaStore {
  put(input: { key: string; body: Uint8Array; contentType: string }): Promise<void>;
  get(key: string): Promise<{ body: Uint8Array; contentType: string } | null>;
  delete(key: string): Promise<void>;
}

interface Notifier {
  send(input: { to: string; subject: string; text: string }): Promise<void>;
}

interface StudentRepository {
  create(input: CreateStudent): Promise<Student>;
  delete(id: string): Promise<void>;
  list(): Promise<Student[]>;
  linkReservationsByEmail(studentId: string, email: string): Promise<void>;
}

interface AvailabilityRepository {
  listRules(): Promise<AvailabilityRule[]>;
  addRule(input: AvailabilityRuleInput): Promise<AvailabilityRule>;
  deleteRule(id: string): Promise<void>;
  listExceptions(): Promise<AvailabilityException[]>;
  addException(input: AvailabilityExceptionInput): Promise<AvailabilityException>;
  deleteException(id: string): Promise<void>;
}

interface SessionRepository {
  create(input: CreateSession): Promise<void>;
  find(tokenHash: string): Promise<Session | null>;
  delete(tokenHash: string): Promise<void>;
  deleteForUser(userId: string): Promise<void>;
}

interface MessageRepository {
  create(input: ContactMessageInput): Promise<ContactMessage>;
  list(): Promise<ContactMessage[]>;
}

interface TeacherSettingsRepository {
  get(): Promise<TeacherSettings>;
  update(input: TeacherSettings): Promise<TeacherSettings>;
}

interface UserRepository {
  findByEmail(email: string): Promise<User | null>;
  findById(id: string): Promise<User | null>;
  create(input: CreateUser): Promise<User>;
  setPassword(id: string, passwordHash: string, mustChangePassword: boolean): Promise<void>;
}
```

`listSlots` loads settings, rules, exceptions, and active reservations, then runs a pure function in `packages/shared`. That function:

- walks each local day in the booking window
- applies the weekly rule for that weekday
- subtracts blocked exceptions and adds extra openings
- slices the result into lesson-length slots
- drops slots that overlap a `requested` or `confirmed` reservation, or that have already ended. `denied` and `cancelled` reservations leave the slot open

## API

| Method | Path | Who |
| --- | --- | --- |
| `GET` | `/api/health` | anyone |
| `GET` | `/api/config` | anyone |
| `POST` | `/api/contact` | anyone |
| `GET` | `/api/booking/slots` | anyone |
| `POST` | `/api/booking/reservations` | visitor, or a signed-in student |
| `GET` | `/api/booking/reservations/:id` | student session, or visitor manage token |
| `POST` | `/api/booking/reservations/:id/cancel` | student session, or visitor manage token |
| `POST` | `/api/booking/reservations/:id/reschedule` | student session, or visitor manage token |
| `POST` | `/api/auth/login` | anyone |
| `POST` | `/api/auth/logout` | signed in |
| `GET` | `/api/auth/me` | signed in |
| `POST` | `/api/auth/change-password` | signed in |
| `GET` | `/api/portal/reservations` | student |
| `GET` | `/api/portal/exercises` | student |
| `GET` | `/api/portal/exercises/:id` | student |
| `PUT` | `/api/portal/submissions` | student |
| `POST` | `/api/portal/submissions/:id/submit` | student |
| `POST` | `/api/portal/submissions/:id/recordings` | student |
| `GET` | `/api/media/:key` | student who owns it, or the teacher |
| `GET` / `PUT` | `/api/admin/settings` | teacher |
| `GET` / `POST` / `DELETE` | `/api/admin/availability/rules` | teacher |
| `GET` / `POST` / `DELETE` | `/api/admin/availability/exceptions` | teacher |
| `GET` | `/api/admin/reservations` | teacher |
| `POST` | `/api/admin/reservations/:id/approve` | teacher |
| `POST` | `/api/admin/reservations/:id/deny` | teacher |
| `DELETE` | `/api/admin/reservations/:id` | teacher |
| `POST` | `/api/admin/reservations/:id/complete` | teacher |
| `GET` | `/api/admin/messages` | teacher |
| `GET` / `POST` | `/api/admin/students` | teacher |
| `DELETE` | `/api/admin/students/:id` | teacher |
| `GET` / `POST` | `/api/admin/exercises` | teacher |
| `GET` / `PUT` | `/api/admin/exercises/:id` | teacher |
| `POST` | `/api/admin/exercises/:id/publish` | teacher |
| `POST` | `/api/admin/exercises/:id/assignments` | teacher |
| `GET` | `/api/admin/exercises/:id/submissions` | teacher |

`POST /api/booking/reservations` accepts two bodies. A visitor sends name, email, optional note, `startsAt`, and `kind` (`lesson` or `intro`). A student session sends optional note, `startsAt`, and `kind`; the API copies name and email from the account and sets `student_id`. The new row is always `requested`. A visitor row also stores a hashed manage token; the raw token goes only into the email link.

Cancel sets `cancelled` on a `requested` or `confirmed` row. Reschedule changes `starts_at` and `ends_at` and sets the status back to `requested`. Both free the old time. Approve and deny apply only to a `requested` row. Approve sets `confirmed`. Deny sets `denied`. Delete removes the row. Complete applies to a `confirmed` lesson and sets `completed`.

Each of request, cancel, reschedule, approve, and deny calls `Notifier` twice: once to the booker, once to `ADMIN_EMAIL`. The visitor message includes the manage link.

Login failures use one message for unknown email and wrong password. A student with `mustChangePassword` may call only `/api/auth/me`, `/api/auth/change-password`, and `/api/auth/logout`.

Booking routes answer only when `FEATURE_BOOKING` is on. Portal, student, exercise, and submission routes answer only when `FEATURE_STUDENT_PORTAL` is on. A closed route returns `404`. `GET /api/config` returns `{ "features": { "booking": true, "studentPortal": true }, "defaultLocale": "hu" }` with the current values.

## Auth and seed

- Cookie name `evbt_session`. The raw token is 32 random bytes. The database stores its SHA-256 hash. Cookie flags: `HttpOnly`, `SameSite=Lax`, `Path=/`, `Secure` in production.
- On startup, if no admin user exists, create one from `ADMIN_NAME`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD`.
- Creating a student also links existing reservations with the same email.
- Deleting a student deletes sessions, submissions, assignments, and that student’s recordings, and clears `student_id` on reservations.

Environment:

```text
DATABASE_URL=postgres://evbt:evbt@localhost:5432/evbt
SESSION_SECRET=replace-with-a-long-random-string
ADMIN_NAME=Teacher
ADMIN_EMAIL=teacher@example.com
ADMIN_PASSWORD=change-me-now
PORT=3000
PUBLIC_BASE_URL=http://localhost:5173
SMTP_URL=
MEDIA_DIR=./data/media
FEATURE_BOOKING=true
FEATURE_STUDENT_PORTAL=true
DEFAULT_LOCALE=hu
```

`SESSION_SECRET` is reserved for signing if the cookie format grows. The session token itself is random.

## Infrastructure

### Local

- Docker Compose runs PostgreSQL 16 with user `evbt`, database `evbt`, port `5432`.
- Vite and Fastify run on the host.
- Vite proxies `/api` to `http://localhost:3000`.
- Migrations run on API startup.
- With `SMTP_URL` empty, `Notifier` logs the message, including the visitor manage link. With `SMTP_URL` set, it sends mail.

### Production recommendation

One small European VPS (for example a Hetzner CX22):

- Docker Compose
- Caddy terminates HTTPS and routes `/api` to Fastify and everything else to the static React build
- PostgreSQL on a volume
- Daily `pg_dump` copied off the machine
- Secrets only in the environment, never in the repo

This matches a single-teacher load and keeps operations on one machine.

### Hosted alternative

Frontend and API on Fly.io or Railway, Postgres on Neon or the platform’s managed Postgres. The web app and API still need one parent domain so the session cookie is first-party.

### Email and files

- `Notifier.send` delivers one message to one address. Booking, cancel, reschedule, approve, and deny each notify the booker and the teacher. Local development logs the message when `SMTP_URL` is empty. Production sets `SMTP_URL` (SMTP or a provider such as Resend) so both people actually receive it. The admin screens still show the reservation if mail fails; the API reports the send error.
- `MediaStore` holds model audio for a `speak_line` block and the student’s recording. Locally that is the directory in `MEDIA_DIR`. Production uses object storage behind the same interface. Postgres stores the key only.

### Privacy

Store name, email, lesson times, answers, and pronunciation recordings. The teacher can delete a student account, its submissions, and its recordings. Passwords are stored only as Argon2id hashes. Session tokens and visitor manage tokens are stored only as hashes.

## Build sequence

1. Scaffold the pnpm workspace, TypeScript project references, Docker Compose, shared Zod package, feature flags, i18n catalogs, Fastify health and config routes, and the React route shell.
2. Add the Drizzle schema, SQL migration including the exclusion constraint, repository implementations, and admin seed.
3. Build the landing page from the first sample note and `POST /api/contact`. Put every visible string in the Hungarian catalog.
4. Build settings, availability, the week grid, visitor and student requests, cancel, reschedule, the notifier, and the admin actions approve, deny, delete, and complete. Gate this work with `FEATURE_BOOKING`.
5. Build login, logout, student creation, forced password change, and role guards. Student accounts stay behind `FEATURE_STUDENT_PORTAL`. Teacher login stays available.
6. Build exercise draft, publish, assign, the `explanation`, `speak_line`, and `short_text` renderers, recording upload through `MediaStore`, draft save, and submit. Gate this work with `FEATURE_STUDENT_PORTAL`.
7. Replace the hero placeholder when the center line is chosen. Add another language catalog only when that copy exists.

Run locally, after the scaffold exists:

```bash
docker compose up -d
pnpm install
pnpm dev
```

The site is at the Vite origin. The API is reached through the `/api` proxy. Sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
