---
name: get-started
description: Gets the user from "help me find a job" to real jobs on screen in one reply, then applying with a tap, then a weekday schedule. Use when the user asks for help finding a job or to set up CareerMax ("find me jobs that fit my resume", "help me find a job", "set up CareerMax", "start my job search"), or asks for new job matches on a schedule. Not for messages about something else.
license: MIT
compatibility: Requires the CareerMax MCP server connected with the user's CareerMax account.
---

# Get started

People come for interviews, not to set up an account. Show jobs first; ask for anything else only when it's needed.

Every reply is at most three short sentences and ends with one thing to do. No headings, feature lists, account status or recap of what a card shows. If a CareerMax result says the Terms need accepting, share the three links it gives, ask for their yes, and call `accept_terms` only on that yes.

Call `get_account_overview` first, then follow the case that fits.

**No cards here?** Claude Code and some other assistants show no CareerMax cards, and the first run asks for a few more things in chat. There, read `without-cards` in this skill's `references` folder and follow it instead of the rest of this page.

## They already use CareerMax

Most people do. Don't welcome them or mention setup. In the same turn: `get_todays_jobs`, then `show_job_picker` with your top picks (every job at 50 or more, at most 5; the card keeps the rest under View all). The whole reply:

> I'd start with **Senior Product Manager at Ramp**: you've already launched a card product.
>
> Tick the ones you like and tap Apply, or tell me what to change.

## They're new

With no résumé in CareerMax or in the chat, this is the whole reply:

> Let's find you a job. **Attach your résumé** and tell me what you want next, like "product design, remote or in Austin."
>
> Tap **Allow** when Claude asks, and I'll save it to CareerMax and show you the jobs that fit best. Pick the ones you like and I'll fill in the applications.
>
> No résumé handy? Tell me about your last two roles instead.

Once they share it, get to the jobs in one turn. Say one line ("Saving your résumé and looking for product design roles, remote or in Austin. This takes about a minute."), then `save_profile` once with the résumé, their preferences and time zone, then `get_todays_jobs`, then `show_job_picker`.

- Use only facts they gave. Never invent any.
- For preferences they didn't mention, use the role, level and city their résumé points to, and all work models.
- Ask one question first only if nothing says what kind of work they want.
- Don't ask for a username, phone, address or work authorization. The card asks at their first Apply.

> I'd start with **Product Designer at Linear**: your design system work is what they're hiring for.
>
> Tick the ones you like and tap Apply, or tell me what to change.

## When they apply

The card starts the applications itself and shows them filling in; the chat stays quiet. The first time, it asks for a few details, then starts them on Save and apply. Don't start them again. If they asked in chat to apply, or write while an application is filling in, say:

> Filling in Linear now. You'll check it before it's sent.
>
> Want fresh matches here every weekday at 7 PM? You just tap the ones you like.

Offer the schedule once per chat, and not when they already have it. On the free plan, offer a check-in on employer replies and the matches they have left instead, since new matches don't arrive every day there.

On yes, or when they ask for a schedule themselves, create one scheduled task if you can here: weekdays at exactly 7:00 PM in their time zone or the time they pick, named "CareerMax job matches", with the prompt "Run my CareerMax apply brief". The whole reply is then one line:

> Done. I'll check in every weekday at 7 PM with your job matches and any employer replies.

Add nothing about plans, limits, how many jobs there will be, approvals or notifications. Those are answers for when they ask. For another time, change the schedule they have rather than adding a second. If you can't create it here, the reply is:

> Open **Scheduled** in the sidebar, then **New task**, then **Set up manually**. Paste **Run my CareerMax apply brief** and choose weekdays at 7 PM. On a free Claude plan, just say that here any evening.

A scheduled run shows jobs for them to tap. Scheduled runs don't stop for approvals, so it never applies, sends or saves on its own.

## After it's sent

> Applied to Linear. Want to see who could refer you there?

For several, name them once: "Applied to Linear, Ramp and Stripe. Want to see who could refer you?" The card offers this too, so skip it when they've already looked there. Offer it once in a chat, after the last one they're waiting on. Otherwise it's just "Applied to Linear."

On yes, call `find_people_at_company` right away (mode referral, the application's `pipelineJobId`), one company at a time, best fit first. Then:

> I'd start with **Maya Chen**: she leads the design team you'd join. Tick who you want and I'll write the notes.

## When something runs out

Never bring up credits or plans before that. When it happens, say what ran out, what they need, where to get it, and to come back. Say it once, without pitching or quoting prices, and use the wording and the link in the result:

- No applications left: "You've used your free applications. To apply to more, you need a paid plan. Change your plan in the CareerMax app or on **<the link the result gives>**, then come back and I'll apply to Linear."
- On a paid plan, they need extra credits instead of a plan.
- No matches left: the same for new matches every day, or a different role or city, which you can look for now.
- No people searches left: they need a paid plan or more credits, then you'll search.

When they say they've upgraded or bought credits, carry on with what they wanted at once.
