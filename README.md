# Weekly Relationship Follow-Up Assistant

An agent for Devika Gopal Agge (Pursuit) that answers one question every week:

> Who should I follow up with this week, why now, and what should I say?

It cross-references Salesforce, Gmail, Google Calendar, and public news to prioritize follow-ups across Pursuit's corporate, philanthropic, employer, and institutional relationships, then produces a **Weekly Relationship Follow-Up Brief**. It never sends email or writes to Salesforce automatically — everything is a recommendation or draft for review.

See [SKILL.md](./SKILL.md) for the full workflow the agent runs.

## Data sources

| Source | Role | Status |
|---|---|---|
| Salesforce (NPSP org) | Account/Contact/Opportunity/Task state | Connected |
| Gmail | Recent email history with contacts | Connected |
| Google Calendar | Past/upcoming meetings | **Needs reconnect** — current connection lacks calendar list/read permissions |
| Web search | News for top-priority accounts only | Available (built-in web search) |
| Google Drive | Publishes the finished brief as a Doc | Connected |

## Output

A Google Doc titled `Weekly Relationship Follow-Up Brief - [date]`, in a "Weekly Relationship Briefs" Drive folder, with five sections:

1. Top Follow-Ups This Week
2. Upcoming Meetings to Prepare For
3. Recent Meetings That Need Follow-Up
4. Draft Outreach Messages (text only — not auto-sent, not auto-drafted in Gmail)
5. Suggested Salesforce Tasks (suggestions only — nothing written to Salesforce automatically)

## Schedule

Runs automatically on a weekly cadence via a scheduled task (see task list in Claude Code / `mcp__scheduled-tasks`). The scheduled task's prompt is generated from `SKILL.md` — if you edit the workflow, update `SKILL.md` here and resync the scheduled task's prompt to match.

## Salesforce org notes (NPSP)

The org has no explicit "Funder / Employer / Corporate Partner" field on Account. Relationship type is inferred from the Opportunity `RecordType` associated with the account:

- Grant, Donation, Major Gift, Philanthropy, Matching Gift → Funder
- Fellow Recruitment, Networked Fellow Hiring, PBC (Employer Headcount) → Employer
- Debt/Equity, Financing/Other Capital → PE / VC / Institutional Investor
- Media/Influence/Marketing, Other Fee For Service, Other In-Kind, Membership → Corporate Partner
- Volunteer/Service → Institutional Partner

Key fields used: `Account.Account_Tier__c`, `Account.Qualification_Status__c`, `Account.Last_Activity_Date__c`, `Opportunity.NextStep` / `Next_Steps__c`, `Opportunity.StageName`, `Task.Status` / `ActivityDate` / `Stage__c`.
