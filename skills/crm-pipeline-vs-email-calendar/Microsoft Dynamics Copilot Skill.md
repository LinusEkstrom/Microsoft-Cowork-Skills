---
name: crm-pipeline-vs-email-calendar
description: |
  Compares the signed-in user's open Dynamics 365 leads and opportunities with their last 3 months
  of email and calendar, then emails them a report of missing leads/opportunities, misaligned close
  dates and clients with no recent contact. Use when asked to "run the weekly CRM pipeline check",
  "check my pipeline against my email", "which deals are missing in CRM", or "are my close dates
  still realistic", or to "run the Dataverse connection test" for this skill. Also use when asked to "set up my CRM pipeline skill" (SETUP-TRIGGER).
  Do NOT use for updating CRM records, general sales dashboards or single-deal
  meeting prep.
metadata:
  category: analysis
  icon: DataTrending
---

# CRM Pipeline vs. Communication Check

Compares the signed-in user's open leads and opportunities in Dynamics 365 with their own Outlook
email and calendar (last 3 months) and produces a short report with three tables. The report is
emailed to the user themself and shown in chat. **Read-only towards CRM — only suggest.**

<!-- SETUP-START: Copilot deletes everything from this line to SETUP-END when setup is complete -->
## SETUP GUIDE (template – for Copilot)

This file is a **template**. Every `{{PLACEHOLDER}}` must be replaced with the user's own values
before the skill can run. This section tells Copilot how to do that and how to install the
finished skill as the user's own personal skill. It is deleted automatically at the end of setup.

### For the user: how to install
0. **Before you start:** Copilot must be able to read your Dynamics 365 (Dataverse) data. If you are not
   sure, just continue — step S0 below tests it and shows you how to fix it. (Details: "Dataverse
   connection help" further down in this file.)
1. Download this file (`Microsoft Dynamics Copilot Skill.md`) and **upload it to a Copilot Cowork chat**.
2. In the same chat, type: ***"Set up my CRM pipeline skill using the uploaded Microsoft Dynamics Copilot Skill file."***
3. Answer Copilot's questions (CRM environment, which email domains to ignore, a few defaults).
4. Approve the save when Copilot asks. The finished skill appears among your personal skills.
5. Try it: ***"Run the weekly CRM pipeline check."*** If you want it every week:
   ***"Schedule the weekly CRM pipeline check every Monday at 07:00."***

### For Copilot: when to run setup
- The user has **uploaded this file** — normally named `Microsoft Dynamics Copilot Skill.md` (the name may vary
  slightly, e.g. after a download) — (or installed it as a skill) and asks to set it up. Read the
  uploaded file in full and use it as the template — **or**
- The user asks to run the pipeline check while any `{{…}}` placeholder remains. Say setup is
  needed first and run it. Do not run the check on placeholder values.

Setup is **read-only** towards CRM and mail: it only reads to suggest values. Do not send any email
and do not create any schedule during setup unless the user explicitly asks.

### For Copilot: setup steps
Work through these in order. Look things up with tools first; ask the user only to confirm or choose.
Bundle the questions into as few rounds as possible (ideally one or two).

**S0. Pre-flight: test the Dataverse connection (always first)**
Run the **Dataverse connection test** (section "Dataverse connection test" below in this file) before anything else.
- **PASS** → continue with S1. Remember the passing target(s) for S2.
- **FAIL** → stop setup. Tell the user which check failed, in plain words, and give them the matching
  fix from **"Dataverse connection help"** (only the steps they still need). End with:
  *"Tell me when that's done and I'll re-run the test."* When they come back, re-run S0 from the start.
- Never continue setup with guessed CRM values, and never offer another data source (SharePoint,
  Excel, sample data) as a substitute.

**S1. Who is the user**
- `GetMyDetails` → name, email, own domain (part after `@`).
- Mailbox time zone and language (`GetUserDateAndTimeZoneSettings` / mailbox settings)
  → proposes `{{FALLBACK_TIME_ZONE}}` and the language for `{{LOCAL_LANGUAGE_SALES_KEYWORDS}}`.

**S2. Find the Dynamics 365 environment**
- Reuse the targets that passed the S0 test. (The test already listed `SELECT * FROM targets` and
  kept the `kind = 'dataverse'` targets with `state = 'ready'`.) Many users see several environments
  (production, sandboxes, trials, personal) — only the one where they own sales records is right.
- For each candidate, check that the user exists there:
  `SELECT systemuserid, fullname FROM systemuser WHERE internalemailaddress = '<user email>'`, and count their
  open opportunities: `SELECT COUNT(*) FROM opportunity WHERE statecode = 0 AND ownerid = '<id>'`.
- Propose the environment where the user exists and owns records. Fill `{{CRM_ENVIRONMENT_NAME}}`,
  `{{CRM_ORG_URL}}` (from the target card, e.g. `https://yourorg.crm4.dynamics.com`) and
  `{{EXECUTESQL_TARGET_ID}}` (the target id that worked).
- If the Dataverse plugin (`dataverse-mcp` `read_query`) is available, check that it points to the same org.
- No environment found, or the user is not found in any → **stop setup** and tell the user to check their
  Dynamics 365 access or connection. Never invent values.

**S3. Suggest domains to exclude**
- With `RunScript` + `QueryGraph`, read the user's **sent** mail for the last 3 months
  (`/me/mailFolders/sentitems/messages`, `$select=toRecipients,ccRecipients,sentDateTime`, ~3-week chunks)
  and rank recipient domains by number of mails. Drop the user's own domain.
- Match the top domains against CRM `account` names and contact email domains: domains that match
  accounts are probably **customers** (keep them); the rest are candidates to exclude.
- Show the top ~25 non-customer domains and ask the user to sort them into:
  own group / sister companies → `{{OWN_GROUP_DOMAINS}}`; partners and vendors → `{{PARTNER_VENDOR_DOMAINS}}`;
  newsletters / tools / noise → `{{OTHER_NOISE_DOMAINS}}`. Use domain names without TLD
  (e.g. `contoso`, not `contoso.com`), comma-separated. "None" is a valid answer.

**S4. Defaults to confirm (propose these; the user may change them)**
| Placeholder | Default to propose |
|---|---|
| `{{MAIL_LOOKBACK_MONTHS}}` | 3 |
| `{{CALENDAR_LOOKAHEAD_MONTHS}}` | 3 |
| `{{NO_CONTACT_WEEKS}}` | 6 |
| `{{STALE_RECORD_DAYS}}` | 60 |
| `{{STALE_LEAD_MONTHS}}` | 6 |
| `{{CURRENCY}}` | the CRM base currency, else from the user's country |
| `{{LOCAL_LANGUAGE_SALES_KEYWORDS}}` | sales words in the mailbox language, e.g. Swedish: offert, avtal, pris; Norwegian: tilbud, avtale, pris; Danish: tilbud, aftale, pris; German: Angebot, Vertrag, Preis; English only: `none` |

**S5. Build the personal version of the skill**
1. Start from the full text of the uploaded template.
2. Replace **every** `{{…}}` placeholder with the confirmed values (all occurrences).
3. Delete everything from the `SETUP-START` line to the `SETUP-END` line, inclusive.
4. In the front-matter `description`, delete the sentence that ends with `(SETUP-TRIGGER).`
5. Delete the guardrail line and the troubleshooting row that mention placeholders.
6. Check that the result contains no `{{`, no `SETUP-` and no `(SETUP-TRIGGER)`. Fix anything left before saving.

**S6. Install it as the user's skill**
- **Rename on install:** the distributed file is called `Microsoft Dynamics Copilot Skill.md`, but Cowork only
  recognises a skill file named exactly **`SKILL.md`** inside a folder named after the skill. So save the
  personal version as:
  `crm-pipeline-vs-email-calendar/SKILL.md` among the user's personal skills
  — never as `Microsoft Dynamics Copilot Skill.md`, and never directly in the skills root.
- The skill `name` in the front matter stays `crm-pipeline-vs-email-calendar` and must match the folder name.
- Use the skills capability to save it; the user approves the save.
- After saving, confirm that the skill is listed among the user's skills. If it does not appear, check the
  file name (`SKILL.md`, upper case) and folder name before telling the user it's done.
- If a skill with that name already exists, ask whether to replace it or save under a new name
  (e.g. `crm-pipeline-vs-email-calendar-2`). Never overwrite silently.
- The uploaded template stays unchanged; only the personal copy holds the user's values.

**S7. Finish**
- Tell the user the skill is installed as **crm-pipeline-vs-email-calendar**, and that the uploaded
  `Microsoft Dynamics Copilot Skill.md` file is only the template and can be deleted from the chat/downloads.
- Summarise the values used in a short table, including "Dataverse connection test: PASS".
- Offer a first run now ("Run the weekly CRM pipeline check") and offer to schedule it weekly
  (e.g. every Monday 07:00). Create the schedule only if the user says yes.
<!-- SETUP-END -->

## Dataverse connection test
Run this **before setup (S0)** and **at the start of every pipeline check (Workflow step 0)**. It is read-only.
Stop at the first FAIL and give the user the matching fix from "Dataverse connection help".

| # | Check | How | PASS when | FAIL → fix |
|---|---|---|---|---|
| T1 | Copilot can see Dataverse at all | `ExecuteSql`: `SELECT * FROM targets`; keep rows with `kind = 'dataverse'`. If the Dataverse plugin is installed, it may also expose `dataverse-mcp` tools (`read_query`) | ≥1 Dataverse target, or `read_query` answers | **Fix A** |
| T2 | The environment is reachable | `state = 'ready'` for the target, or a trivial query answers: `SELECT TOP 1 systemuserid FROM systemuser` | Query returns a row | Access denied → **Fix C**; not ready / connection error → **Fix B** |
| T3 | The user exists in CRM | `SELECT systemuserid, fullname, isdisabled FROM systemuser WHERE internalemailaddress = '<user email>'` | One row, `isdisabled` = false | **Fix C** |
| T4 | The user can read sales data | `SELECT TOP 1 opportunityid FROM opportunity` and `SELECT TOP 1 leadid FROM lead` | Both answer (an empty result is OK; an error is not) | Table not found → **Fix D**; access denied → **Fix C** |
| T5 | Right environment (setup only) | `SELECT COUNT(*) FROM opportunity WHERE statecode = 0 AND ownerid = '<systemuserid>'` on each target that passed T2–T4 | Pick the target with the user's open records; if several or none, ask the user which environment is their sales CRM | Zero everywhere → ask the user; it may be right if their pipeline is empty |

Report the result to the user as a short checklist (✅/❌ per check). Never show raw error codes; say what failed in plain words.

## Dataverse connection help
Give the user only the fix that matches the failed check. Menu names can differ slightly between Copilot
versions — if the user can't find a control, ask what they see (no passwords or secrets) rather than guessing.

**Fix A – Copilot has no Dataverse connection (T1 failed)**
1. In Copilot Cowork, open **Customize → Plugins**.
2. Under **Installed**, look for **Microsoft Dataverse**. If it isn't there, find it under **Discover** and install it.
3. Make sure the plugin is **enabled**.
4. Open the plugin's connection settings and choose **Connect**. Sign in with your **work account** and enter your
   **Dataverse organization URL** (see "Finding your organization URL" below).
5. In the chat where you run the skill, open **Skills & Plugins** and make sure Microsoft Dataverse is switched on
   for that chat/task. *Enabled* in settings does not automatically mean it's on for every chat.
6. Come back and say *"re-run the Dataverse test"*.

**Fix B – Environment not reachable (T2 failed: not ready / connection error)**
- Reconnect the plugin (Customize → Plugins → Microsoft Dataverse → Connect) with the same work account and the
  correct organization URL. Check the URL has no typo and points to the **production** sales environment, not a sandbox.
- If it was working before: your sign-in may have expired — reconnecting usually fixes it.
- Temporary service errors: wait a few minutes and re-run the test.

**Fix C – No access (T2/T3/T4 access denied, or user not found)**
This is a permission issue in Dynamics 365 itself, not in Copilot — reconnecting will not fix it.
- Ask your **Dynamics 365 / Power Platform administrator** to confirm that your work account is a user in that
  environment, is enabled, and has a security role that can **read** accounts, contacts, leads, opportunities and users
  (e.g. a standard *Salesperson* role).
- Check that the email you sign in to Copilot with is the same as your **primary email in Dynamics 365** (T3 matches on it).
  If they differ, ask your admin to update it.

**Fix D – Sales tables missing (T4: "table not found")**
The environment you connected is not a Dynamics 365 **Sales** environment (e.g. a plain Dataverse or developer
environment). Connect the environment your sales team uses instead — Fix A, step 4.

**Finding your organization URL**
- Open your Dynamics 365 Sales app in the browser: the URL starts with something like
  `https://yourorg.crm4.dynamics.com` — that first part is the organization URL. **Or**
- Go to **make.powerapps.com**, pick the right environment (top right), then **Settings (⚙) → Session details →
  Instance URL**.
- Not sure which environment is your sales CRM? Ask your CRM administrator.

## Defaults you can change
- **CRM environment:** `{{CRM_ENVIRONMENT_NAME}}` (`{{CRM_ORG_URL}}`, e.g. `https://yourorg.crm4.dynamics.com`),
  `ExecuteSql` target `{{EXECUTESQL_TARGET_ID}}`.
  The `dataverse-mcp` `read_query` tool should point to the same org. If access is denied to an environment, skip it and report that.
- **Time zone:** the user's mailbox/profile time zone; fallback `{{FALLBACK_TIME_ZONE}}` (e.g. Europe/Stockholm).
- **Window:** mail `{{MAIL_LOOKBACK_MONTHS}}` months back (default 3); calendar `{{MAIL_LOOKBACK_MONTHS}}` months back and
  `{{CALENDAR_LOOKAHEAD_MONTHS}}` months ahead (default 3).
- **Excluded domains** (besides the user's own domain, derived from their email):
  - Own group / sister companies: `{{OWN_GROUP_DOMAINS}}` (e.g. `contoso-group, contoso-labs`)
  - Partners, vendors and platform suppliers you mail a lot but don't sell to: `{{PARTNER_VENDOR_DOMAINS}}`
  - Noise: microsoft, linkedin, zoom, gmail, hotmail, outlook, `{{OTHER_NOISE_DOMAINS}}`, and any noreply/no-reply/newsletter/notification sender.
- **Sales keywords** (English + your local language): demo, proposal, offer, contract, pricing, intro, workshop, RFP, kickoff,
  `{{LOCAL_LANGUAGE_SALES_KEYWORDS}}` (e.g. Swedish: offert, avtal, pris; Norwegian: tilbud, avtale).
- **Thresholds:** no contact > `{{NO_CONTACT_WEEKS}}` weeks (default 6); not modified > `{{STALE_RECORD_DAYS}}` days (default 60);
  stale lead > `{{STALE_LEAD_MONTHS}}` months (default 6).
- **Currency shown in report:** `{{CURRENCY}}` (e.g. SEK, EUR).

## How to use / schedule
- Ask: **"Run the weekly CRM pipeline check"**.
- To run it automatically, ask Copilot to schedule it weekly (e.g. "every Monday at 07:00"). This skill never schedules itself.

## When NOT to Use
- Creating, updating, closing or qualifying CRM records — use a Dataverse data skill only if the user explicitly asks.
- Team/manager pipeline reviews or dashboards — use a sales dashboard / team pipeline skill if you have one.
- Prep for one customer meeting — use a meeting-prep skill if you have one.

## Workflow

### 0. Connection check
Run the **Dataverse connection test** (T1–T4, against `{{EXECUTESQL_TARGET_ID}}`). On FAIL: do not run the
check; send the user (in chat, and in the weekly email if this is a scheduled run) a short note saying which
check failed and the matching fix from "Dataverse connection help". Do not send a partial or empty report.

### 1. Who is the user
1. Call `me_profile` `GetMyDetails` → user's email (and name). Own domain = part after `@`.
2. Time zone: `outlook_calendar` `GetUserDateAndTimeZoneSettings` (fallback `{{FALLBACK_TIME_ZONE}}`). `today` = date in that zone.
3. Find the CRM user (`dataverse-mcp` `read_query`, else `ExecuteSql` target `{{EXECUTESQL_TARGET_ID}}`):
   ```sql
   SELECT systemuserid, fullname FROM systemuser WHERE internalemailaddress = '<user email>'
   ```
   No row → **stop** and tell the user they were not found in CRM.

### 2. Open CRM records (owner = that systemuserid)
```sql
SELECT o.opportunityid, o.name, o.estimatedclosedate, o.estimatedvalue, o.stepname, o.modifiedon, o.createdon,
       a.name AS accountname, c.fullname AS contactname, c.emailaddress1 AS contactemail
FROM opportunity o
LEFT JOIN account a ON o.customerid = a.accountid
LEFT JOIN contact c ON o.parentcontactid = c.contactid
WHERE o.statecode = 0 AND o.ownerid = '<id>'
```
```sql
SELECT leadid, fullname, companyname, subject, emailaddress1, createdon, modifiedon
FROM lead WHERE statecode = 0 AND ownerid = '<id>'
```

### 3. Email + calendar (core `RunScript` calling graph `QueryGraph`)
- Mail: `/me/messages`, filter on `receivedDateTime`, `$select=subject,from,toRecipients,ccRecipients,receivedDateTime,bodyPreview`,
  `$top=50`, follow `@odata.nextLink`. Fetch in **~3-week chunks, up to 150 pages each**; if a chunk hits the cap, split it.
- Calendar: `/me/calendarView` for the calendar window; skip cancelled events.
- Keep compact records: type, date, subject, sender, recipient/attendee addresses, preview ≤300 chars, sent-by-user flag.

### 4. Analyse
1. Drop excluded domains (Defaults).
2. Rank external domains by mails the user sent + meetings held.
3. Sales signals in subject/preview: the sales keywords in Defaults.
4. Match CRM records to communication by account name, contact/lead email domain and keywords in subjects.
   Note any inferred mapping (e.g. a client reached via an advisor, partner or a project name) in the report.
5. Only past dates count as contact; list future meetings as "next meeting".

### 5. Check candidates against CRM for ANY owner
For each signalled domain with no match among the user's records, search open opportunities/leads by account name,
opportunity name, lead company/subject or `emailaddress1 LIKE '%@<domain>'`, joining `systemuser` for the owner.
Found → "covered by <owner>". Not found → **Missing in CRM**.

### 6. Classify
- **Missing in CRM:** active sales dialog with no open lead/opportunity under any owner.
- **Close date not aligned:** close date passed; meeting/demo booked after close date; customer postponing; work started
  (should be Won); no contact > `{{NO_CONTACT_WEEKS}}` weeks; value 0/empty; not modified > `{{STALE_RECORD_DAYS}}` days.
  Suggest an action and a new date.
- **No recent contact:** open record with no past mail/meeting in the window; leads > `{{STALE_LEAD_MONTHS}}` months old;
  duplicate lead where an open opportunity exists.

### 7. Deliver
1. Send with `outlook` `SendEmailWithAttachments` to **the user's own address only**, subject
   `Weekly CRM pipeline check – <YYYY-MM-DD>`, HTML tables.
2. Post the same report in chat.

## Output Format
```
**Summary:** <n> dialogs missing in CRM, <n> opportunities with misaligned close dates, <n> clients without contact in 3 months.
<one line with the most important action>

### 1. Missing in CRM
| Client (domain) | Signal (latest subject) | Last contact | Suggested action |

### 2. Close dates not aligned
| Opportunity | Account | Close date | Value ({{CURRENCY}}) | Evidence | Issue | Suggested action / new date |

### 3. No recent contact (3 months)
| Record | Client | Created | Last modified | Flag | Suggested action |

Covered by colleagues: <client – owner>, …

**Not checked:** Teams chats and phone calls are not included.
```
Dates as YYYY-MM-DD in the user's time zone. Short cells. "None found" under an empty table.

## Technical notes
- No `customeridname` column — join `account` on `customerid`.
- Unchunked mail queries truncate silently — always chunk (~3 weeks, ≤150 pages).
- A large result may come back as a `file_path` under `grounding/responses/...` — load that JSON and read `value` / `@odata.nextLink`.
- `ExecuteSql` is not callable inside `RunScript` — use `QueryGraph` there; run CRM SQL outside the script.
- `read_query` supports JOINs; `ExecuteSql` does not — query tables separately there.

## Guardrails
- **Never create, update, close or qualify CRM records.**
- Email only the signed-in user's own address — never clients or colleagues.
- Never schedule anything from this skill.
- Never call a client "missing" without the any-owner check (step 5).
- If mail retrieval is incomplete or CRM access fails, say so in the report instead of guessing.
- Quote only short subjects/snippets, never full email bodies.
- If any `{{…}}` placeholder is still unfilled, run the SETUP GUIDE instead of the check.

## Troubleshooting
| Issue | Fix |
|---|---|
| User not found in `systemuser` | Stop; ask the user to check their CRM access/email |
| `customeridname` invalid | Join `account` on `customerid` |
| Mail stops early (~60 pages) | Smaller chunks, up to 150 pages each |
| Access denied to an environment | Skip it and note it in the report |
| Copilot can't see Dataverse / no CRM data | Run the Dataverse connection test; follow Fix A–D |
| Worked before, now fails | Sign-in expired or plugin off for this chat — reconnect (Fix B) and check Skills & Plugins (Fix A step 5) |
| Placeholders still in the skill | Ask Copilot to "set up my CRM pipeline skill" |
