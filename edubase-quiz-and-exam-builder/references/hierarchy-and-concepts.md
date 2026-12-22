# EduBase Quiz Hierarchy & Concepts

This reference codifies the three-layer architecture of EduBase Quiz.
Source: https://help.edubase.net/get-started/how-edubase-works/

## Table of Contents
- [EduBase Quiz Hierarchy \& Concepts](#edubase-quiz-hierarchy--concepts)
  - [Table of Contents](#table-of-contents)
  - [The Three Layers](#the-three-layers)
    - [Key architectural consequence](#key-architectural-consequence)
  - [Relationships Between Layers](#relationships-between-layers)
  - [Question Groups Within Quiz Sets](#question-groups-within-quiz-sets)
    - [How groups work via MCP](#how-groups-work-via-mcp)
    - [Inspecting groups](#inspecting-groups)
  - [Skills Within Quiz Sets](#skills-within-quiz-sets)
    - [How the pieces fit together](#how-the-pieces-fit-together)
  - [Exam Types Deep Dive](#exam-types-deep-dive)
    - [When to recommend each type](#when-to-recommend-each-type)
    - [Changing the type](#changing-the-type)
  - [Exam Lifecycle and Statuses](#exam-lifecycle-and-statuses)
    - [The deadline is not a cutoff](#the-deadline-is-not-a-cutoff)
  - [Quiz Set Types vs Exam Types](#quiz-set-types-vs-exam-types)
  - [Common Misconceptions](#common-misconceptions)

---

## The Three Layers

EduBase Quiz has exactly three content layers. Think of them like a building:

```
LAYER 3 — EXAMS (the event)
  "When does it happen? Who takes it? Under what rules?"
  An Exam is a scheduled, user-scoped instance of a Quiz set.
  It adds: time window, assigned users, attempt limits, branding,
  certificates, and behavioral rules (pause/resume, proctoring, etc).

  ┌───────────────────────────────────────────────────┐
  │  Exam #1: "Midterm — Mon 9am"                     │
  │  → Questions from: Quiz set "Calculus Pool"       │
  │  → Start: 2026-04-15 09:00   End: 11:00 (UTC)     │
  │  → Assigned: 42 students                          │
  └───────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LAYER 2 — QUIZ SETS (the content package)
  "What gets asked?"
  A named, reusable collection of questions. Optionally organized
  into question groups for randomized selection.

  ┌──────────────────┐     ┌──────────────────────────┐
  │  Quiz set #1     │     │  Quiz set #2             │
  │  "Practice Set"  │     │  "Calculus Pool"         │
  │  (5 questions)   │     │  (20 questions, 2 groups)│
  └──────────────────┘     └──────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LAYER 1 — QUESTIONS (the atoms)
  "The actual items students answer."
  Questions live independently in the user's QuestionBase.
  They can belong to zero, one, or many Quiz sets simultaneously.

  □  □  □  □  □  □  □  □  □  □
```

### Key architectural consequence

Because questions are **shared by reference** (not copied), editing a question changes it
everywhere it appears — in every Quiz set and every Exam that uses those Quiz sets. This is
powerful (fix a typo once, fixed everywhere) but dangerous (change difficulty of a question
mid-exam). Warn the user when they edit questions that are part of active exams.

---

## Relationships Between Layers

```
Questions ←─ many-to-many ─→ Quiz Sets ←─ one-to-many ─→ Exams
```

- A **Question** can belong to 0..N Quiz sets.
- A **Quiz set** contains 1..N questions, and can power 0..N Exams.
- An **Exam** references exactly 1 Quiz set.

This means:
- Multiple Exams can share the same Quiz set (e.g., "Section A" and "Section B" of the
  same course, at different times).
- A single question can appear in a practice Quiz AND an exam Quiz, simultaneously.
- Deleting a question from a Quiz set (via `edubase_delete_quiz_questions`) only removes
  the association — the question itself stays in QuestionBase.
- Permanently deleting a question (via `edubase_delete_question`) removes it from
  everywhere, including any Quiz set it was part of.

---

## Question Groups Within Quiz Sets

A Quiz set can organize its questions into **named groups**. Groups enable:

1. **Random selection per group**: "Pick 5 from Algebra, 3 from Geometry" — the Quiz
   engine selects randomly within each group per attempt.
2. **Fixed order**: the questions of the group follow each other, even if the Quiz set is shuffled.
3. **One complex task**: the questions are merged into one, e.g. several questions on a case study.

The behavior of a group and the number of questions it draws are set **in the interface** (Quiz set →
**Tasks** → the group's menu → **Manage group**). A group created through MCP asks all of its questions
until a lower number is set. A group holds up to 500 questions.

### How groups work via MCP

When adding questions to a Quiz set, the `group` parameter is optional:
- Omit `group` → questions go into the default (ungrouped) pool.
- Provide `group="Algebra"` → questions go into the "Algebra" group. If the group
  doesn't exist yet, it's created automatically.

```
edubase_post_quiz_questions(quiz="qz_123", questions="q1,q2,q3", group="Algebra")
edubase_post_quiz_questions(quiz="qz_123", questions="q4,q5", group="Geometry")
```

Removing questions from a specific group:
```
edubase_delete_quiz_questions(quiz="qz_123", questions="q2", group="Algebra")
```

### Inspecting groups

`edubase_get_quiz_questions(quiz="qz_123")` lists the items of the Quiz set: standalone questions, and
groups by their title. To see the questions inside a group, ask for that group:
`edubase_get_quiz_questions(quiz="qz_123", group="Algebra")`.

---

## Skills Within Quiz Sets

A Quiz set can define **skills** — named competencies (e.g. "reading", "problem solving")
that are scored separately from the regular quiz score. This enables competency-based
reporting: a single quiz produces one overall score plus a per-skill breakdown.

### How the pieces fit together

```
QUIZ SET   defines the skills (identifier + title + optional description)
    │
QUESTIONS  opt in via their SKILLS field — each question declares which
    │      skills it affects and how many points it contributes
    │      (proportional, correct/incorrect/fix, or per-selection scoring)
    │
EXAMS      inherit the skills of their backing Quiz set automatically
```

- Skills are **defined at the Quiz set level** (currently in the web UI, not via MCP).
- Questions reference skills by **identifier** in their `SKILLS` field. The same question
  can affect different skills in different Quiz sets — but only identifiers defined in the
  containing Quiz set take effect; unknown identifiers are silently ignored.
- Discover defined skills via `edubase_get_quiz_skills(quiz=...)` or
  `edubase_get_exam_skills(exam=...)` — both return `identifier`, `title`, and optional
  `description` per skill.

For the `SKILLS` field notation on questions, see the `edubase-question-creator` skill.

---

## Exam Types Deep Dive

| Type           | Use case                      | In one sitting? | Graded? | Certificates? | Leaderboard? |
|----------------|-------------------------------|-----------------|---------|---------------|--------------|
| `exam`         | Formal assessment             | Yes*            | Yes     | Yes           | No           |
| `homework`     | Take-home assignments         | No              | Yes     | Yes           | No           |
| `survey`       | Feedback, course evaluations  | No              | No      | No            | No           |
| `championship` | Competitions, gamified tests  | Yes             | Yes     | Yes           | Yes          |

\* Unless the `pausable` exam setting is enabled (requires a non-blocking exam).

`survey` and `championship` need the feature on the account. Automatic login (link, QR code, PIN) is
available for every type except `homework`.

### When to recommend each type

- **exam**: The user wants a traditional assessment — sit down, complete in one session,
  timed. Most common for midterms, finals, certifications.
- **homework**: The user wants students to work at their own pace over days/weeks. Students
  can pause and return. Best for problem sets, weekly assignments.
- **survey**: The user wants to collect opinions or feedback, not test knowledge. Never
  graded. Best for course evaluations, exit surveys, needs assessments.
- **championship**: The user wants competitive elements — rankings, fastest-time boards,
  point accumulation. Best for quiz bowls, training competitions, gamified learning.

### Changing the type

No MCP tool changes the type of an existing Exam. In the interface, it can be changed as long as no
users are assigned to the exam: remove them, change the type, and add them again. The alternative is a
new Exam with `copy_settings` from the old one.

---

## Exam Lifecycle and Statuses

An Exam moves through these statuses based on time and admin actions:

```
         start time                          end time
            │                                     │
  INACTIVE  │  ACTIVE ──(admin pause)─→ PAUSED    │  EXPIRED
  ──────────┼─────────────────────────────────────┼──────────
            │  ←──(admin resume)──                │
            │             (view_results_start)    │
            │                      └─ REVIEW ─────│
```

- **INACTIVE**: Created but `start` hasn't arrived yet. Students see it listed but can't start.
- **ACTIVE**: Within the time window. Students can begin and complete attempts.
- **PAUSED**: New attempts are disabled (`edubase_post_exam_status(status=false)`); tests
  already running continue. Useful for emergencies. Re-enable with `status=true`.
- **REVIEW**: Optional last part of the window, from `view_results_start` until `end`. Students can
  view their results, but no new attempt or round can start. Leave enough time before it for the tests.
- **EXPIRED**: Past `end` time. No further attempts possible.

Statuses are computed from the `start`/`end` times (UTC, like every API date-time), the results viewing period and the
new-attempt switch. The agent influences them through `edubase_patch_exam` (times),
`edubase_post_exam_settings` (`view_results_start`) and `edubase_post_exam_status`.

### The deadline is not a cutoff

`deadline` is the date participants see as the latest point to start, and the one notifications use. It
**does not block** later starts: only `end`, the REVIEW period, a pause, or **Last test start** (set in
the interface, shown as `scheduled` by `edubase_get_exam_status`) stops new attempts.

---

## Quiz Set Types vs Exam Types

This is a frequent source of confusion. They are **independent** settings at different layers:

**Quiz set `type`** (set at Quiz creation):
- `set` → Appears in practice mode. Students can access freely and replay.
- `final` → The final test of a video course.
- `exam` → Intended to back Exams. By convention, may be hidden from practice.
- `private` → Hidden. For internal testing.

**Exam `type`** (set at Exam creation):
- `exam` / `homework` / `survey` / `championship` → Controls assessment behavior.

A Quiz set with `type=set` CAN still back an Exam with `type=exam`. These are orthogonal.
The Quiz set type controls discoverability in practice mode; the Exam type controls what
happens during the assessment.

---

## Common Misconceptions

1. **"I need to copy questions into a new Quiz set"**
   → No. Just add the same question IDs to the new Quiz set. Questions are shared, not
   duplicated. `copy_questions` on `edubase_post_quiz` does the same for a whole Quiz set with its
   groups: the new set uses **the same questions**, so editing one still changes both sets. For an
   independent version, create new questions.

2. **"Deleting an Exam deletes the questions"**
   → No. Deleting/archiving an Exam only removes the Exam object. The Quiz set and its
   questions are untouched.

3. **"I can change the exam type after creation"**
   → Only in the interface, and only while no users are assigned to the exam. Otherwise create a new
   Exam.

4. **"All questions in a Quiz set appear in every Exam"**
   → Not necessarily. Quiz sets can be configured (in the web UI) to randomly select a
   subset of questions per attempt. Question groups control this selection.

5. **"Each Exam needs its own Quiz set"**
   → No. Multiple Exams can share a Quiz set. This is the intended pattern for running
   the same test at different times or for different sections.

6. **"The exam closes at its deadline"**
   → No. The deadline is informative. The exam closes at its `end`.

7. **"Participants need an EduBase account"**
   → No. Generated exam accounts with a shared link, QR code or PIN let anyone in. See
   `access-data-certificates.md`.
