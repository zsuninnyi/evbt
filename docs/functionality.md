# Functionality

A private language teacher runs one site. Visitors read an introduction and request a lesson time. Students sign in, request a lesson time, and complete exercises the teacher defines. The teacher creates student logins and decides each lesson request.

Visual design and the concrete exercise types come later. The behavior below stays the same when that material arrives.

Payment, video-call links, and external calendar sync are not part of this version. Reservations and exercise documents keep room for those later.

## Audiences

- **Visitor.** Reads the public pages and requests a timeslot. No account. The request asks for name and email.
- **Student.** Signs in with credentials the teacher issued. Requests a timeslot without entering name or email, sees their lessons, and fills in assigned exercises.
- **Teacher (admin).** Approves, denies, or deletes lesson requests. Manages availability, student accounts, exercises, and contact messages.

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

## 1. Introduction

Public pages. No login.

| Route | Purpose |
| --- | --- |
| `/` | Who the teacher is, who the lessons are for, and paths to book or sign in |
| `/teach` | Languages, levels, lesson format, and how a lesson works |
| `/about` | Short biography and practical details: online or in person, languages of instruction |
| `/contact` | A form: name, email, message |

The header links to Book and Student login. The footer carries contact details.

Copy on these pages is placeholder until the existing site URLs and design notes are attached. Sections stay independent so a later design pass replaces presentation, not behavior.

The contact form stores a message the teacher can read in admin. Sending email is optional and sits behind a notifier. The portal works if email is not configured.

## 2. Timeslot booking

The teacher owns the calendar.

### Availability

- Weekly rules: weekday, start, and end, in the teacher’s timezone.
- Exceptions: a blocked date or time range, or an extra one-off opening.
- Teacher settings: IANA timezone (default `Europe/Budapest`), lesson length in minutes, and how many days ahead visitors can book (default 28).
- Instants are stored in UTC. The booking page shows times in the teacher timezone.

### Who can request a slot

Visitors and signed-in students use the same booking page, `/book`. The portal links there as well.

A visitor:

1. Opens `/book`.
2. Sees open slots for the booking window.
3. Picks a slot and enters name, email, and an optional note.
4. Submits a request. It stays pending until the teacher decides.

A signed-in student:

1. Opens `/book` from the portal.
2. Sees the same open slots.
3. Picks a slot and may add an optional note.
4. Submits a request. Name and email come from the student account and are stored on the reservation. The form does not ask for them.

A slot is open when it falls inside availability, is not in the past, and does not overlap a pending or approved reservation. A denied request does not hold the slot. A deleted request is gone and does not hold the slot.

### Teacher decision

Every new request waits for the teacher. Nothing is confirmed on submit.

On a pending request the teacher can:

- **Approve.** The request becomes a lesson (`confirmed`).
- **Deny.** The request stays in the list as `denied` and the slot opens again. The visitor or student can see that it was denied.
- **Delete.** The request is removed. The slot opens again. There is no remaining record.

The admin week view shows pending requests with those three actions. After approval, the teacher can mark the lesson `completed` once it has happened, or delete it.

Two people cannot hold the same time. The database rejects the overlap, and the second person is told the slot was just taken.

A signed-in student sees their own requests in the portal, including pending, approved, denied, and completed. A visitor request is linked to a student when the teacher creates an account with the same email. The reservation keeps the name and email copied at request time, so the teacher still sees who asked if the student is later removed.

Online payment is not in this version. The reservation stores a nullable payment status so a provider can be added without rewriting bookings.

## 3. Education portal

### Accounts

- The teacher creates a student with name, email, and a temporary password, then hands those credentials over.
- The student signs in at `/login`.
- On first login the student must replace the temporary password before using the portal.
- The teacher can delete a student. That removes the login session and the student’s submissions. Reservation history stays, with the student link cleared.
- Roles are `admin` and `student`. A student cannot open admin. A visitor cannot open the portal.

### Exercises

The teacher writes an exercise in admin and publishes it. A draft is invisible to students.

An exercise is assigned either to one student or to every student. Assignment is explicit. A later group or level model can be added without changing how answers are stored.

The student opens an assigned exercise, answers it, and submits once.

| State | Meaning |
| --- | --- |
| `assigned` | Published and assigned. The student has not started. |
| `in_progress` | The student saved a draft. |
| `submitted` | The student submitted. Answers are read-only. |

The teacher can open the submission. Score and written feedback fields exist and stay empty until the real exercise types are specified.

### How an exercise is stored

The body is a versioned document, not a fixed set of question columns:

```ts
type ExerciseDocument = {
  schemaVersion: 1;
  blocks: Array<{
    id: string;
    type: string;
    prompt: string;
    config: unknown;
  }>;
};
```

The student screen looks up `block.type` in a registry. A type the app does not know yet shows a clear “not supported yet” state. When the real types are described, each one adds an admin field, a validator, and a student renderer. Documents already stored stay valid.

This version ships one block type, `short_text`, only to prove the path from admin authoring to student submit. It is not the final exercise catalogue.

Answers are a map of block id to string. One submission exists per student per exercise.

## What is stored

- Teacher settings, weekly availability, and exceptions
- Reservations, including the requester’s name and email, the student link when the requester is signed in, and the teacher’s decision
- Users (teacher and students), sessions, and whether a password must be changed
- Contact messages
- Exercises, assignments, and submissions

## Later, without changing this behavior

- Page design and copy from the existing site URLs
- Real exercise block types
- Email delivery for booking confirmation and the temporary password
- Payment status filled by a provider
- Audio or file prompts, stored outside the database
- Video-call links and external calendar sync
