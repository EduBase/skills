# Access Without Accounts, Participant Data & Certificates

Three optional layers on top of an existing Exam. Set them up in this order, because each one builds on
the previous: **fields → accounts and access → results → certificates**.

All date-times are UTC. None of these settings can be changed while the exam is locked.

## Table of Contents
1. [Collect participant data](#collect-participant-data)
2. [QR code, link and PIN access](#qr-code-link-and-pin-access)
3. [Results without signing in](#results-without-signing-in)
4. [Certificates](#certificates)
5. [Only in the EduBase interface](#only-in-the-edubase-interface)

---

## Collect participant data

Ask for details on the start page of the exam. This matters most without accounts, where the typed-in
data is the only thing that tells who took the test.

**Tools:** `edubase_get_exam_fields` / `edubase_post_exam_fields` / `edubase_delete_exam_fields` (`exam` [!])

### Built-in fields

`name`, `email`, `phone`: `true` asks for it, `false` does not, any other text asks for it with that text
as the label.

### Custom fields

`fields` is a list of objects, in the order participants see them:

| Key | Notes |
|-----|-------|
| `label` | [!] Shown to participants. Identifies the field, so it has to be unique in the exam |
| `type` | `text` (default), `email`, `phone`, `select`, `number`, `from-to`, `yes-no`, `yes`, `no`, `true-false`, `gender` |
| `required` | Default `true` |
| `description` | Help text under the field |
| `options` | [!] for `select`: list of options |
| `from`, `to`, `step` | `from` and `to` are [!] for `from-to` (a number picked from a range) |
| `default` | Preselected answer: option position from 1 (`select`), a listed number (`from-to`), `yes` / `no` (`yes-no`) |
| `minlength`, `maxlength` | 1–255, for `text`, `email`, `phone` |
| `unique` | No two participants can enter the same value; for `text`, `email`, `phone` |
| `filter` | Filter participants by this field; not for `text`, `email`, `phone` |

```
edubase_post_exam_fields
  exam   — exam identification string
  name   — true
  fields — [{"label": "Employee number", "type": "text", "minlength": 6, "maxlength": 6, "unique": true},
            {"label": "Site", "type": "select", "options": ["Leeds", "Győr"], "filter": true}]
```

### Rules

- **`fields` replaces the whole list.** Before changing it, read the current list with
  `edubase_get_exam_fields` and send back every field to keep, **with all of its settings**. A setting left
  out goes back to its default, including `type`.
- **Do not send `fields` when the exam has a date field.** `date` and `datetime` fields can only be made in
  the interface, and this tool cannot send them back: they would be lost or turned into text. Ask the user to
  edit the fields in the interface (exam → **Request custom user data**). `name`, `email` and `phone` can
  still be changed safely on their own.
- The list cannot be empty. `edubase_delete_exam_fields` removes every custom field; the built-in ones stay.
- `pattern` (a regular expression) can only be set by EduBase administrators. For others the value is
  ignored, so do not promise it. Use `minlength` / `maxlength` instead.
- Set the fields before the exam opens. Later changes do not affect what participants already entered.
- Ask only for what is needed: this is personal data.

---

## QR code, link and PIN access

Participants without an EduBase account open one shared link (or scan its QR code, or type an 8-digit PIN).
EduBase signs each arrival in to the next unused generated account.

### Order of steps

1. Create the exam (not `homework`: automatic login is not available for it).
2. Set the participant data fields (above).
3. Generate the accounts: `edubase_post_exam_users_generate`.
4. Turn on automatic login: `edubase_post_exam_autologin`. It fails until the exam has a generated account.
5. Give the user the returned `url` and `pin`.

### Generate the accounts

```
edubase_post_exam_users_generate
  exam     — exam identification string
  username — "induction-{index}"
  password — "{random:8}"
  name     — "Participant {index}"
  count    — 120
```

- The three patterns are required the first time and remembered for the exam afterwards.
- One call makes 1–500 accounts, and the index can go up to 5000. The plan may set a lower limit.
- For a known group, use `names` (and optionally `emails`, the same number of items) instead of `count`, with
  a `name` pattern of `{Name}`. These accounts are for login cards: with a shared link, people get the next
  free account, not the one carrying their name.
- **Generate more accounts than expected arrivals.** Each arrival takes one.
- The response contains the passwords. Share them only with the user who asked, and only when needed: with
  the link or the PIN nobody has to know them.

### Turn on automatic login

`edubase_post_exam_autologin(exam=...)` returns:

| Value | Notes |
|-------|-------|
| `url` | Login link to share. For Safe Exam Browser exams it opens that browser |
| `pin` | 8-digit PIN, typed on the exam login page |
| `results_url` | Results lookup page, only when set up (see below) |

Optional parameters: `se` sets a short link (at least 3 characters, a `+` is added in front; needs the
feature and cannot be used with Safe Exam Browser). `autoadd`, `autojoin` and `autojoin_limited` need special
privileges; leave them out unless the user has them.

`edubase_get_exam_autologin` reads the current state. `edubase_delete_exam_autologin` turns it off and
**removes the PIN and the short link**. Turning it on again may give new ones, so printed material may stop
working: confirm first.

### Tell the user

- The link and the PIN work from 30 minutes before the start until 30 minutes after the end of the exam.
- **Anyone who has the link or the PIN can take an account.** Keep the exam window short, and check identity
  on site when it matters: EduBase only knows what the participant typed in.
- The QR code is in the interface: exam → **Advanced features** → **Automatic login**.

---

## Results without signing in

Participants can look up their own result with an identifier they entered, such as an employee number.

1. Have a custom field of type `text`, `email` or `phone` with `unique: true`.
2. Set the viewing period:

```
edubase_post_exam_settings
  exam                    — exam identification string
  view_results            — "datetime" or "datetime_blind"
  view_results_start      — start of the viewing period, in UTC
  view_results_identifier — label of the unique field
```

   `datetime_blind` shows nothing before the given time. `datetime` also shows the result right after the
   test, then again from the given time.

3. Share the returned `results_url`.

`view_results_start` has to fall **between the start and the end of the exam**, and **no new test can start
once it begins**. So the exam has to stay open after the last test: for tests on Monday with results from
Friday, end the exam the week after. The lookup is cleared if the field is removed or stops being unique.

---

## Certificates

A certificate is a signed PDF with a verification page, issued to participants who **pass**. Not available for
surveys, and the feature has to be enabled for the account (Pro and Business plans; presets and renewable
certificates are part of Business).

### Order of steps

**1. Grading that decides who passed.**

```
edubase_get_quiz_grading_presets(exam=...)     → pick a preset with "certificates": true
edubase_post_exam_settings
  grading           — the preset's identification string
  grading_threshold — pass mark in percent, only if the preset is "configurable"
```

Without this, enabling certificates fails.

**2. Enable and design.** `enabled`, a `show_*` switch and its settings can go into the same call:

```
edubase_post_exam_certificates
  exam          — exam identification string
  enabled       — true
  title         — "Certificate of Completion"
  show_result   — true
  show_serial   — true
  serial_format — "prefix-year-index"
  serial_prefix — "SAFE"
```

**No title, no certificates.** Check that the response says `configured: true`.

**3. Review.** Ask the user to open **Certificates** on the exam's page and choose **sample** before the exam
starts.

### Settings by part

| Switch | Its settings |
|--------|--------------|
| (always on) | `title` (max 80), `text1`, `text2`, `text_date`, `notes`, `language`, `timezone` |
| `show_result` | `result_format`: `points-percent-time` / `points-percent` / `points` / `percent` |
| `show_serial` | `serial_format` ([!] the first time): `prefix-year-index` / `prefix-date-index` / `prefix-index`; `serial_prefix`, `serial_separator`, `serial_index_digits` |
| `show_expiration` | `expiration` in days ([!] the first time), `renew`, `manual_renewal`, `automatic_renewal_approval`, `expiration_notification_emails` |
| `show_signature` | `signature_user`; `signature_left` with `signature_left_line1` ([!], the name) to `line4` and `signature_left_image`; the same for `signature_right`; `signature_stamp` |
| `show_custom_branding` | `branding_line1` ([!], the organization) to `line4`, `branding_image` |
| `show_custom` | `custom_fields` (max 3) and `custom_user_fields`: participant data fields by their label |

Images accept a URL, base64 data or a filebin identifier (JPEG, WebP, PNG). `grading_threshold` here sets a
separate pass mark for the certificate only.

### Serial numbers

Serial numbers are unique only within one exam, so use a prefix that no other exam has. The format and
the prefix **cannot be changed once a certificate has been issued**: get them right first.

### Validity and renewal

- `renew`: `false` (never), `true` (any time), or a number of days counted from the expiry: `-30` opens the
  renewal 30 days before it, `0` on the day it expires.
- Renewing means passing the exam again, so the **exam has to be open at that time**. Set its `end` far enough
  ahead.
- `manual_renewal: true` lets people renew only after a supervisor's approval.
- Holders are notified about renewable certificates automatically. They are not notified when a certificate
  that cannot be renewed expires. `expiration_notification_emails` is for other people, such as HR.

### Delivery

- `supervisors_only: true`: participants cannot download their certificate themselves.
- `download_automatically: true`: downloads when the participant opens the results page.
- `email_send: true` emails a download link, valid for 7 days, to everyone who passes. **Confirm with the user
  first**, since participants get real emails. Generated accounts only have an address if the exam asks for
  `email`. `email_subject` and `email_text` may contain `{name}` and `{exam}`; `email_cc` takes up to 10
  addresses.

### Reuse a design

`edubase_put_exam_certificates` replaces the whole design of an exam where certificates are already enabled.
Give exactly one of:

- `preset`: an approved design from `edubase_get_exam_certificates_presets(exam=...)`. Afterwards single design
  settings cannot be changed, only the delivery ones; use PUT again to replace the design.
- `source`: another exam whose certificates were configured by hand, not by a preset.

For a new exam, `edubase_post_exam(copy_settings=..., keep_certificate_settings=true)` copies them at
creation.

### Turn off, check, download

- `edubase_delete_exam_certificates` stops issuing. The design is kept, and **issued certificates stay
  valid**.
- `edubase_get_exam_certificates_user(exam, user)` returns a participant's certificate, and
  `edubase_post_exam_certificates_user_download(exam, user)` a download link.

---

## Only in the EduBase interface

Point the user there instead of looking for a tool:

- the QR code image and printed login cards
- `date` and `date and time` participant data fields
- taking the name, email or phone of generated accounts from a custom field
- the data processing agreement on the start page
- the certificate sample

**Sources:** [QR code, link and PIN access](https://help.edubase.net/exams/access-without-accounts/) ·
[Collect participant data](https://help.edubase.net/exams/collect-data/) ·
[Result visibility](https://help.edubase.net/exams/result-visibility/) ·
[Issue certificates](https://help.edubase.net/certificates/set-up/) ·
[Validity and renewal](https://help.edubase.net/certificates/validity-and-renewal/)
