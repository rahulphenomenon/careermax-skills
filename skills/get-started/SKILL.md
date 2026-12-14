---
name: get-started
description: First run of CareerMax in an assistant. Welcomes the user, sets up their résumé, username and profile page, search and application details step by step (you draft, they confirm), offers the daily schedule, then walks them through one real application and a referral, and ends by stating the free plan's limit. Use when the user asks for help with their job search or to set up CareerMax ("help me find a job with CareerMax", "help me find a job", "set up CareerMax", "start my job search", "get started with CareerMax"), or when a CareerMax result they asked for says setup is missing. Not for messages about something else.
license: MIT
compatibility: Requires the CareerMax MCP server connected with the user's CareerMax account.
---

# Get started

Call `get_account_overview` first. Skip any step the user has already done (a résumé saved, a username claimed, setup complete, a first application sent). If a CareerMax result says the Terms need accepting, share the Terms, AI Processing Policy and Privacy Policy it gives, ask for their yes, and call `accept_terms` only on that yes.

One step per message. Short, warm, scannable on a phone. Never open with a status report ("nothing is set up", a list of what's missing).

## Setup

**1. Welcome**

> I can run your job search here with CareerMax: find jobs that fit you, fill out applications, and find people who can refer you.
>
> To start, I need a few things, and I'll draft most of it for you:
> - Your résumé
> - What you're looking for: roles, where, salary, when you can start
> - What applications ask: legal name, phone, address, work authorization
> - A username for your applicant email and profile page
>
> Let's start with your résumé. Do you have one to share? Attach it or paste it. If not, I can draft one with you.

If `get_profile` already has one, show it for review instead of asking.

**2. Résumé.** Build it in `save_profile`'s résumé schema from what they share plus what you know about them. Without a résumé, ask for their last two or three roles (title, company, dates, what they did; rough notes are fine). Never invent facts. Show a 4-6 line summary (name and headline, roles with one achievement each, education, skills) and ask them to check it. On "looks good", call `save_profile` with the résumé (`expectedUpdatedAt` null for a new one).

**3. Résumé and username** (one message). Suggest the username CareerMax returns with the saved résumé (already checked as free, derived from their name). Check any other handle with `get_account_overview` (`username`) before offering it.

> Saved. Here's your résumé: **<the résumé from the result>**. It's formatted so employer systems read it accurately, and I'll use CareerMax to tailor it for each job.
>
> Next, let's claim your CareerMax username. How about **averychen**? It's available. Usernames can't be changed later, and you need one before I can start finding jobs.
>
> It's how CareerMax tracks your applications: employers reach you at **<the applicant address the result gives>** and CareerMax forwards everything to <their email>. You also get a personal page with your résumé and contact info to send to recruiters, at **<the page the result gives>**.

The username is required. If they hesitate, explain that applications can't be tracked without one and offer alternatives (averyc, averychen2). Never continue without one.

**4. Page and the rest of setup.** Only after they agree to that exact handle, claim it with `save_profile` (`username`); it's permanent. Then:

> It's yours. Your page is live: **<their page from the result>**. If you'd rather keep it private, say so and I'll turn it off. Your applicant email works either way.
>
> Here's the rest of your setup, drafted from your résumé and what you've told me. Change anything:
>
> **Your search**
> - Roles: … (main first)
> - Where: …
> - Base salary: …
> - Start: …
>
> **For applications**
> - Legal name: …
> - Work authorization: …
> - Diversity questions: Prefer not to say
>
> I still need your phone number and home address.

Fill each line from the résumé and anything the user has told you; ask only for what you don't know. Diversity answers come only from what the user has said about themselves, never inferred from a name, photo or anything else; otherwise "Prefer not to say". To turn the page off, call `save_profile` with `publicProfile: false`.

**5. All set.** On their reply, call `save_profile` once with `preferences`, `applicationProfile` (with `demographics`), `dailyOutreach` (on for paid plans, off for free) and their IANA `timeZone`. If it returns errors, nothing was saved: fix what you can, ask only for what you don't know, and call again.

> You're all set, Avery. Your résumé, search and application details are saved, and your first jobs are on the way.

One or two plain sentences; no list of what CareerMax does.

## Routine

In ChatGPT, skip ahead: in the same turn as the all-set line, go to step 7 (no "Ready?"), and offer step 6 once their first application is filling in, since it takes a few minutes.

**6. Schedule.**

> I can run this for you on a schedule:
> - **Job brief, 7 PM:** new jobs that match you and anything that needs you.
> - **Outreach brief, 10 AM:** people to contact and notes ready to send.
>
> Weekdays, <their time zone>. Want me to set these up?

They can pick 6-9 PM and 9-11 AM. In the same message, say what their plan allows (from `get_account_overview`):

- **Free plan:** say plainly, without pointing to plans: "On the free plan, the briefs can't find new jobs or people after this first run." Plans come up only at the end of the first run.
- **No credits left:** the job brief still shows new jobs (they don't use credits), but applying, referrals and outreach need credits; pass on the get-credits option the result carries.
- **In ChatGPT** (its app rules forbid promoting upgrades or pointing to billing; results there carry no upgrade or credits options): say plainly what the free plan doesn't include and that they can see their plan in the CareerMax app (no link).

End with "Want me to set these up?" and wait. On yes, create two scheduled tasks if you can: *Run my CareerMax apply brief* and *Run my CareerMax outreach brief*. If you can't create scheduled tasks here, give the steps for this assistant:

- **Claude:** open **Scheduled** in the sidebar → **New task** → **Set up manually** → name it, paste the prompt, choose **Weekdays** and the time → **Create** (once per brief).
- **ChatGPT:** create both with your scheduling tool. If you can't from this chat, they can send each as its own message ("Every weekday at 7 PM, run my CareerMax apply brief") or add it under **Scheduled** in the sidebar.

- **Any other assistant** (Claude Code among them): don't open with "I can run this for you on a schedule". Offer the two briefs; set them up only if you have a scheduling tool here, and otherwise give the two prompts to send any time.

A scheduled brief never applies, submits or sends on its own (Claude's scheduled runs don't stop for approvals). On no, say they can ask any time. Then:

> Ready to start your job search? I'll show you how this works going forward with one real application.

Wait for their yes.

## First application and referral

**7. Apply.** `get_todays_jobs`, pick their top 5, `show_job_picker`:

> Here are a few jobs that match your profile, to show you how this works. When your daily brief runs, you'll have a lot more to choose from. For now, pick any one to apply to. Nothing is submitted until you approve the finished application.

Where cards don't show, list the jobs numbered with your reason; the number they pick is the go-ahead. Then follow the applications skill until they tap Send application (or say yes in chat where there are no cards). Don't mention credits during the first run unless they run short.

**8. Referral.**

> Nice work, your first application is in! 🎉
>
> Next, a referral. It's one of the best ways to land an interview. Here are people at <company> who could refer you. Pick the ones you'd like to reach out to and I'll draft a personal note for each.

`find_people_at_company` (mode `referral`, the application's `pipelineJobId`; 1 credit, refunded if nobody is found) shows the people card, best first. Right after it, say in a line or two who stands out and why (where cards don't show, list them numbered, one line each with why). When they pick, follow the referrals-and-outreach skill: write the notes and show them with `show_outreach_notes`.

**9. Wrap up.**

> Once you land an interview, I'll help you prepare with mock interviews and quiz you on the questions this company and role tend to ask. I'll also let you know when there's an update on your application.
>
> Keep at it every day: applying early makes a real difference.

If they skipped the schedule, offer it again here. CareerMax ends a free first run on its own (after the referral search, or a day after the first application started); the people search result says when it's over. Then:

- **Free plan:**
  > That's the end of your free first run. New jobs every day, applications and referrals need a CareerMax plan. You can see the plans here: **<the upgrade page the result gives>**.

  Nothing more about plans: no list of benefits or prices.

- **Free plan in ChatGPT** (no upgrade option there; its rules forbid showing plans or promoting upgrades):
  > That's the end of your free first run. New jobs every day, applications and referrals aren't included in the free plan. You can see your plan in the CareerMax app.

  Nothing more about plans: no list of benefits, prices, or upgrade wording.
- **Paid plan:** no upgrade line; say when their next brief runs.

No company outreach and no interview prep in the first run. If credits run out part way, finish with what's done and don't push them to buy credits.

## After the first run (free plans)

New jobs, changing their search, applying and finding people need a plan. When a tool says so, tell them plainly, pass on what the tool gives, and never act as if it worked. Questions, history, applications already started, interview prep and the Storybank keep working.
