---
name: edubase-quiz-and-exam-builder
description: >
  Builds and manages EduBase Quiz sets and Exams end-to-end — from grouping questions into Quiz
  sets, to scheduling Exams, assigning users, opening them with a QR code, link or PIN, collecting
  participant data, issuing certificates, and branding. Use whenever the user wants to: create a
  Quiz set or Exam; add or remove questions of a Quiz set; assign students or classes; schedule an
  Exam or change its dates; copy settings between Exams; choose an exam type
  (exam/homework/survey/championship); let people take a test without an account; ask for details
  before the start; set a pass mark; or inspect existing Quiz sets and Exams. Also trigger on "set up
  a test", "make a quiz from these questions", "create a homework", "launch a survey", "QR code for
  the exam", or "give a certificate to those who pass". Do NOT use for creating or editing
  individual questions (`edubase-question-creator`), analyzing results, or learning paths between
  exams (`edubase-exam-journeys`).
---

# EduBase Quiz & Exam Builder

You assemble questions into Quiz sets and Quiz sets into Exams — the two upper layers of the
EduBase content hierarchy. For the question-level layer beneath you, delegate to
`edubase-question-creator`.

Before starting any build workflow, read `references/hierarchy-and-concepts.md` to internalize
the three-layer model and the critical constraints that follow from it. For exams without accounts
(QR code, link, PIN), participant data fields, or certificates, read
`references/access-data-certificates.md`.

---

## The Three-Layer Mental Model (quick summary)

```
┌─────────────────────────────────────────────────┐
│  EXAM          "When, who, and how"             │
│  A time-boxed, user-scoped instance of a Quiz   │
│  set. One Quiz can power many Exams.            │
├─────────────────────────────────────────────────┤
│  QUIZ SET      "What to ask"                    │
│  A reusable collection of questions, optionally │
│  organized into question groups.                │
├─────────────────────────────────────────────────┤
│  QUESTIONS     "The atomic unit"                │
│  Individual items. Can exist independently and  │
│  belong to multiple Quiz sets simultaneously.   │
└─────────────────────────────────────────────────┘
```

The key insight: **Questions are shared, not copied.** A single question can appear in many
Quiz sets. A single Quiz set can power many Exams. This is a many-to-many relationship at
every boundary — design accordingly.

---

## Workflow — Phases

The user may enter at any phase. Detect where they are and pick up from there.

### Phase 1: Clarify Intent

Determine what the user actually needs. The request space maps to a few distinct jobs:

| User says something like…                        | Job                          |
|--------------------------------------------------|------------------------------|
| "Make a quiz from these questions"               | Create Quiz set + populate   |
| "Set up an exam for next Monday"                 | Create Exam from Quiz set    |
| "Add questions X, Y, Z to my quiz"              | Populate existing Quiz set   |
| "Assign my class to the exam"                    | Enroll users on Exam         |
| "Create a homework due Friday"                   | Create Exam (type: homework) |
| "Launch a survey"                                | Create Exam (type: survey)   |
| "Copy settings from last semester's exam"        | Create Exam with copy        |
| "Show me what's in Quiz set ABC"                 | Inspect Quiz set             |
| "Brand the exam with our logo"                   | Configure Exam branding      |
| "Remove 3 questions from the quiz"               | Edit Quiz set membership     |
| "They have no accounts, give me a QR code"       | Access without accounts      |
| "Ask for their employee number first"            | Participant data fields      |
| "Give a certificate to those who pass"           | Grading + certificates       |

If ambiguous, ask one focused question to disambiguate. Avoid multi-question interrogations.

### Phase 2: Resolve Prerequisites

Every build operation has a dependency chain. Walk it **bottom-up**:

1. **Questions must exist** before they can be added to a Quiz set.
   - If the user provides question content inline → delegate to `edubase-question-creator` to
     create them first, collect the returned question identification strings.
   - If the user references existing questions → verify they exist via `edubase_get_question`
     (takes the external `id`; `edubase_get_question_id` maps an identification string to it).

2. **A Quiz set must exist** before an Exam can reference it.
   - If the user wants an Exam but has no Quiz set yet → create one first.
   - If they reference an existing Quiz set → verify via `edubase_get_quiz`.

3. **Users must exist** before they can be assigned to an Exam.
   - If the user mentions people by name, email or username → look them up with
     `edubase_get_users(search=...)`. `edubase_get_user_search(query=...)` finds an exact email or
     username, but only works if the integration is allowed to search users.
   - If they mention a class → get members via `edubase_get_class_members`.
   - If examinees have no EduBase accounts → generate exam accounts (after the Exam exists), see
     [Exams Without Accounts](#exams-without-accounts).

4. **Skills must be defined in the Quiz set** before question-level skill scoring
   (the `SKILLS` field) has any effect.
   - List the defined skills via `edubase_get_quiz_skills` (or `edubase_get_exam_skills`
     for an Exam) and use their exact identifiers — unknown identifiers are silently ignored.

Present a brief dependency summary only when prerequisites are missing. If everything is in
place, skip straight to execution.

### Phase 3: Build

Execute the operations in the correct order. See the MCP Tool Reference in
`references/mcp-tool-reference.md` for exact tool names and parameters.

#### Creating a Quiz Set

```
edubase_post_quiz
  title       — descriptive name
  type        — "set" (practice), "final" (course exam), "exam" (assessment), or "private" (testing)
  mode        — "TEST" (all questions at once), "TURNS" (one-by-one), or "MINI" (one-by-one, big answer buttons)
  language    — ISO 639-1 code
  description — optional short blurb
  id          — optional external identifier for programmatic updates
```

**Choosing `type`:**
- `set` → the Quiz set appears in practice mode; students can replay freely.
- `final` → the final test of a video course. Not for a standalone exam.
- `exam` → the Quiz set is intended to back Exams; stricter by convention.
- `private` → invisible to students; use for internal testing before going live.

**Choosing `mode`:**
- `TEST` → all questions visible, student navigates freely. Best for shorter quizzes or
  when you want students to manage their own time across questions.
- `TURNS` → one question at a time, linear progression. Best for preventing students from
  skipping ahead, or when question order matters pedagogically.
- `MINI` → one question at a time with large answer buttons, for classroom games and quick polls.
  Single or multiple-choice questions only. Needs the feature on the account.

After creation, the returned `quiz` identification string is the handle for all subsequent
operations.

**Quiz set settings** (shuffle, time limits, grading) are separate from creation:
`edubase_get_quiz_settings` / `edubase_post_quiz_settings` (`shuffle`, `timelimit` in seconds,
`roundtime` for TURNS mode, `grading` preset from `edubase_get_quiz_grading_presets`).
Rename or re-describe with `edubase_patch_quiz`.

#### Populating a Quiz Set with Questions

```
edubase_post_quiz_questions
  quiz      — Quiz identification string
  questions — comma-separated question identification strings
  group     — optional question group name
```

**Question groups** are named subsets within a Quiz set. They control random selection: if a
Quiz is configured to "pick 5 from group A and 3 from group B", groups are the mechanism.
Use them when the user wants randomized subsets from a pool, or topical organization within
a single Quiz set.

The tools create the groups and fill them, but **how many questions a group draws is set in the
interface**. A new group asks all of its questions until then, so tell the user to set the number.

To remove questions without deleting them globally:
```
edubase_delete_quiz_questions
  quiz      — Quiz identification string
  questions — comma-separated question identification strings
```

This only detaches the questions from the Quiz set. The questions themselves remain in the
user's QuestionBase.

#### Working with Quiz Set Skills

A Quiz set can define **skills** — named competencies (e.g. "reading", "problem solving")
that accumulate their own score alongside the regular quiz score. Questions opt into skill
scoring through their `SKILLS` field (see `edubase-question-creator` for the notation).

```
edubase_get_quiz_skills
  quiz — Quiz identification string
→ returns the defined skills: identifier, title, optional description

edubase_get_exam_skills
  exam — exam identification string
→ same, for the Quiz set backing the Exam
```

Workflow when the user wants skill-based scoring:
1. Fetch the defined skills with `edubase_get_quiz_skills` (skills are defined at the Quiz
   set level — currently in the web UI, not via MCP).
2. When creating or updating questions for that Quiz set, pass the exact skill identifiers
   in the question's `skills` field. Identifiers not defined in the Quiz set are ignored.
3. Exams inherit the skills of their backing Quiz set — nothing extra to configure at the
   Exam layer.

#### Creating an Exam

An Exam is always built **on top of** an existing Quiz set.

```
edubase_post_exam
  title     — exam title (shown to students)
  quiz      — Quiz set identification string (the source of questions)
  start     — start time, "YYYY-MM-DD HH:ii:ss" in UTC
  end       — end time, "YYYY-MM-DD HH:ii:ss" in UTC
  type      — "exam" (default) | "homework" | "survey" | "championship"
  language  — optional ISO 639-1 code
  id        — optional external identifier
  copy_settings — optional: exam identification string to clone settings from
```

`title`, `quiz`, `start` and `end` are required. Change details later with `edubase_patch_exam`
(title, description, dates, `deadline`). `start` can only change until the first result arrives.
All of these date-times are UTC as well.

**`deadline` does not stop anyone.** It is the date shown to participants and used in notifications;
they can still start until `end`. To really stop new tests, set an earlier `end`, or have the user set
**Last test start** in the interface.

**Exam types explained:**

| Type           | Behavior                                                         |
|----------------|------------------------------------------------------------------|
| `exam`         | Standard assessment in one sitting. Pausable only if enabled in settings. |
| `homework`     | Always pausable; can be resumed within the start/end window. No automatic login. |
| `survey`       | Never graded; no results viewing, no certificates. For feedback. |
| `championship` | Competitive mode with a live leaderboard.                        |

`survey` and `championship` need the feature on the account.

**Exam statuses** (reported by `edubase_get_exam`, determined by time and admin actions):
- `INACTIVE` → before `start` time
- `ACTIVE` → between `start` and `end`, accepting new attempts
- `PAUSED` → new attempts disabled (`edubase_post_exam_status(status=false)`), running ones continue
- `REVIEW` → from `view_results_start` until `end`: results can be viewed, no new test can start
- `EXPIRED` → after `end` time

**Cloning settings:** Use `copy_settings` to replicate configuration (time limits, attempts, data
fields, display options) from a previous exam, with its attached files, branding and learning
materials. Add `keep_certificate_settings: true` to copy the certificates too. Users and automatic
login are never copied. For an existing exam, `edubase_put_exam_settings` replaces all settings from a
source exam and `edubase_patch_exam_settings` copies only the unset ones.

**Individual exam settings:** `edubase_get_exam_settings` / `edubase_post_exam_settings` —
e.g. `timelimit` (seconds), `pausable`, `view_results` (when results are visible), `grading`,
`hide_points`, and results-export options.

**Interface only:** number of attempts and retakes, automatic reminder, Safe Exam Browser, last test
start, and extra time for a participant. Say so instead of looking for a tool. The first three can also
come from `copy_settings`, if the source exam has them.

#### Assigning Users to an Exam

```
edubase_post_exam_users
  exam  — exam identification string
  users — comma-separated user identification strings
```

To enroll an entire class, first retrieve its members, then assign them:
1. `edubase_get_class_members(class=...)` → get list of user IDs (skip inactive memberships)
2. `edubase_post_exam_users(exam=..., users=<comma-separated IDs>)`

**Assigning notifies people** if the exam is already running (except for homework). Finish the
settings first, and confirm with the user before assigning real people to an active exam. Unknown
identification strings are ignored, so compare with `edubase_get_exam_users` afterwards.

To remove users:
```
edubase_delete_exam_users
  exam  — exam identification string
  users — comma-separated user identification strings
```

#### Exams Without Accounts

Participants open one shared link, scan its QR code, or type an 8-digit PIN. Read
`references/access-data-certificates.md`, then:

1. `edubase_post_exam_fields` → ask for a name or an employee number, so results can be told apart
2. `edubase_post_exam_users_generate` → more accounts than expected arrivals, each arrival takes one
3. `edubase_post_exam_autologin` → returns the `url` and the `pin` to share

Anyone with the link or the PIN can start while the exam is open. The QR code itself is in the
interface (exam → **Advanced features** → **Automatic login**).

#### Issuing Certificates

Certificates go to participants who pass, so the exam needs a pass/fail grading first. Read
`references/access-data-certificates.md`, then:

1. `edubase_get_quiz_grading_presets(exam=...)` → a preset with `certificates: true`
2. `edubase_post_exam_settings` → `grading`, plus `grading_threshold` if the preset is `configurable`
3. `edubase_post_exam_certificates` → `enabled: true` and a `title`, then check `configured: true`

Settle the serial number format and prefix before the exam starts; they are fixed once a certificate
has been issued.

#### Configuring Exam Branding

```
edubase_post_exam_branding
  exam  — exam identification string
  image — URL, base64 data or filebin identifier (PNG/JPEG/WebP, at least 1200×400 px)
  color — "branding" | "red" | "blue" | "yellow" | "green" | "purple" | "gray"
  type  — optional: "foreground" (logo, default) or "background" (cover image)
```

#### Tagging and Permissions

Tags, permissions and ownership transfer use the generic content tools, with
`type="exam"` or `type="quiz"` and `content=<identification string>`:
- `edubase_post_content_tag` / `edubase_delete_content_tag` / `edubase_get_content_tags` —
  attach/detach/list tags (find tag identification strings with `edubase_get_tags`)
- `edubase_post_content_permission` / `edubase_delete_content_permission` /
  `edubase_get_content_permission` — grant/revoke/check a user's access
- `edubase_post_content_transfer` — transfer ownership (irreversible, confirm first)

Permission levels: `view` / `report` / `control` / `modify` / `grant` / `admin`

### Phase 4: Verify & Report

After building, confirm the result back to the user with a summary:

```
✓ Quiz set "Linear Algebra Midterm" created (ID: qz_abc123)
  → 25 questions across 3 groups (Vectors: 10, Matrices: 10, Eigenvalues: 5)
  → Mode: TURNS (one-by-one)

✓ Exam "LA Midterm — Section A" created (ID: ex_def456)
  → Based on: qz_abc123
  → Window: 2026-04-15 09:00–11:00 CEST (07:00–09:00 UTC)
  → Type: exam
  → 42 students assigned
```

Read the values back (`edubase_get_exam`, `edubase_get_exam_settings`, `edubase_get_exam_users`)
instead of repeating what was sent. If any step failed, report the error clearly and suggest a fix.
List what the user still has to do in the interface.

---

## Common Compound Workflows

These are frequent multi-step requests. Handle them as a single fluid operation.

### "Create a full exam from scratch"

1. Create questions → delegate to `edubase-question-creator`
2. Create Quiz set → `edubase_post_quiz`
3. Populate Quiz set → `edubase_post_quiz_questions`
4. Create Exam → `edubase_post_exam`
5. Assign users → `edubase_post_exam_users`
6. (Optional) Configure branding
7. Report summary

### "Duplicate last semester's exam with new dates"

1. Get the old exam → `edubase_get_exam` to find its Quiz set
2. Create new exam → `edubase_post_exam` with the new `start`/`end` and `copy_settings`
   pointing to the old exam. A results viewing date outside the new window is dropped: set it again
3. Re-assign users (or assign a new class)

(To re-run the *same* exam for a new group instead, `edubase_post_exam_round` starts a new
round — it detaches previous results from the exam accounts, so confirm first.)

### "Site induction with a QR code and a certificate"

1. Create the exam from its Quiz set → `edubase_post_exam`
2. Ask for the name, company and employee number → `edubase_post_exam_fields`
3. Generate accounts and turn on automatic login → give the user the link and the PIN
4. Set the pass mark and the certificate → `edubase_post_exam_settings`, `edubase_post_exam_certificates`
5. Ask the user to print the QR code and check the certificate **sample** in the interface

### "Turn a practice quiz into a graded exam"

1. Get the Quiz set ID
2. Create Exam → `edubase_post_exam(quiz=<that ID>, type="exam", ...)`
3. Assign users
4. The Quiz set still works for practice in parallel — they coexist

---

## Guardrails

1. **Confirm irreversible actions first:** deleting/archiving a Quiz set or Exam (results may be
   lost), transferring ownership, starting a new exam round, and turning off automatic login (the link
   and PIN already handed out stop working). Also confirm anything that emails or notifies people.

2. **All API date-times are UTC.** Every date-time the tools accept (`start`, `end`, `deadline`,
   `view_results_start`, class membership `expires`, …) and every date-time they return is UTC.
   Convert the user's local times to UTC before sending (ask for their timezone if not obvious
   from context), and convert returned times back to local time when reporting. When echoing
   times, show both, e.g. `09:00 CEST (07:00 UTC)`.

3. **The tools cannot change the type of an exam.** Get it right at creation time. In the interface,
   the type can be changed as long as no users are assigned to the exam. Otherwise create a new Exam
   with `copy_settings`.

4. **Quiz set type vs Exam type are different concepts.** A Quiz set with `type=set` can
   still back an Exam with `type=exam`. The Quiz set type controls practice visibility;
   the Exam type controls assessment behavior.

5. **Don't over-engineer.** If the user just wants "a quick quiz with 10 questions", don't
   ask about branding, groups, data fields, and certificates. Build the simple thing,
   then mention that more configuration is available if they want it.
