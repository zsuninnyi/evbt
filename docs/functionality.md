# Functionality

A private language teacher runs one site, **Az ÉN angolom**. Visitors read the landing page and request a lesson time. Students sign in, request a lesson time, and complete exercises the teacher defines. The teacher creates student logins and decides each lesson request.

The landing, the booking page, and the exercise style come from the notes in `docs/sample`:

- [oldal tanításhoz 1.pdf](sample/oldal%20tan%C3%ADt%C3%A1shoz%201.pdf) — landing
- [oldal tanításhoz 2.pdf](sample/oldal%20tan%C3%ADt%C3%A1shoz%202.pdf) — booking, cancel, reschedule
- [oldal tanításhoz 3.pdf](sample/oldal%20tan%C3%ADt%C3%A1shoz%203.pdf) — interactive exercises

The linked sites in those notes are look-and-feel references. The copy and the behavior are the ones written here.

Payment, video-call links, and external calendar sync are not part of this version. Reservations keep a nullable payment status so a provider can be added later.

## Audiences

- **Visitor.** Reads the landing page and requests a timeslot. No account. The request asks for name and email.
- **Student.** Signs in with credentials the teacher issued. Requests a timeslot without entering name or email, sees their lessons, and fills in assigned exercises.
- **Teacher (admin).** Approves, denies, or deletes lesson requests. Manages availability, student accounts, exercises, and contact messages. Receives email when someone books, cancels, or moves a lesson.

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

## 1. Landing

One public page, `/`. No login. The layout follows the first sample note. The mood is the dark, centered introduction on [onlineangoltanar.hu](https://www.onlineangoltanar.hu/): a dark purple-gray gradient, type in the middle, then supporting sections.

The hero:

- Center line. The sample leaves this sentence open (`tbd`); the page ships with a short placeholder until that line is chosen.
- Two buttons under the line: **Időpont** opens `/book`, **Tanulói oldal** opens the student login (and the portal when the student is already signed in).
- Top right, a button **online angol** jumps to the free-conversation section on the same page.

Under the hero, three boxes. Each has a centered title and a few sentences:

- **Egyszerű órafoglalás** — how requesting a time works.
- **Személyre szabott órák** — lessons shaped to the student.
- **Beszédfejlesztés és interaktív feladatok** — speaking practice and the exercise page.

Further down, still centered: **Mit nyújt neked az ÉN Angolom?** This is the introduction. It explains the offer and links to the exercise description. It does not open the exercises themselves.

Two descriptive sections follow, each with a link and no interactive task:

- **Interaktív feladatok.** What the animated exercises are and what a student can do there. The link goes to the student exercise area (login first, if needed).
- **Első beszélgetés ingyen.** A first meeting of about 30 minutes: level check, goals, and practical details. The link opens `/book` with the request tagged `intro`, so the teacher can see it is the free first conversation. It uses the same open slots as any other lesson.

`/contact` stays a small form (name, email, message) stored for the teacher. The landing footer links to it.

## 2. Timeslot booking

The teacher owns the calendar. The booking page follows the second sample note and the week grid on [angolora-foglalas](https://www.onlineangoltanar.hu/angolora-foglalas/).

The page has three sections:

- **Foglalás** — pick an open time.
- **Lemondás, módosítás** — cancel, or move the lesson to another open time.
- **Hogyan működik?** — a short text explanation of the three steps.

### Availability

- Weekly rules: weekday, start, and end, in the teacher’s timezone.
- Exceptions: a blocked date or time range, or an extra one-off opening.
- Teacher settings: IANA timezone (default `Europe/Budapest`), lesson length in minutes, and how many days ahead people can book (default 28).
- Instants are stored in UTC. The page shows times in `Europe/Budapest`.
- Only open slots are drawn. A day with no opening is still shown, empty.

The sample week is an illustration of that grid, not a fixed timetable: Monday empty, Tuesday 13:45 and 15:00, Wednesday 10:10, 13:45 and 15:00, Thursday 10:10, 13:45 and 15:00, Friday empty. Real slots come from the teacher’s rules.

The grid is a horizontal week. Each day is a column of selectable times. Previous and next move the week. A visitor who picks a time then enters name, email, and an optional note, and sees a confirmation. A signed-in student skips name and email.

### Who can request a slot

Visitors and signed-in students use `/book`. The portal links there as well. **Időpont** and the free-conversation section land here too. The free-conversation link sets the request kind to `intro`; a normal booking is `lesson`.

A visitor:

1. Opens **Foglalás**.
2. Sees open slots for the booking window.
3. Picks a slot and enters name, email, and an optional note.
4. Submits a request. It stays pending until the teacher decides.

A signed-in student:

1. Opens **Foglalás**.
2. Sees the same open slots.
3. Picks a slot and may add an optional note.
4. Submits a request. Name and email come from the student account and are stored on the reservation. The form does not ask for them.

A slot is open when it falls inside availability, is not in the past, and does not overlap a pending or approved reservation. A denied, cancelled, or deleted request does not hold the slot.

### Cancel and reschedule

**Lemondás, módosítás** is for the person who made the request.

- A signed-in student sees their own requests and can cancel one or move it onto another open slot.
- A visitor comes back through a personal link in the email (a token on that reservation) and can cancel or move that request. The page asks for nothing that was already stored.

Cancel sets the status to `cancelled`, frees the slot, and keeps the row. Move puts the reservation on the new start time and sets the status back to `requested`, because the new time still needs the teacher’s approval. The previous time is freed. The database rejects the move when the new slot was just taken.

### Teacher decision

Every new request, including one that was just moved, waits for the teacher. Nothing is confirmed on submit.

On a pending request the teacher can:

- **Approve.** The request becomes a lesson (`confirmed`).
- **Deny.** The request stays in the list as `denied` and the slot opens again. The visitor or student can see that it was denied.
- **Delete.** The request is removed. The slot opens again. There is no remaining record.

The admin week view shows pending requests with those three actions. After approval, the teacher can mark the lesson `completed` once it has happened, or delete it.

Two people cannot hold the same time. The database rejects the overlap, and the second person is told the slot was just taken.

A signed-in student sees their own requests in the portal, including pending, approved, denied, cancelled, and completed. A visitor request is linked to a student when the teacher creates an account with the same email. The reservation keeps the name and email copied at request time, so the teacher still sees who asked if the student is later removed.

### Email

Booking, cancelling, and rescheduling each send an email to the booker and to the teacher. Approving and denying do too, so the booker hears the decision. The message names the time in `Europe/Budapest` and, for a visitor, includes the personal link used to cancel or move that lesson.

Online payment is not in this version.

## 3. Education portal

### Accounts

- The teacher creates a student with name, email, and a temporary password, then hands those credentials over.
- The student signs in at `/login`.
- On first login the student must replace the temporary password before using the portal.
- The teacher can delete a student. That removes the login session, the student’s submissions, and the student’s recordings. Reservation history stays, with the student link cleared.
- Roles are `admin` and `student`. A student cannot open admin. A visitor cannot open the portal.

### Exercises

The public landing only describes this area. The exercises themselves open after student login. The feel follows the third sample note: moving, colorful, and animated, in the spirit of [animatedspanishbook.com/sample-page](https://animatedspanishbook.com/sample-page). The concrete tasks after the explanation follow the practice pages at [interaktiv-angol-gyakorlok](https://www.onlineangoltanar.hu/interaktiv-angol-gyakorlok/).

The teacher writes an exercise in admin and publishes it. A draft is invisible to students. An exercise is assigned either to one student or to every student.

A published exercise is read in this order:

1. A short explanation or grammar section.
2. Animated lines the student can hover, click, hear, and repeat.
3. Concrete tasks the student answers and submits.

On an animated line:

- Hovering shows a text bubble while the pointer is on it, and the small picture moves.
- A click shows the bubble, a second click hides it.
- A click also speaks the model line. When the audio finishes, a microphone icon appears at the bottom right.
- The student can record their own pronunciation. The teacher can play that recording next to the model.

The student can save a draft and submit once.

| State | Meaning |
| --- | --- |
| `assigned` | Published and assigned. The student has not started. |
| `in_progress` | The student saved a draft. |
| `submitted` | The student submitted. Answers and recordings are read-only. |

The teacher can open the submission, read the written answers, and play the recordings. Score and written feedback fields exist and stay empty until a scoring rule is specified.

### How an exercise is stored

The body is a versioned document:

```ts
type ExerciseDocument = {
  schemaVersion: 1;
  blocks: Array<{
    id: string;
    type: "explanation" | "speak_line" | "short_text";
    prompt: string;
    config: unknown;
  }>;
};
```

| Block | What the student gets |
| --- | --- |
| `explanation` | The short grammar or intro text. `config` may point at an animation asset. |
| `speak_line` | Bubble text, model audio, hover and click behavior, then the microphone. The recording is stored as media, and the submission keeps the media key. |
| `short_text` | A written answer for one concrete task. |

The student screen looks up `block.type` in a registry. A type the app does not know yet shows a clear “not supported yet” state. Further task types from the practice-page reference plug in as new blocks. Documents already stored stay valid.

Written answers are a map of block id to string. One submission exists per student per exercise. Audio bytes live in object storage, not in Postgres.

## What is stored

- Teacher settings, weekly availability, and exceptions
- Reservations, including the requester’s name and email, the student link when the requester is signed in, the kind (`lesson` or `intro`), the status, and a visitor manage-token hash
- Users (teacher and students), sessions, and whether a password must be changed
- Contact messages
- Exercises, assignments, submissions, and the keys of model audio and student recordings

## Later, without changing this behavior

- The final hero sentence (the sample marks it `tbd`)
- Further exercise blocks beyond explanation, speak-the-line, and short text
- Payment status filled by a provider
- Video-call links and external calendar sync
