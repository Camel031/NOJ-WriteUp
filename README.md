# NOJ Security Write-up

Two access-control findings in Normal OJ, the online judge used by NTNU's computer science courses. I found them while working on the sandbox and back end as part of the 2025 Software Engineering course team.

Traditional Chinese version: [README.zh-TW.md](README.zh-TW.md)

1. [Unauthenticated access to `/ranking` exposes all user records](#1-unauthenticated-access-to-ranking-exposes-all-user-records)
2. [Homework management routes (`/homeworks/new`, `/edit`, `/stats`)](#2-homework-management-routes-homeworksnew-edit-stats)

---

## 1. Unauthenticated access to `/ranking` exposes all user records

### Summary

- Vulnerability class: broken access control
- Affected endpoint: `GET /ranking` (or `/ranking/`)
- Authentication required: none; the endpoint checks neither login nor role
- Impact: anyone can enumerate every user on the site along with their role
- Severity: medium (data exposure and user enumeration)

### Background

The ranking API returns each user's solved-problem and submission counts. The endpoint has no authentication or authorization check, so anyone can request it and get the complete user list.

### Exposed data

The endpoint returns the full result of `engine.User.objects()`, including:

- `user.username`
- `user.displayedName`
- `user.md5` (an MD5 hash of the user's email)
- `user.role` (0 = admin, 1 = teacher, 2 = student, 3 = TA)
- `ACProblem`, `ACSubmission`, `Submission`

### Proof of concept

1. Send `GET https://api.noj.tw/ranking`.
2. Provide no token or cookie.
3. The response contains a `data` array with every user's record.

Sample response (excerpt; usernames, which are student IDs, and hashes are pixelated here):

![Raw JSON from api.noj.tw/ranking listing user records, with usernames and MD5 values pixelated](image-5.png)

### Root cause

- `/ranking` has no login or role check.
- It returns `engine.User.objects()` directly, which exposes every user on the site.
- `user.info` includes sensitive fields such as `md5` and `role`.
- `md5` is an unsalted MD5 of the email address, so it can be reversed with dictionaries or guessed patterns.

### Risk

- The user list and roles can be enumerated, which helps targeted social engineering or phishing against admins and teachers.
- `md5` can be used to recover email addresses or to link the same person across sites.
- Submission counts reveal how active each user is and how far along they are in the course.

### Recommended fixes

1. Restrict access: require login and an appropriate role for `/ranking`, or return only a de-identified ranking.
2. Minimize the response: drop `md5`, `role` and other sensitive fields.
3. Add pagination and rate limiting to make bulk scraping harder.
4. Add tests that anonymous requests get 401/403 or 404.

### Evidence in the NOJ repository

- `Back-End/model/ranking.py`: returns data without any check
- `Back-End/mongo/engine.py`: `User.info` contains `md5` and `role`
- `Back-End/mongo/user.py`: `md5` is derived from the email

---

## 2. Homework management routes (`/homeworks/new`, `/edit`, `/stats`)

### Summary

- Vulnerability class: insufficient access control, excessive data exposure, risk of destructive operations
- Affected routes: `/course/<course>/homeworks/new`, `/course/<course>/homeworks/<id>/edit`, `/course/<course>/homeworks/<id>/stats`
- Authentication required: login; if a student can use these routes directly, access control is missing or enforced only in the front end
- Impact: creating or deleting homework, reading the course's problem list, and reading class-wide statistics and user information
- Severity: medium to high (depending on whether homework can actually be modified or deleted)

### Background

The homework management pages live under `new-front-end/src/pages/course/[name]/homeworks/*`. Creating, editing and deleting homework goes through the `/homework` API, and the statistics page calls `/course/<course>/scoreboard`. If a student can open `/homeworks/new`, `/homeworks/<id>/edit` or `.../stats` directly, the system has an authorization bypass or an information leak.

### What can be reached

- `/course/<course>/homeworks/new`
  - can call `POST /homework` to create homework (if the back end does not block it)
  - requests `GET /problem?course=<course>` to load the problem list

![The New Homework form on noj.tw](image-7.png)

- `/course/<course>/homeworks/<id>/edit`
  - can call `PUT /homework/<id>` to modify homework
  - can call `DELETE /homework/<id>` to delete homework
  - requests `GET /problem?course=<course>` to load the problem list

![The Edit Homework page for Homework 2 with the Delete button available](image-8.png)
![The Edit Homework page for Homework 0](image-9.png)
![The problem drop-down on the Edit Homework page listing the course's problems](image-10.png)

- `/course/<course>/homeworks/<id>/stats`
  - calls `GET /course/<course>/scoreboard?pids=...&start=...&end=...`
  - returns `user.info` (including `md5` and `role`) and per-problem scores

### Proof of concept

1. Log in with a student account.
2. Open `/course/<course>/homeworks/new` directly.
3. Check whether `POST /homework` can create homework.
4. Open `/course/<course>/homeworks/<id>/edit` and try `PUT` and `DELETE /homework/<id>`.
5. Open `/course/<course>/homeworks/<id>/stats` and read the scoreboard and user information.

### Root cause

- The homework management pages rely mainly on role checks in the front end. If the back-end checks are missing or not deployed in sync, students can call the API directly.
- `/problem?course=<course>` only requires login to return the course's problem list (filtered by each problem's visibility status).
- The scoreboard returns `User.info`, which includes unnecessary fields such as `md5` and `role`, and accepts any `pids`.

### Risk

- Unauthorized creation or deletion of homework: if the back end does not block it, course data can be damaged or the schedule disrupted.
- Problem list exposure: students can get problem IDs and names through the `new` and `edit` page APIs.
- Statistics exposure: the `stats` page returns the whole class's scores along with `md5` and `role`.
- Cross-problem queries: because `scoreboard` accepts arbitrary `pids`, it may return scores for problems outside the homework.

### Recommended fixes

1. Enforce authorization in the back end: `POST`, `PUT` and `DELETE /homework` must be limited to teachers and TAs.
2. Restrict the problem list API: only users with management rights should get the full list from `/problem?course=<course>`.
3. Trim the scoreboard response: remove `md5` and `role`, and anonymize user information where possible.
4. Validate `pids`: `scoreboard` should only accept problems that belong to the homework or the course.

### Evidence in the repository

- Front-end routes
  - `new-front-end/src/pages/course/[name]/homeworks/new.vue`
  - `new-front-end/src/pages/course/[name]/homeworks/[id]/edit.vue`
  - `new-front-end/src/pages/course/[name]/homeworks/[id]/stats.vue`
- Back-end API and authorization
  - `Back-End/model/homework.py`
  - `Back-End/mongo/homework.py`
  - `Back-End/model/course.py`
  - `Back-End/model/problem.py`
