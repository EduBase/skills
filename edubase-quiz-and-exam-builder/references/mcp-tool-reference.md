# MCP Tool Reference — Quiz & Exam Operations

Quick lookup for the exact MCP tool to use for each operation. Parameters marked [!] are
required.

**All date-times are UTC** (`YYYY-MM-DD HH:ii:ss`), both in parameters and in returned data.
Convert from/to the user's local time zone.

## Table of Contents
1. [Quiz Set Operations](#quiz-set-operations)
2. [Quiz Set Question Management](#quiz-set-question-management)
3. [Exam Operations](#exam-operations)
4. [Exam User Management](#exam-user-management)
5. [Access, Participant Data and Certificates](#access-participant-data-and-certificates)
6. [Exam Branding](#exam-branding)
7. [Tags and Permissions](#tags-and-permissions)
8. [Lookup and Discovery](#lookup-and-discovery)
9. [Transfer and Ownership](#transfer-and-ownership)

---

## Quiz Set Operations

### Create a Quiz set
**Tool:** `edubase_post_quiz`

| Parameter        | Required | Type   | Notes                                                  |
|------------------|----------|--------|--------------------------------------------------------|
| `title`          | [!]      | string | Descriptive name shown to users                        |
| `type`           |          | string | `set` (default) / `final` / `exam` / `private`         |
| `mode`           |          | string | `TEST` (default, all-at-once) / `TURNS` (one-by-one) / `MINI` (one-by-one, choice questions only, needs the feature) |
| `language`       |          | string | ISO 639-1 code (e.g. `en`, `hu`)                       |
| `description`    |          | string | Short blurb, max 255 chars                             |
| `id`             |          | string | External unique ID, max 64 chars                       |
| `copy_questions` |          | string | Quiz ID to take the questions and groups from. The **same** questions are used, not copies |
| `copy_settings`  |          | string | Quiz ID to clone settings from                         |

**Returns:** `{ quiz: "<identification string>" }`

### Get Quiz set details
**Tool:** `edubase_get_quiz`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `quiz`    | [!]      | Quiz identification string |

### List all Quiz sets
**Tool:** `edubase_get_quizes`

| Parameter | Required | Notes                                 |
|-----------|----------|---------------------------------------|
| `search`  |          | Filter by keyword                     |
| `limit`   |          | Max results (default 16)              |
| `page`    |          | Page number (not used in search mode) |

### Update a Quiz set
**Tool:** `edubase_patch_quiz` — `quiz` [!], plus any of `title`, `description`, `language`, `id`,
`organization`.

### Quiz set settings
**Tools:** `edubase_get_quiz_settings` / `edubase_post_quiz_settings` (`quiz` [!])

| Setting             | Notes                                                        |
|---------------------|--------------------------------------------------------------|
| `shuffle`           | Shuffle questions for every play (boolean)                   |
| `timelimit`         | Whole-test limit in seconds (`0` = none)                     |
| `roundtime`         | Per-question limit in seconds (TURNS and MINI modes only)    |
| `grading`           | Grading preset code (`edubase_get_quiz_grading_presets`) or `none` |
| `grading_threshold` | Percentage, for presets with a configurable threshold        |

Copy settings from another Quiz set: `edubase_put_quiz_settings(quiz, source)` replaces all,
`edubase_patch_quiz_settings(quiz, source)` copies only the settings not yet configured. Questions are
not touched.

### Grading presets
**Tool:** `edubase_get_quiz_grading_presets` — optional `quiz` or `exam` to list only what fits it

**Returns:** presets with `preset` (the value for `grading`), `title`, `type`, `configurable` (accepts
`grading_threshold`), `certificates` (decides pass or fail, so certificates can be issued) and `current`.

Custom presets (need the feature): `edubase_post_quiz_grading_preset` with `title`, `type` (`custom` /
`go-nogo-custom` / `hungarian-school` / `hungarian-university`) and `grades`;
`edubase_get_quiz_grading_preset`, `edubase_patch_quiz_grading_preset`,
`edubase_delete_quiz_grading_preset` (`preset` [!]). For a simple pass mark, use an existing
`configurable` preset instead.

### Delete/archive a Quiz set
**Tool:** `edubase_delete_quiz`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `quiz`    | [!]      | Quiz identification string |

### Get skills defined in a Quiz set
**Tool:** `edubase_get_quiz_skills`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `quiz`    | [!]      | Quiz identification string |

**Returns:** list of skills, each with `identifier`, `title`, and optional `description`.

Skills are defined at the Quiz set level (in the web UI). Questions reference these
identifiers in their `skills` field to alter skill scoring — identifiers not defined in
the Quiz set are ignored.

---

## Quiz Set Question Management

### Add questions to a Quiz set
**Tool:** `edubase_post_quiz_questions`

| Parameter   | Required | Notes                                          |
|-------------|----------|------------------------------------------------|
| `quiz`      | [!]      | Quiz identification string                     |
| `questions` | [!]      | Comma-separated question identification strings|
| `group`     |          | Question group name (created if new)           |

Unknown questions and questions without access are skipped without an error: check the result with
`edubase_get_quiz_questions`. The number of questions a group draws is set in the interface.

### List questions in a Quiz set
**Tool:** `edubase_get_quiz_questions`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `quiz`    | [!]      | Quiz identification string |
| `group`   |          | Group title: list only the questions in it |

**Returns:** the items of the Quiz set, each a `question` or a `group`, with `active`, and for questions
`ai` and `ai_reviewed`. The questions inside a group are only listed when asking for that `group`.

### Remove questions from a Quiz set
**Tool:** `edubase_delete_quiz_questions`

| Parameter   | Required | Notes                                          |
|-------------|----------|------------------------------------------------|
| `quiz`      | [!]      | Quiz identification string                     |
| `questions` | [!]      | Comma-separated question identification strings|
| `group`     |          | Remove from specific group only                |

This detaches questions from the Quiz set. It does NOT delete the questions themselves.

---

## Exam Operations

### Create an Exam
**Tool:** `edubase_post_exam`

| Parameter                  | Required | Type    | Notes                                                     |
|----------------------------|----------|---------|-----------------------------------------------------------|
| `title`                    | [!]      | string  | Exam title shown to students                              |
| `quiz`                     | [!]      | string  | Quiz set identification string (the question source)      |
| `start`                    | [!]      | string  | Start: `YYYY-MM-DD HH:ii:ss` in UTC                       |
| `end`                      | [!]      | string  | End: `YYYY-MM-DD HH:ii:ss` in UTC                         |
| `type`                     |          | string  | `exam` (default) / `homework` / `survey` / `championship` |
| `language`                 |          | string  | ISO 639-1 code                                            |
| `id`                       |          | string  | External unique ID, max 64 chars                          |
| `copy_settings`            |          | string  | Exam ID to clone settings, files, branding and learning materials from (needs modify permission) |
| `keep_certificate_settings`|          | boolean | Also copy certificate config (default: false)             |

**Returns:** `{ exam: "<identification string>" }`

### Get Exam details
**Tool:** `edubase_get_exam`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `exam`    | [!]      | Exam identification string |

**Returns:** title, language, quiz (the backing Quiz set), active state, status (INACTIVE/
ACTIVE/PAUSED/REVIEW/EXPIRED), start/end times and deadline (UTC), and Safe Exam Browser links.

### Update an Exam
**Tool:** `edubase_patch_exam` — `exam` [!], plus any of `title`, `description`, `language`, `id`,
`organization`, `start` (only until the first result arrives), `end`, `deadline` — all date-times in
UTC. Send `deadline: "none"` to remove it. The dates are fixed once the exam has been closed for a year.

`deadline` is informative: it is shown to participants and used in notifications, but does not block later
starts. The `type` can only be changed in the interface, while no users are assigned.

### Exam settings
**Tools:** `edubase_get_exam_settings` / `edubase_post_exam_settings` (`exam` [!])

| Setting | Notes |
|---------|-------|
| `timelimit`, `roundtime` | Seconds, `0` = none, `default` = as in the Quiz set. `roundtime` for TURNS and MINI modes |
| `nonblocking`, `pausable` | `pausable` needs a non-blocking exam. Both are always on for homework |
| `questionless` | No questions: starting the test completes it (attendance, acknowledgement) |
| `grading`, `grading_threshold` | Preset (see [Grading presets](#grading-presets)), `none`, or `default` |
| `view_results` | See below |
| `view_results_start` | UTC, between `start` and `end`. No new test can start once it begins |
| `view_results_identifier` | Results lookup without a password, see `access-data-certificates.md` |
| `show_in_lasthour` | Only with `after`: on an exam of a single day, details are only shown in the last hour. `false` shows them right away |
| `results_page` | Can only be turned off with `datetime_blind`, `manual` and `none` |
| `hide_points`, `hide_grade`, `hide_ingame_results` | `hide_grade` needs `hide_points` |
| `freeze_round` | No new round can be started |
| `archive` | Allows archiving participants who already have a result |
| `export_*` | Format, order and columns of the results export |

`view_results`: `after` (right after the test, default) / `always` (any time during the exam) / `datetime`
(right after the test, and again from `view_results_start`) / `datetime_blind` (only from
`view_results_start`) / `manual` (after each result is published in the interface) / `none`.

Surveys have no grading and no results viewing settings.

Copy settings from another exam: `edubase_put_exam_settings(exam, source)` replaces all,
`edubase_patch_exam_settings(exam, source)` fills only unset ones (both accept
`keep_certificate_settings`). Neither copies branding, learning materials, or accounts.

### Allow / stop new attempts
**Tools:** `edubase_get_exam_status` / `edubase_post_exam_status`

| Parameter | Required | Notes                                              |
|-----------|----------|----------------------------------------------------|
| `exam`    | [!]      | Exam identification string                         |
| `status`  | [!]      | `true` = new tests can start, `false` = stop them  |

Only while the exam is active and not yet closed. `scheduled` in the response is the **Last test start**
set in the interface; stopping new tests by hand cancels it.

### Start a new round
**Tool:** `edubase_post_exam_round` (`exam` [!], optional `force`, `notify`)

Closes running tests, detaches previous results from exam accounts and resets generated
accounts. ⚠️ Irreversible — confirm with the user. Check the current round first with
`edubase_get_exam_round`.

### List all Exams
**Tool:** `edubase_get_exams`

| Parameter | Required | Notes                                    |
|-----------|----------|------------------------------------------|
| `search`  |          | Filter by keyword                        |
| `active`  |          | `true` = active only, `false` = inactive |
| `limit`   |          | Max results (default 16)                 |
| `page`    |          | Page number (not used in search mode)    |

### Delete/archive an Exam
**Tool:** `edubase_delete_exam`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `exam`    | [!]      | Exam identification string |

⚠️ **Destructive.** Results associated with this exam may be lost. Always confirm with user. Like
`edubase_delete_quiz`, it archives instead when the user is not allowed to delete.

### Get skills for an Exam
**Tool:** `edubase_get_exam_skills`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `exam`    | [!]      | Exam identification string |

**Returns:** the skills defined in the Quiz set backing the Exam, each with `identifier`,
`title`, and optional `description`. (Exams inherit skills from their Quiz set — there is
no Exam-level skill configuration.)

---

## Exam User Management

### Assign users to an Exam
**Tool:** `edubase_post_exam_users`

| Parameter | Required | Notes                                          |
|-----------|----------|------------------------------------------------|
| `exam`    | [!]      | Exam identification string                     |
| `users`   | [!]      | Comma-separated user identification strings    |

Notifies the users if new tests can be started (not for homework). Unknown identification strings are
ignored.

### Generate exam accounts
**Tool:** `edubase_post_exam_users_generate`

| Parameter  | Required | Notes                                                          |
|------------|----------|----------------------------------------------------------------|
| `exam`     | [!]      | Exam identification string                                     |
| `names`    |          | List of names (one account each); or use `count` (1–500)       |
| `emails`   |          | Emails matching `names`                                        |
| `username` |          | Pattern, e.g. `exam{index}` — required on first use            |
| `password` |          | Pattern, e.g. `{random:8}` — required on first use             |
| `name`     |          | Full-name pattern, e.g. `{Name}` — required on first use       |
| `start`    |          | First index (default: continues after the previous accounts), last index at most 5000 |

Placeholders: `{index}`, `{random:N}`, `{number:N}`, `{name}` and `{Name}` (only with `names`),
`{username}` (name pattern only).

**Returns:** `user`, `username`, `name` and `password` of each account.

### List users assigned to an Exam
**Tool:** `edubase_get_exam_users`

| Parameter | Required | Notes                      |
|-----------|----------|----------------------------|
| `exam`    | [!]      | Exam identification string |

### Remove users from an Exam
**Tool:** `edubase_delete_exam_users`

| Parameter | Required | Notes                                          |
|-----------|----------|------------------------------------------------|
| `exam`    | [!]      | Exam identification string                     |
| `users`   | [!]      | Comma-separated user identification strings    |

### Enrolling a whole class

There is no direct "assign class to exam" tool. Instead, chain two calls:

1. `edubase_get_class_members(class=<class_id>)` → extract the IDs of the active members
2. `edubase_post_exam_users(exam=<exam_id>, users=<comma-separated user IDs>)`

---

## Access, Participant Data and Certificates

Order of steps, parameters and limits: `access-data-certificates.md`.

| Operation | Tool |
|-----------|------|
| Read / set / remove participant data fields | `edubase_get_exam_fields` / `edubase_post_exam_fields` / `edubase_delete_exam_fields` |
| Read / turn on / turn off automatic login (link, PIN) | `edubase_get_exam_autologin` / `edubase_post_exam_autologin` / `edubase_delete_exam_autologin` |
| Read / set certificate settings | `edubase_get_exam_certificates` / `edubase_post_exam_certificates` |
| Replace the certificate design (preset or another exam) | `edubase_put_exam_certificates` |
| Stop issuing certificates | `edubase_delete_exam_certificates` |
| List certificate presets | `edubase_get_exam_certificates_presets` |
| Certificate of a participant / its download link | `edubase_get_exam_certificates_user` / `edubase_post_exam_certificates_user_download` |

⚠️ `edubase_post_exam_fields` replaces the whole list of custom fields.

---

## Exam Branding

### Set branding
**Tool:** `edubase_post_exam_branding`

| Parameter | Required | Notes                                                   |
|-----------|----------|---------------------------------------------------------|
| `exam`    | [!]      | Exam identification string                              |
| `image`   | [!]      | URL, base64 data or filebin identifier (PNG/JPEG/WebP, at least 1200×400 px) |
| `type`    |          | `foreground` (logo, default) / `background` (cover)     |
| `color`   | [!]      | `branding`/`red`/`blue`/`yellow`/`green`/`purple`/`gray`|

### Get branding
**Tool:** `edubase_get_exam_branding`

### Remove branding
**Tool:** `edubase_delete_exam_branding`

---

## Tags and Permissions

Generic content tools — pass `type` (`exam` or `quiz`) and `content` (the identification string).

### Tags
| Operation | Tool                         | Extra parameters |
|-----------|------------------------------|------------------|
| Attach    | `edubase_post_content_tag`   | `tag`            |
| List      | `edubase_get_content_tags`   | —                |
| Check     | `edubase_get_content_tag`    | `tag`            |
| Detach    | `edubase_delete_content_tag` | `tag`            |

Find tag identification strings with `edubase_get_tags`.

### Permissions
| Operation | Tool                                | Extra parameters      |
|-----------|-------------------------------------|-----------------------|
| Grant     | `edubase_post_content_permission`   | `user`, `permission`  |
| Check     | `edubase_get_content_permission`    | `user`, `permission`  |
| Revoke    | `edubase_delete_content_permission` | `user`, `permission`  |

Permission levels: `view` / `report` / `control` / `modify` / `grant` / `admin`.

---

## Lookup and Discovery

### Find users
**Tool:** `edubase_get_users`

| Parameter | Required | Notes                                 |
|-----------|----------|---------------------------------------|
| `search`  |          | Filter by keyword                     |
| `limit`   |          | Max results (default 16)              |
| `page`    |          | Page number (not used in search mode) |

Lists the users managed by the account, without generated exam accounts. Returns `user` and `name`: if
several people match, ask the user which one is meant.

### Find a user by exact email, username, or identification string
**Tool:** `edubase_get_user_search` — only if the integration's policy allows it, which the default does not

| Parameter | Required | Notes                                         |
|-----------|----------|-----------------------------------------------|
| `query`   | [!]      | Email, username, or user identification string |

### Get class members
**Tool:** `edubase_get_class_members`

| Parameter | Required | Notes                       |
|-----------|----------|-----------------------------|
| `class`   | [!]      | Class identification string |

Returns names and whether each membership is active.

### Check a question by external ID
**Tool:** `edubase_get_question`

| Parameter | Required | Notes                               |
|-----------|----------|-------------------------------------|
| `id`      | [!]      | External unique question identifier |

For full question content, use `edubase_post_question_export(id=...)`.

### Get a question's external ID from its identification string
**Tool:** `edubase_get_question_id`

| Parameter  | Required | Notes                          |
|------------|----------|--------------------------------|
| `question` | [!]      | Question identification string |

---

## Transfer and Ownership

**Tool:** `edubase_post_content_transfer`

| Parameter | Required | Notes                                  |
|-----------|----------|----------------------------------------|
| `type`    | [!]      | `quiz` or `exam` (or other content)    |
| `content` | [!]      | Identification string of the content   |
| `user`    | [!]      | New owner's user identification string |

⚠️ Irreversible — confirm with the user first.
