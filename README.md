<p align="center">
  <img src="assets/icon.svg" width="72" height="72" alt="CareerMax">
</p>

<h1 align="center">CareerMax: AI agent for your job search</h1>

<p align="center">
  Tailored job applications, referrals and interview prep, in Claude, ChatGPT, Hermes or any agent that speaks MCP.<br>
  CareerMax finds jobs that fit, fills out the applications, contacts the hiring manager, and helps you get referred. You approve every step.
</p>

<p align="center">
  <a href="https://careermax.ai/ai-agent">Website</a> ·
  <a href="#claude">Claude</a> ·
  <a href="#chatgpt">ChatGPT</a> ·
  <a href="#hermes">Hermes</a> ·
  <a href="#any-other-agent">Other agents</a>
</p>

```bash
npx skills add rahulphenomenon/careermax-skills
```

## What CareerMax does

- **Find fresh jobs.** New postings every day, pulled directly from company career pages. They're ranked to fit your profile and preferences, with a fit score and a reason for each.
- **Daily briefs.** Make it part of your routine: new jobs to apply to every evening and people to reach out to every morning. [Set them up](#your-briefs-every-weekday) once and they run on their own.
- **Auto apply.** No more filling out similar questions on every application or creating an account on each employer's site. Choose the jobs you want and CareerMax handles the rest.
- **Tailored applications.** Each application gets a tailored resume and cover letter. Questions are answered truthfully based on your profile. You can review before you submit, and anything you add or change is remembered for future applications.
- **Track every application.** An inbox for your job applications and a board to track it all, so you don't lose out on saved jobs or hiring managers to follow up with.
- **Hiring signals.** Reach out to companies that are showing signs of hiring but haven't posted relevant jobs yet. Be first in line when they start hiring.
- **Get referred.** Find the right people at companies you want to work at. Get a short, personal note for each. You approve every email before it's sent.
- **Prepare for interviews.** Personalized prep for each company and help building your Storybank. Practice with audio drills and mock interviews in the CareerMax app.
- **Free personal website.** A free page on [myresume.page](https://myresume.page) to share with employers, optimized to show up on search engines and AIs.

## Try it

Every workflow has the same shape: your assistant proposes, you decide, CareerMax does it, and your assistant reports back.

| Say | What happens |
| --- | --- |
| **"Help me find a job with CareerMax"** | Share your résumé, or describe your experience. Your assistant drafts your whole profile (job preferences, the facts employers ask for, your applicant email and daily outreach), shows it once for your approval, then shows today's best jobs. |
| **"Show me today's jobs"** | Today's new jobs, ranked against your real experience with a fit score and one line on why each fits, plus anything waiting on you. Pick the ones you want. |
| **"Set up my daily briefs"** | Your assistant offers an evening apply brief and a morning outreach brief at times you pick, and sets them up as scheduled tasks (or gives you the steps). |
| **"Apply to the top 3"** | CareerMax fills each application in a cloud browser while you watch progress. Your assistant drafts answers to any employer questions for you to accept, then reviews the finished application with you before it's sent (when Review before submit is on). |
| **"How are my applications going?"** | One live view of every application: what's in progress, what needs you and what was submitted, plus replies from employers. |
| **"Find hiring managers at Stripe"** | CareerMax finds the right people, best first, you pick who to contact, and your assistant drafts a short email and LinkedIn note for each. When you ask it to send an email, CareerMax sends it from your CareerMax applicant address and replies come to your CareerMax inbox. LinkedIn notes are yours to copy; they are never sent for you. |
| **"Build my Storybank"** | A short conversation that turns your past wins into reusable interview stories. |
| **"Help me prepare for my Stripe interview on Thursday"** | A one-screen brief: the company, likely questions and which of your stories to use. |

You stay in charge. CareerMax only applies to jobs you pick, never submits without your approval unless you turned off **Review before submit** in the app, and never sends a message you haven't approved. Nothing that costs credits runs without your go-ahead: an application costs 1 credit, a contact search 1 (refunded when nobody is found), and each daily outreach company 1 (free when nobody is found). Interview prep, where your assistant researches the company with its own web search, and the Storybank use no credits.

Each new account gets free credits to try out all features in a guided first run: setup, a real application and a referral. A CareerMax plan adds new jobs every day, more applications and referrals, and higher usage limits.

## Your briefs every weekday

CareerMax works best as two short weekday briefs, set up as scheduled tasks in your assistant:

- **Apply brief**, in the evening (7 PM by default): new jobs that match you and anything that needs you. Prompt: *Run my CareerMax apply brief*
- **Outreach brief**, in the morning (10 AM by default): people to contact and notes ready to send. Prompt: *Run my CareerMax outreach brief*

*Run my CareerMax job search brief* still runs the full brief any time. A scheduled brief never applies, submits or sends anything on its own; it gets everything ready for you to approve.

## Install

You need a CareerMax account. If you don't have one, you can create it when you connect.

### Claude

**Claude apps (web, desktop, mobile)**
1. Find **CareerMax** in the Claude directory: **Customize → Connectors** for the connector, or **Customize → Plugins** for the plugin with its skills. Until the directory listing is live, open **Customize → Connectors**, select **+**, choose **Add custom connector**, name it CareerMax and paste `https://mcp.careermax.ai/mcp`.
2. Sign in to CareerMax when asked.
3. Say **"Help me find a job"**.

The plugin adds the six skills in `skills/` on top of the connector. Without them Claude still knows the workflows from the server.

To schedule the briefs on a paid Claude plan, open **Scheduled**, select **New task**, then **Set up manually**, and create one task for each prompt (*Run my CareerMax apply brief* and *Run my CareerMax outreach brief*) on weekdays at the time you want. Otherwise, say either prompt whenever you like.

**Claude Code**
```bash
/plugin marketplace add rahulphenomenon/careermax-skills
/plugin install careermax@careermax
```

### ChatGPT

1. Find **CareerMax** in the ChatGPT plugins directory and install it. Until the listing is live, open **Plugins** in the sidebar, select **Add**, then **Add custom MCP server**, name it CareerMax, paste `https://mcp.careermax.ai/mcp` as the **Server URL** with **Authentication** left on **OAuth**, then select **Create as a plugin**.
2. Sign in to CareerMax when asked.
3. Say **"@CareerMax run my job search brief"**. Pick jobs in the card that opens beside the chat.

To schedule the briefs, ask ChatGPT, for example "Every weekday at 7 PM, run my CareerMax apply brief" and "Every weekday at 10 AM, run my CareerMax outreach brief". In ChatGPT Work you can also ask CareerMax to let you know when an application needs you.

### Hermes

```bash
hermes skills tap add rahulphenomenon/careermax-skills
```

Add the CareerMax server to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  careermax:
    url: "https://mcp.careermax.ai/mcp"
    auth: oauth
```

Then sign in from a terminal with `hermes mcp login careermax` and ask Hermes for your job search brief.

### Any other agent

1. Install the skills: `npx skills add rahulphenomenon/careermax-skills`
2. Connect the remote MCP server `https://mcp.careermax.ai/mcp` (Streamable HTTP, OAuth 2.1 sign-in with your CareerMax account).
3. Ask for your job search brief.

## What's in this repository

| Path | For |
| --- | --- |
| `skills/` | Six workflow skills in the [Agent Skills](https://agentskills.io) format, shared by every assistant |
| `.claude-plugin/` | Claude plugin manifest, icon and the marketplace for `/plugin marketplace add` |
| `.mcp.json` | MCP server for the Claude plugin |
| `plugin.json`, `mcp.json` | ChatGPT plugin package in the Agent Plugins format |

## People and contact data

Referral and outreach searches show the work contact details (name, job title, work email and LinkedIn profile) of people at a company the user picks. A search returns at most 10 people.

- **Where it comes from.** Work email addresses that appear on public web sources, such as company websites, press and professional profiles, compiled by a business contact-data provider CareerMax licenses, plus public company pages.
- **Legal basis.** Legitimate interests: helping a job seeker contact someone about work at that person's company. Results stay in the account that ran the search and are deleted with that account.
- **How to be removed.** Email [hey@careermax.ai](mailto:hey@careermax.ai) with the address you want removed. CareerMax deletes it from every account, stops showing it to anyone and blocks messages to it through CareerMax.

### Outreach and opt-outs

CareerMax sends no bulk email, sequences or automated cold email, and scheduled briefs never send anything. Each message is written for one person, shown to the user and sent only after the user approves it, from the user's own CareerMax address so replies go straight to them. Once a person replies, that user can't send them more outreach through CareerMax; the conversation continues as normal replies. A bounce or spam report blocks the address for every CareerMax user. Anyone can stop all CareerMax outreach to their address by emailing [hey@careermax.ai](mailto:hey@careermax.ai).

## Privacy and support

CareerMax acts only on the account you sign in with. Nothing is submitted or sent without your approval or your Review before submit setting. Read the [privacy policy](https://careermax.ai/privacy) and [terms](https://careermax.ai/terms). For help, email [support@careermax.ai](mailto:support@careermax.ai).

Coming from the older `@careermax/agent-toolkit` and API keys? You no longer need either. Remove the old `careermax` skill and install this one; sign-in now happens in your assistant.

## License

[MIT](LICENSE) © Ramen Labs LLC
