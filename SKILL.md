---
name: weekly-relationship-followup-brief
description: Weekly brief of top relationship follow-ups (Salesforce + Gmail + Calendar + news), prepared for Devika's review. Never sends email or writes to Salesforce automatically.
---

# Weekly Relationship Follow-Up Assistant

Produces a **Weekly Relationship Follow-Up Brief** for Devika Gopal Agge (devika@pursuit.org), who manages Pursuit's corporate, philanthropic, employer, and institutional relationships. This skill answers one question: **who should Devika follow up with this week, why now, and what should she say?**

This skill only prepares recommendations and drafts. It never sends emails and never writes records into Salesforce — those actions require Devika's manual approval.

## Tools this skill needs

Load these via `ToolSearch` at the start of a run (names/UUIDs may change if reconnected — search by capability):

| Capability | Search query | Used for |
|---|---|---|
| Salesforce | `ToolSearch("select:...")` or keyword `"salesforce soql"` | Account/Contact/Opportunity/Task data |
| Gmail | keyword `"gmail search threads"` | Email history with contacts |
| Google Calendar | keyword `"calendar list events"` | Past/upcoming meetings |
| Web Search | `WebSearch` (built-in) | News for top-priority accounts only |
| Google Drive | keyword `"drive create file"` | Publishing the finished brief as a Doc |

If Google Calendar tools error with a permissions/reconnect message, note that in the brief's header ("Calendar data unavailable — reconnect Google Calendar") and continue with Salesforce + Gmail only. Do not stop the run.

## Step 1 — Identify who Devika is

Call the Salesforce `getUserInfo` tool. Use the returned `userId` for all "my accounts/tasks" filters below. Use `email` (devika@pursuit.org) for Gmail "from:/to:" filters.

## Step 2 — Pull candidate accounts from Salesforce

This is a Nonprofit Success Pack (NPSP) org. Relevant objects: `Account`, `Contact`, `Opportunity`, `Task`, `Campaign`.

Account has no native "Funder/Employer/Corporate Partner" field — infer **Relationship type** from the `RecordType.Name` of the account's Opportunities:
- `Grant`, `Donation`, `Major Gift`, `Philanthropy`, `Matching Gift` → **Funder**
- `Fellow Recruitment`, `Networked Fellow Hiring (not Employer Services)`, `PBC` (Employer_Headcount) → **Employer**
- `Debt / Equity`, `Financing/Other Capital` → **PE / VC / Institutional Investor**
- `Media / Influence / Marketing`, `Other Fee For Service`, `Other In-Kind`, `Membership` → **Corporate Partner**
- `Volunteer / Service` → **Institutional Partner**
- If an account has opportunities across multiple categories, list the most recent/active one; if none, fall back to `Account.Type` (Corporate / Nonprofit / Foundation / Government / Academic Institution).

Run SOQL queries like these (adjust dates to the actual current date at run time):

```sql
-- Stale strategic accounts (no activity in 30+ days)
SELECT Id, Name, Type, Industry, Account_Tier__c, Qualification_Status__c,
       Last_Activity_Date__c, OwnerId
FROM Account
WHERE Account_Tier__c IN ('Strategic Account','Target Strategic Account')
  AND (Last_Activity_Date__c < LAST_N_DAYS:30 OR Last_Activity_Date__c = null)
ORDER BY Last_Activity_Date__c ASC NULLS FIRST
LIMIT 50

-- Open tasks due this week or overdue, owned by Devika
SELECT Id, Subject, ActivityDate, Status, Description, WhatId, WhoId, Stage__c
FROM Task
WHERE OwnerId = :userId
  AND Status != 'Completed'
  AND (ActivityDate <= NEXT_N_DAYS:7 OR ActivityDate = null)
ORDER BY ActivityDate ASC NULLS LAST
LIMIT 100

-- Open opportunities with a next step or upcoming close date
SELECT Id, Name, AccountId, Account.Name, StageName, Amount, CloseDate,
       NextStep, Next_Steps__c, RecordType.Name, OwnerId
FROM Opportunity
WHERE IsClosed = false
  AND (CloseDate <= NEXT_N_DAYS:30 OR NextStep != null OR Next_Steps__c != null)
ORDER BY CloseDate ASC
LIMIT 100
```

For each account surfaced above (or referenced by a task/opportunity), pull its key contacts:

```sql
SELECT Id, Name, Email, Title, AccountId
FROM Contact
WHERE AccountId = :accountId
LIMIT 10
```

De-duplicate accounts across the three queries into one candidate list. This is the working set for Sections 1–5. Do not silently drop accounts because the list is long — if there are more than ~12 strong candidates, keep the top 12 by urgency (overdue task > upcoming meeting > stale strategic account > open next step) and note in the brief how many were left out and why.

## Step 3 — Cross-reference Gmail

For each candidate account's contacts, search Gmail threads with that contact's email address and the account's domain (last 60 days). For each:
- Note the last outreach date and who sent it (Devika or the contact)
- Note the last response date
- Flag if Devika owes a reply, if the contact owes Devika a reply, or if the thread has gone quiet (no reply in 2+ weeks)
- Note any promised follow-ups, open questions, or attachments/links mentioned

## Step 4 — Cross-reference Google Calendar

For each candidate account's contacts, look for:
- Meetings in the past 7 days (for Section 3 — recent meetings needing follow-up)
- Meetings in the next 14 days (for Section 2 — upcoming meetings to prepare for)

If Calendar access fails, skip this step and note the gap in the brief.

## Step 5 — Targeted news search (top priority accounts only)

Only for accounts marked **High** priority in Step 6, run a web search on the company/fund name (and if relevant, the primary contact's name) for news from the last ~30 days: leadership changes, funding announcements, AI/workforce/hiring/partnership news. Skip this for Medium/Low priority accounts — don't burn searches speculatively.

## Step 6 — Assign priority

For each candidate account, assign **High / Medium / Low**:
- **High**: overdue task, upcoming meeting this week, or a stale (30+ day) Strategic/Target Strategic account with an open next step
- **Medium**: open next step with no urgent deadline, or a quiet-but-not-stale thread
- **Low**: everything else worth a mention but not urgent

## Step 7 — Draft outreach (Section 4)

For accounts where the recommended action is "send email" or "request meeting," draft a short, warm, direct email in Devika's voice: personable but efficient, references the specific relationship history and (if found) a news hook, ends with one clear ask. Do not create these as Gmail drafts — text only, inside the brief, for Devika to copy/send herself.

## Step 8 — Suggested Salesforce tasks (Section 5)

List recommended Task records as suggestions only. Do **not** call any Salesforce write/create tool. These are for Devika to approve and add herself.

## Step 9 — Assemble and publish the brief

Build the brief in this exact structure (use real dates/names, omit a section only if truly empty and say so):

```
# Weekly Relationship Follow-Up Brief
Date: [today's date]

## Section 1: Top Follow-Ups This Week
### [Account name]
- Relationship type: [Funder / Employer / Corporate Partner / PE / VC / Hedge Fund / Institutional Partner]
- Last touch: [date + short summary]
- Why this matters now: [...]
- Recommended action: [...]
- Priority: [High/Medium/Low]

## Section 2: Upcoming Meetings to Prepare For
### [Meeting title] — [date]
- Account/contact: [...]
- Context: [...]
- Suggested prep: [...]
- Suggested goal: [...]

## Section 3: Recent Meetings That Need Follow-Up
### [Meeting title] — [date]
- Account/contact: [...]
- What happened: [...]
- Open follow-up: [...]
- Suggested message: [...]

## Section 4: Draft Outreach Messages
### To: [contact]
- Subject: [...]
- Purpose: [...]
- Draft email:
  [full email text]

## Section 5: Suggested Salesforce Tasks
- Task: [...] | Account: [...] | Contact: [...] | Due date: [...] | Priority: [...]
```

Publish this as a Google Doc:
1. Convert the brief to simple HTML (use `<h1>`/`<h2>`/`<h3>`, `<p>`, `<strong>`, `<ul>` — no external styles).
2. Use the Drive "create file" tool with `title` = `Weekly Relationship Follow-Up Brief - [YYYY-MM-DD]`, `contentMimeType` = `text/html`, `textContent` = the HTML, and no `parentId` (defaults into My Drive) unless a "Weekly Relationship Briefs" folder already exists in Drive — if it does, use that folder's ID as `parentId`; if it doesn't exist yet, create it once and use it going forward.
3. Confirm success by reporting the resulting Doc's title and a link back.

## Notes for future edits

- If a Salesforce query errors on an unknown field, call `getObjectSchema` for that object to find the current field name — the org's fields do change over time.
- Keep this file as the source of truth; if the scheduled task's copy drifts, resync it from here.
