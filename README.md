# Sharpy automations

Copy-paste automations for [Sharpy](https://getsharpy.com), the personal AI agent for Mac. Each one is a request in plain English: paste it into Sharpy’s chat, read the card Sharpy shows you (when it runs, each step, what it reads and what it may change) and press **Create**. Nothing runs before that.

Browse them by role, with a quiz that writes one request from your answers, at **[getsharpy.com/automations](https://getsharpy.com/automations)**.

**Submit yours:** [open a "Submit a setup" issue](https://github.com/SharpyHQ/sharpy-automations/issues/new?template=submit-a-setup.yml) with the request you pasted, your role and the apps it needs. We check each one against the current Sharpy build before it goes on the site.

## Contents

- [The craziest ones](#the-craziest-ones): setups the Sharpy team runs
- [Founders](#founders): https://getsharpy.com/automations/founders
- [Investors](#investors): https://getsharpy.com/automations/investors
- [Engineers](#engineers): https://getsharpy.com/automations/engineers
- [Growth and marketing](#growth-and-marketing): https://getsharpy.com/automations/growth
- [Sales and BD](#sales-and-bd): https://getsharpy.com/automations/sales
- [Recruiting](#recruiting): https://getsharpy.com/automations/recruiting
- [Ops and finance](#ops-and-finance): https://getsharpy.com/automations/ops

## The craziest ones

### [LinkedIn people worth answering](https://getsharpy.com/automations#linkedin-people-worth-answering)

A note on each new LinkedIn contact who could matter to you, with a first message drafted in your voice.

- **For:** Founders, Sales and BD
- **When:** Every 15 minutes
- **Apps:** Gmail (LinkedIn’s emails)
- **From:** Eugene, Sharpy CTO, who wrote: “Every time I get a LinkedIn connect request or message, research the person, decide if they’d be useful to me, and prepare a personal message if they are.”

```text
Every 15 minutes, check LinkedIn’s emails in my Gmail for new connect requests and messages. Research each person, decide if they’d be useful to me, and prepare a personal message if they are. Never send anything.
```

### [Who AI assistants recommend](https://getsharpy.com/automations#who-ai-assistants-recommend)

A weekly count of how often ChatGPT, Gemini and Perplexity name your product, and pitch drafts to the pages they cite.

- **For:** Growth and marketing, Founders
- **When:** Wednesdays at 9:10
- **Needs:** Treg, an MCP server for search, people and company data
- **From:** Eugene, Sharpy CTO, who wrote: “Every week ask ChatGPT, Gemini and Perplexity the questions buyers ask about AI agents that learn how you work and do it for you on a Mac, tell me how often they name Sharpy, and draft pitches to the pages they cite.”

```text
Every Wednesday at 9:10, ask ChatGPT, Gemini and Perplexity through Treg the ten questions buyers ask when they look for a product like mine. Tell me how often each one names my product, and draft a pitch to the three pages they cite most. Never send anything.
```

### [A page for the next search you can win](https://getsharpy.com/automations#seo-page-pull-request)

Two pull requests a week, each a page written for a search your site can win.

- **For:** Growth and marketing, Engineers
- **When:** Tuesdays and Thursdays at 11:00
- **Apps:** Google Search Console, GitHub, Claude Code
- **Needs:** Treg, an MCP server for search, people and company data
- **From:** Eugene, Sharpy CTO, who wrote: “Twice a week pick the search we can win next from Search Console and keyword data, and have Claude Code write or improve one page for it and open a pull request.”

```text
Every Tuesday and Thursday at 11:00, pick the search my site can win next from Search Console and keyword data. Have Claude Code write or improve one page for it in my site’s repository and open a pull request for me to review. Never merge.
```

### [Google rank watch](https://getsharpy.com/automations#google-rank-watch)

A message on the days a ranking jumps or drops, and quiet on the rest.

- **For:** Growth and marketing
- **When:** Every day at 8:40
- **Needs:** Treg, an MCP server for search, people and company data
- **From:** Eugene, Sharpy CTO, who wrote: “Check every day where getsharpy.com ranks on Google for the searches we target, and tell me only about big moves.”

```text
Every day at 8:40, check where my site ranks on Google for the searches I target, and tell me only about big moves.
```

### [One pull request of code debt a week](https://getsharpy.com/automations#weekly-code-debt-pull-request)

One small pull request each Monday that cleans up one module, with its CI result and how the debt moved.

- **For:** Engineers
- **When:** Mondays at 10:00
- **Apps:** Claude Code, GitHub
- **From:** Eugene, Sharpy CTO, who wrote: “Every week have Claude Code pay down one module’s code debt: one pull request of at most 400 lines that changes no behaviour, with a real CI run.”

```text
Every Monday at 10:00, have Claude Code pay down one module’s code debt in my repository: one pull request of at most 400 lines that changes no behaviour, with a real CI run. Tell me how the module’s debt moved. Never merge.
```

### [Reddit and Hacker News threads to answer](https://getsharpy.com/automations#reddit-and-hn-threads)

Twice a day, new threads where your product fits, each with a reply drafted in your voice.

- **For:** Growth and marketing, Founders
- **When:** Weekdays at 10:05 and 16:05
- **Needs:** Treg, an MCP server for search, people and company data
- **From:** Eugene, Sharpy CTO, who wrote: “Find new Reddit and Hacker News threads where people want an AI that does their work on the Mac and draft a reply in my voice.”

```text
Every weekday at 10:05 and 16:05, find new Reddit and Hacker News threads where people ask for a product like mine, and draft a reply in my voice for me to post. Never post anything.
```

### [Call notes to Notion, decisions to your cofounder](https://getsharpy.com/automations#call-notes-to-notion-and-cofounder)

The notes from each call in Notion, and your cofounder hears the decisions the same day.

- **For:** Founders, Investors
- **When:** Weekdays at 18:00
- **Apps:** Granola, Notion, Slack, Google Calendar
- **From:** Assylkhan, Sharpy CEO

```text
Every weekday at 18:00, go through today’s calls on my calendar. Add each call’s notes from Granola to Notion, and send my cofounder the decisions and next steps in Slack.
```

### [An investor list with first lines written](https://getsharpy.com/automations#investor-list-with-first-lines)

Ten investors a week who fit your round, each with a first line written for them.

- **For:** Founders
- **When:** Mondays at 9:00
- **Apps:** Notion
- **Needs:** Treg, an MCP server for search, people and company data
- **From:** Assylkhan, Sharpy CEO

```text
Every Monday at 9:00, find ten investors through Treg who led rounds at my stage in my market in the last year. Add them to my investor list in Notion with why each one fits and a personal first line for my email to them. Never send anything.
```

## Founders

Investors, hiring, customers and the product reach you in the same inbox. With these setups Sharpy keeps the follow-ups, notes and updates moving while you build. All of them, and the quiz: https://getsharpy.com/automations/founders

### [A running draft of the investor update](https://getsharpy.com/automations/founders#running-investor-update)

By the end of the month the update is written, a week at a time.

- **For:** Founders
- **When:** Fridays at 16:00
- **Apps:** Linear, GitHub, Slack, Notion

```text
Every Friday at 16:00, add this week to the draft of my monthly investor update in Notion: what shipped in Linear and GitHub, the numbers I posted in Slack, and what we need help with. Don’t send it.
```

### [Investors who went quiet](https://getsharpy.com/automations/founders#investor-follow-up)

A follow-up in your voice, ready to send, when an investor hasn’t answered.

- **For:** Founders
- **When:** When an investor hasn’t replied in 5 days
- **Apps:** Gmail

```text
When an investor hasn’t replied to my email in 5 days, draft a short follow-up in my voice that adds one new thing, and put it on my list. Only investors.
```

## Investors

Decks land in your inbox, founders fill your calendar and every call leaves a memo to write. With these setups, for VCs and angels, Sharpy reads your mail, calendar and notes and does the writing. You decide what goes out. All of them, and the quiz: https://getsharpy.com/automations/investors

### [Pitch emails read against your thesis](https://getsharpy.com/automations/investors#pitch-decks-against-thesis)

Five lines on each pitch that lands in your inbox, scored against your thesis, on your list.

- **For:** Investors
- **When:** When a pitch email arrives
- **Apps:** Gmail

```text
When an email arrives that pitches me a company, read it and the deck when you can open it. Write five lines against my thesis: what they do, the round, traction, where it fits and where it doesn’t. Put it on my list. Never reply to the founder. If you don’t know my thesis yet, ask me before you create this.
```

### [A memo after every founder call](https://getsharpy.com/automations/investors#founder-call-memos)

A memo in your deal notes for each founder you spoke with, written the same day.

- **For:** Investors
- **When:** Weekdays at 18:00
- **Apps:** Granola, Notion, Google Calendar

```text
Every weekday at 18:00, for each call I had today with a founder, write a memo in my deal notes in Notion from the Granola notes: the company, the round, what I liked, the risks and what I promised them.
```

### [Founders you met and haven’t written to](https://getsharpy.com/automations/investors#founders-not-followed-up)

Each Monday, a follow-up drafted for every founder you met last week and haven’t written to.

- **For:** Investors
- **When:** Mondays at 9:00
- **Apps:** Google Calendar, Gmail

```text
Every Monday at 9:00, look at last week’s meetings with founders on my calendar. Check my sent mail for a follow-up to each one, and draft a follow-up for every founder I haven’t written to. Put the drafts on my list.
```

### [Portfolio updates in one digest](https://getsharpy.com/automations/investors#portfolio-updates-digest)

One digest of your portfolio’s updates: revenue, runway, hires and the asks, with the asks on your list.

- **For:** Investors
- **When:** Fridays at 16:00
- **Apps:** Gmail

```text
Fridays at 16:00, read the update emails from my portfolio companies since the last digest and write one digest: revenue, runway, hires and asks for help. Put each ask on my list.
```

### [Who you’re about to meet](https://getsharpy.com/automations/investors#who-you-are-about-to-meet)

Fifteen minutes before you meet someone new: who they are, how you’re connected and what you last talked about.

- **For:** Investors, Founders, Sales and BD
- **When:** 15 minutes before each meeting
- **Apps:** Google Calendar, Gmail

```text
15 minutes before I meet someone new, tell me who they are, how we’re connected and what we last talked about.
```

### [Intro requests, drafted as double opt-ins](https://getsharpy.com/automations/investors#intro-requests-double-opt-in)

The double opt-in email to the person a founder wants to meet, written and waiting for you.

- **For:** Investors
- **When:** When an intro request arrives in Gmail or Slack
- **Apps:** Gmail, Slack

```text
When a founder asks me for an intro in Gmail or Slack, draft the double opt-in email to the person they want to meet, with two lines on the company, and put it on my list. Never send it.
```

### [Where every deal stands](https://getsharpy.com/automations/investors#deal-pipeline-friday)

The companies you spoke with, where each one stands and what you owe them.

- **For:** Investors
- **When:** Fridays at 17:00
- **Apps:** Google Calendar, Gmail, Notion

```text
Fridays at 17:00, list the companies I talked to since the last list, where each one stands and what I owe each founder, from my calendar, mail and Notion.
```

## Engineers

You run Claude Code or Codex in three terminals and review what they open. With these setups Sharpy hands small issues and code debt to your agents, tells you when one waits on you and keeps your review queue short. All of them, and the quiz: https://getsharpy.com/automations/engineers

### [A coding agent is waiting on you](https://getsharpy.com/automations/engineers#coding-agent-waiting)

One line on what your Claude Code or Codex session needs, and what Sharpy would answer.

- **For:** Engineers
- **When:** When a coding agent stops to ask you
- **Apps:** Claude Code, Codex

```text
When one of my Claude Code or Codex sessions stops to ask me something, read what it asks and what it did last, and tell me in one line what it needs and what you would answer.
```

### [Your review queue each morning](https://getsharpy.com/automations/engineers#review-queue-morning)

The pull requests waiting on your review, oldest first, one line each.

- **For:** Engineers
- **When:** Weekdays at 9:00
- **Apps:** GitHub

```text
Weekdays at 9:00, list the pull requests in GitHub waiting for my review, oldest first, with one line on what each one changes.
```

### [Small issues handed to a coding agent](https://getsharpy.com/automations/engineers#small-issues-to-coding-agent)

A pull request for each small issue assigned to you, opened before you get to it.

- **For:** Engineers
- **When:** When an issue is assigned to you in Linear
- **Apps:** Linear, GitHub, Claude Code

```text
When a new issue is assigned to me in Linear, decide if it is small enough for Claude Code to do alone. If it is, have Claude Code do it in its repository and open a pull request. Tell me which ones you started. Never merge.
```

### [Incident threads, summed up](https://getsharpy.com/automations/engineers#incident-thread-summary)

What broke, who is on it and the last deploys, when someone pulls you into an incident.

- **For:** Engineers
- **When:** When someone mentions you in #incidents
- **Apps:** Slack, GitHub

```text
When someone mentions me in #incidents in Slack, read the thread and the latest merged pull requests in GitHub, and tell me what broke, who is on it and what changed last.
```

### [What you shipped this week, drafted](https://getsharpy.com/automations/engineers#weekly-shipped-update)

Your weekly update for the team, written from GitHub and Linear, ready for your yes.

- **For:** Engineers, Founders
- **When:** Fridays at 16:00
- **Apps:** GitHub, Linear, Slack

```text
Every Friday at 16:00, collect what I shipped this week from GitHub and Linear and draft my update for #team in Slack. Show me the draft before it goes out.
```

## Growth and marketing

You watch rankings, AI answers, threads to reply to and the weekly numbers. The Sharpy team runs four of these setups for getsharpy.com every week, and you can copy them for your site. All of them, and the quiz: https://getsharpy.com/automations/growth

### [Last week in Search Console](https://getsharpy.com/automations/growth#search-console-monday)

Clicks, the pages that moved and the new queries, posted for your team.

- **For:** Growth and marketing
- **When:** Mondays at 9:00
- **Apps:** Google Search Console, Slack

```text
Mondays at 9:00, read my site’s numbers in Search Console since the last report: clicks, the pages that moved and the queries that are new. Post it in #marketing in Slack.
```

### [Mentions worth a reply](https://getsharpy.com/automations/growth#mentions-worth-a-reply)

New posts that name you or your competitors, with the ones worth answering on top.

- **For:** Growth and marketing, Founders
- **When:** Weekdays at 9:00
- **Apps:** The web

```text
Weekdays at 9:00, search the web for new posts and articles that mention my product or my competitors, and tell me which ones deserve a reply and why.
```

### [A changelog post from what shipped](https://getsharpy.com/automations/growth#changelog-from-what-shipped)

A changelog draft and a short post for X, from the week’s merged work.

- **For:** Growth and marketing
- **When:** Fridays at 15:00
- **Apps:** GitHub, Linear

```text
Every Friday at 15:00, turn what shipped this week in GitHub and Linear into a draft changelog post and a short post for X. Put both on my list. Never post anything.
```

## Sales and BD

You have calls to log, follow-ups to send, a CRM to keep current and leads in four apps. With these setups Sharpy updates the CRM, briefs you before each call and drafts every follow-up. The conversations stay yours. All of them, and the quiz: https://getsharpy.com/automations/sales

### [The CRM updated after every sales call](https://getsharpy.com/automations/sales#crm-after-sales-calls)

Each deal in HubSpot updated from the call notes, and the follow-up email drafted.

- **For:** Sales and BD
- **When:** Weekdays at 18:00
- **Apps:** Granola, HubSpot, Gmail, Google Calendar

```text
Every weekday at 18:00, for each sales call I had today, take the notes from Granola, update the deal in HubSpot with the next step and draft the follow-up email for me to send.
```

### [Prospects who stopped answering](https://getsharpy.com/automations/sales#prospect-follow-up)

A follow-up with one new reason to talk, drafted when a prospect goes quiet.

- **For:** Sales and BD
- **When:** When a prospect hasn’t replied in 3 days
- **Apps:** Gmail

```text
When a prospect hasn’t replied to my email in 3 days, draft a short follow-up that adds one new thing, and put it on my list. Only prospects.
```

### [A brief before each sales call](https://getsharpy.com/automations/sales#brief-before-sales-call)

The company, the people on the call, your last emails and the open deal, half an hour before.

- **For:** Sales and BD
- **When:** 30 minutes before each meeting
- **Apps:** Google Calendar, Gmail, HubSpot

```text
30 minutes before a call with a prospect, tell me about the company, the people on the call, our last emails and the open deal in HubSpot.
```

### [Deals with no activity in two weeks](https://getsharpy.com/automations/sales#deals-gone-quiet)

The deals that stalled, each with a nudge drafted.

- **For:** Sales and BD
- **When:** Mondays at 9:00
- **Apps:** HubSpot, Gmail

```text
Mondays at 9:00, find the deals in HubSpot with no activity for 14 days and draft a short nudge to the contact on each. Put the drafts on my list.
```

### [Inbound leads answered with two times](https://getsharpy.com/automations/sales#inbound-lead-reply)

Research on each new lead and a reply that offers two free times from your calendar.

- **For:** Sales and BD
- **When:** When a lead emails you
- **Apps:** Gmail, Google Calendar

```text
When an email from a new lead arrives, research the company, tell me if it fits who we sell to, and draft a reply that offers two times this week when my calendar is free. Put it on my list.
```

### [People you met in person, into the CRM](https://getsharpy.com/automations/sales#after-in-person-meeting-crm)

The person in HubSpot with the meeting on record, and a thank-you note drafted.

- **For:** Sales and BD
- **When:** After an in-person meeting ends
- **Apps:** Google Calendar, HubSpot, Gmail

```text
After an in-person meeting ends, add the people from the invite to HubSpot with the meeting on their record, and draft a thank-you email for me to finish.
```

### [WhatsApp and LinkedIn messages from prospects](https://getsharpy.com/automations/sales#whatsapp-and-linkedin-leads)

Prospects’ chats from WhatsApp, Telegram and LinkedIn on your list, with an answer drafted.

- **For:** Sales and BD
- **When:** Every 15 minutes
- **Apps:** Beeper
- **Needs:** Beeper, Beeper Desktop’s MCP server, for WhatsApp, Telegram and LinkedIn chats

```text
Every 15 minutes, read my new WhatsApp, Telegram and LinkedIn messages through Beeper, and put the ones from prospects on my list with an answer drafted. Never send anything.
```

## Recruiting

Applications, interviews, scorecards and quiet candidates fill your week. With these setups Sharpy sorts what arrives, briefs you before each interview and drafts every follow-up. You decide on people. All of them, and the quiz: https://getsharpy.com/automations/recruiting

### [Applications scored against the role](https://getsharpy.com/automations/recruiting#applications-scored)

Three lines on each strong applicant, on your list, as applications arrive.

- **For:** Recruiting
- **When:** When an application email arrives
- **Apps:** Gmail

```text
When an application email arrives from my applicant tracking system or LinkedIn Jobs, read the application and the CV when you can open it, score it against the role, and put the strong ones on my list with three lines on why.
```

### [Scorecards written after interviews](https://getsharpy.com/automations/recruiting#interview-scorecards)

A scorecard against the role’s criteria for each interview, in your notes the same day.

- **For:** Recruiting
- **When:** Weekdays at 18:00
- **Apps:** Granola, Notion, Google Calendar

```text
Every weekday at 18:00, for each interview I had today, write a scorecard in Notion from the Granola notes, against the role’s criteria, with what we still need to learn.
```

### [A brief before each interview](https://getsharpy.com/automations/recruiting#interview-prep)

The candidate’s background, what earlier interviewers flagged and the questions still open.

- **For:** Recruiting
- **When:** 15 minutes before each interview
- **Apps:** Google Calendar, Gmail, Notion

```text
15 minutes before an interview, tell me the candidate’s background, what earlier interviewers flagged and the questions nobody has asked yet.
```

### [Candidates who went quiet](https://getsharpy.com/automations/recruiting#candidate-follow-up)

A short follow-up in your voice when a candidate hasn’t answered your outreach.

- **For:** Recruiting
- **When:** When a candidate hasn’t replied in 4 days
- **Apps:** Gmail

```text
When a candidate hasn’t replied to my outreach in 4 days, draft a short follow-up in my voice and put it on my list. Only candidates.
```

### [Ten candidates a week, with first lines](https://getsharpy.com/automations/recruiting#sourcing-with-first-lines)

Ten people who fit the role, each with a personal first line for your outreach.

- **For:** Recruiting
- **When:** Mondays at 9:00
- **Apps:** Notion
- **Needs:** Treg, an MCP server for search, people and company data

```text
Every Monday at 9:00, find ten people through Treg who fit the role I’m hiring for, add them to my candidate list in Notion and draft a personal first line to each. Never send anything.
```

### [Where every candidate stands](https://getsharpy.com/automations/recruiting#hiring-pipeline-status)

Each candidate’s stage, who is waiting on you and which offers are out.

- **For:** Recruiting
- **When:** Fridays at 16:00
- **Apps:** Gmail, Google Calendar

```text
Fridays at 16:00, write where each candidate stands, who is waiting on me and which offers are out, from my mail and calendar.
```

### [Candidates’ times, answered](https://getsharpy.com/automations/recruiting#interview-time-replies)

When a candidate sends the times that work, a reply that confirms one is waiting for you.

- **For:** Recruiting
- **When:** When a candidate replies with times
- **Apps:** Gmail, Google Calendar

```text
When a candidate replies with times that work for an interview, check my calendar and draft a reply that confirms the first time I’m free. Put it on my list.
```

## Ops and finance

Invoices, receipts, renewals and the Stripe numbers sit in mail, sheets and chat. With these setups Sharpy logs what arrives, flags what is due and tells you what is stuck. You do the paying. All of them, and the quiz: https://getsharpy.com/automations/ops

### [Invoices logged as they arrive](https://getsharpy.com/automations/ops#invoices-to-sheet)

Each invoice in your bills sheet, and the payment on your list for its due date.

- **For:** Ops and finance
- **When:** When an invoice arrives in Gmail
- **Apps:** Gmail, Google Sheets

```text
When an invoice arrives in Gmail, add it to my bills sheet in Google Sheets with the vendor, amount and due date, and put the payment on my list for its due date.
```

### [Bills due and payments that failed](https://getsharpy.com/automations/ops#bills-due-this-week)

What you owe this week and the customer payments that failed in Stripe.

- **For:** Ops and finance
- **When:** Mondays at 9:00
- **Apps:** Google Sheets, Stripe

```text
Mondays at 9:00, list the bills due before the next report from my bills sheet, and the customer payments that failed in Stripe since the last one.
```

### [Receipts into the expenses sheet](https://getsharpy.com/automations/ops#receipts-to-expenses)

This week’s receipts in your expenses sheet with an amount and a category.

- **For:** Ops and finance
- **When:** Fridays at 16:00
- **Apps:** Gmail, Google Sheets

```text
Every Friday at 16:00, find this week’s receipts in Gmail and add each one to my expenses sheet in Google Sheets with the amount, the vendor and a category.
```

### [Renewals before the notice period ends](https://getsharpy.com/automations/ops#renewals-and-notice-periods)

A task with the deadline when a contract renews or a price goes up.

- **For:** Ops and finance
- **When:** When a renewal email arrives
- **Apps:** Gmail

```text
When an email about a contract renewal or a price change arrives, put a task on my list for the last day I can cancel or answer, with the notice period and the amount.
```

### [What’s blocked, posted each morning](https://getsharpy.com/automations/ops#blocked-work-in-ops)

A short list in #ops of what is stuck and who can move it.

- **For:** Ops and finance
- **When:** Weekdays at 9:00
- **Apps:** Slack, Asana

```text
Every weekday at 9:00, read #ops in Slack and the overdue tasks in Asana, and post a short list in #ops of what is blocked and who can unblock it.
```

### [Stripe payouts checked against the bank](https://getsharpy.com/automations/ops#stripe-payouts-check)

The payouts that don’t match what your bank says arrived.

- **For:** Ops and finance
- **When:** Mondays at 9:00
- **Apps:** Stripe, Gmail

```text
Every Monday at 9:00, compare last week’s Stripe payouts with the deposit emails from my bank in Gmail, and tell me which ones don’t match.
```

## What a setup may use

Triggers in the build people download (0.16.0): a schedule (every 15 minutes at the shortest; a watch that only reads may look every 5), before a meeting, after an in-person meeting, when someone hasn’t replied, when something arrives in Gmail, Slack, Linear, Jira or Asana, when a coding agent stops to ask you something, and when a new task mentions words you give. An automation reads your connected apps, your own MCP servers and the web, and changes only the apps on its card. Sharpy runs it on your Mac, while the Mac is awake and Sharpy is open.

## License

MIT. Copy, change and share the setups.
