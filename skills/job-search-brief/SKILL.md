---
name: job-search-brief
description: Runs the CareerMax job search brief — picks the user's top 5 from today's ranked jobs with a one-line reason each and shows the picker (with every other job under View all and Find more jobs), lists applications and employer emails that need them, and runs daily outreach. Has an evening apply mode and a morning outreach mode for the two scheduled briefs. Use for "run my CareerMax job search brief", "run my CareerMax apply brief", "run my CareerMax outreach brief", "what's new in my job search", "today's jobs", "find me jobs", "show me more jobs", and scheduled runs.
license: MIT
compatibility: Requires the CareerMax MCP server connected with the user's CareerMax account.
---

# Job search brief

If the user asks to **set up** or schedule the briefs ("set up my daily briefs", "run this every day") rather than run one now, don't run a brief: they've already said yes, so create the schedule and confirm it in one line, as in the get-started skill.

The user should be able to decide what to apply to in under two minutes, usually on their phone.

## Which brief

| Prompt | Sections |
| --- | --- |
| "Run my CareerMax apply brief" (evening) | Jobs → Needs you → Referrals |
| "Run my CareerMax outreach brief" (morning) | Outreach → Inbox → Follow-ups |
| Anything else ("job search brief", "today's jobs", "find me jobs") | Jobs → Needs you → Outreach |

Always start with `get_account_overview`. If setup is missing, switch to the get-started skill.

## Jobs

1. `get_todays_jobs`. Jobs come best first with CareerMax's fit score, match tags and any concern.
   - `refreshing`: say today's jobs are being found, wait briefly and call again (at most twice).
   - `needs_preferences`: switch to the get-started skill.
2. Choose the **top 5** against their real background, not just the score. Deal-breakers (cap at 40, and name them): needs sponsorship the job doesn't offer, on-site somewhere they won't move to, pay clearly below their floor, two or more levels off.
   - `reason`: under 15 words, the specific tie to something real ("Your Stripe ledger work maps to their payments team"). No generic praise.
   - `concern`: only for a real gap.
3. `show_job_picker` with those 5 in your order. The card shows them, lists every other queued job under **View all**, and has **Find more jobs**.
4. The reply is two lines, after a line about new employer emails if there are any (Needs you, below), and nothing else: "I'd start with **Senior Product Manager at Ramp**: you've already launched a card product." and "Tick the ones you like and tap Apply, or tell me what to change."

When they ask for more ("more jobs", "anything else?"), call `find_more_jobs`, then `show_job_picker` with your top picks among the new ones. Relay its message as is when it adds nothing (daily limit, caught up, free plan).

**No cards here?** Some assistants (Claude Code among them) show no cards; the picker's result then lists the jobs in text. Show the 5 numbered, one line each with your reason, say how many more are queued, and ask which numbers to apply to. Their numbers are the go-ahead: call `apply_to_jobs` with those item IDs without asking again. Needs you, referrals and outreach work the same way: lists numbered in chat, and a yes counts only for exactly what you showed.

## Needs you

The picker card already shows how many applications wait on them, so don't repeat it or look them up. If there are unread employer emails, one line comes before the two lines about the jobs: "**Ramp** wrote back about your application. Want to see it?" (with several, "3 employers wrote back. Want to see them?"). Read them with `get_employer_emails` first, to name the right one.

**No cards here?** Call `get_job_applications` when the `applications` count under `needsYou` is above 0, and give each one a line (job, what's needed).

## Referrals (apply brief)

For applications submitted since the last brief, offer referral notes: find people with `find_people_at_company` (mode referral; ask before running more than one), which shows them in a card. Draft notes for the people they pick with `show_outreach_notes`. Never send on a scheduled run.

## Outreach (outreach brief and full brief, when it's on)

- If the `today` list under `outreach` has companies, the brief already ran today: show them again and search nothing.
- Otherwise pick the companies as the server instructions describe and call `find_outreach_contacts` once.
- Show each company as a short block:

  **Acme**
  Hiring two senior product designers after a Series B in August (TechCrunch, Aug 12).
  - Priya Shah, Design Director: leads the team you'd join.
  - Sam Lee, Staff Product Designer: your fintech work overlaps theirs.
  - Jo Park, Recruiter: owns design hiring.

- People order: hiring manager or team lead in their function, then senior peers, then recruiters. Skip anyone without an email unless nobody else fits.
- Offer one note: "Want me to draft a note to Priya?" Under 120 words, one concrete tie to their experience, an easy ask, signed with their name.
- In the morning brief, offer to send referral and outreach notes they approved but haven't sent yet (`send_email`, one person at a time), during the recipient's working day.

## Inbox (outreach brief)

`get_employer_emails`: one line per email that needs them, newest first, with a drafted reply offered for each. Send only with `send_email` (`replyToMessageId`) after they approve the exact text; emails without one are answered in the CareerMax app.

## Follow-ups (outreach brief)

From `get_job_applications`, applications submitted 7 or more days ago with no employer reply: suggest one short follow-up for the best one or two, nothing more.

## Scheduled runs

Nobody may be reading yet. Do the same steps, keep it scannable, end with the picker (apply brief) or the companies and drafts (outreach brief), and don't ask questions that need an answer now. Never send, submit or save anything (profile, résumé, stories, learned facts) on a scheduled run. Daily outreach was approved when the user turned it on.

## Style

Plain, warm, brief. No hype, no exclamation marks, no recap of what the card already shows.
