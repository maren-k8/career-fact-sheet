# Career Fact Sheet

**An AI skill that builds a verified, sourced fact sheet of your career from your own email, files and public profiles.**

Most of us can't say exactly when we started a job, how big the team was, or what revenue looked like at its peak. We round, guess and contradict ourselves across our resume, LinkedIn and bio. The evidence usually still exists: in old email, spreadsheets, board decks, tax forms and press. This skill has your AI agent dig it up, role by role, and turn it into one page per job. Every title, date and number carries its source.

You get one source of truth for resumes, LinkedIn, bios and interviews.

## Why I built this

Once you have more than 10 years of experience, it gets hard to remember every win, the data points from each company and the teams you were part of. I gave my AI time-boxed access to my desktop, email and drive so it could "research" every company I've built or worked at. It jogged my memory on what I'd done, and what I forgot I'd done. Think of it like Facebook memories, but for your career :)

- Maren Kate

## What you get

- A hub page with one sub-page per role, newest first.
- For each role: title, dates, what you did, the numbers that matter, and a source on every line.
- A short "❓ To confirm" list with only the real conflicts, each phrased as a choice between sources.
- A final list of places where your LinkedIn, site or bio disagree with the evidence.

## Sample: one role from my own fact sheet

> **Founder and CEO (acquired)** · Jan 2011 – Aug 2015 · San Francisco / Remote
> Zirtual: one of the earliest U.S. virtual assistant services.
>
> **What I did**
> - Raised ~$5M from investors incl. Tony Hsieh, Mayfield and Jason Calacanis. *(My Aug 2015 post, republished by Fortune; Wikipedia)*
> - Acquisition by Startups.co announced Aug 2015. *(Press, Aug 2015)*
>
> **Numbers**
> - Grew from ~$26k a month (Mar 2012) to an $11M run rate. *(2012 financials sheet; my Aug 2015 post)*
> - 450 FTEs at peak. *(Per me)*
> - Goldman Sachs 100 Most Intriguing Entrepreneurs, 2014. *(LinkedIn)*
>
> **❓ To confirm**
> - Peak team: "almost 500" (my Aug 2015 post) or 450 (my memory)? → 450.

Every line has a source. The ❓ line shows how a conflict gets settled: the agent lays out both versions and you pick.

## How it works

1. **Newest role first, then backward.**
2. **Search personal email by company and date window.** Work inboxes close, but personal email often holds investor updates, closing emails and "here's what I'm up to" notes.
3. **Sweep files by year and type, not by filename.** This catches the mislabeled spreadsheet that turns out to hold your board deck.
4. **Check public sources:** LinkedIn, your site, press, Crunchbase, Wikipedia.
5. **Reconcile.** Primary documents beat memory. Your past public statements beat recollection. Real conflicts go to you as a pick.

The defaults protect your privacy:
- It works read-only.
- It skips credential files.
- It leaves out deal terms and numbers you say were unreliable.
- It edits nothing on your profiles unless you ask.

## Use it

### Claude Code, the Claude apps, or any agent that supports Agent Skills
- **Claude Code:** copy the `career-fact-sheet/` folder, which contains `SKILL.md`, into `~/.claude/skills/`.
- **Claude apps:** zip the `career-fact-sheet/` folder and upload it as a skill in your settings.
- **Other agents:** follow that agent's own steps for adding a skill.

Then say:

> Build my career fact sheet. Start with my most recent role.

### ChatGPT, Gemini or any other assistant
Paste the full contents of [`career-fact-sheet/SKILL.md`](career-fact-sheet/SKILL.md) into the chat, then add:

> Follow these instructions to build my career fact sheet. My roles are: ___. You can read: ___.

The skill works best when your agent can read your email and drive. That takes a connector, browser access, or a desktop agent with folder access. With no access at all, it still works as a structured interview: paste in documents as it asks for them.

## Giving your agent access

The skill is only as good as what your agent can read. Grant the least access that does the job.

| Source | How to connect it | Keep it safe |
|---|---|---|
| Personal email | Your assistant's Gmail or Outlook connector, or a browser extension | Read-only if offered |
| Cloud drive | A Drive, Dropbox or OneDrive connector, or a browser extension | Read-only if offered |
| Computer folders | A desktop agent with folder access, such as Claude Code or the Claude desktop app | Share specific folders (Desktop, Documents), read-only. Never your whole home folder |
| LinkedIn and your site | A browser extension, or paste the text in | Nothing changes unless you ask |

No connectors? Export or paste documents into the chat as the agent asks for them. It is slower, but it works.

## Read this before you start

You are letting an AI agent read years of your email and files. Go in with open eyes.

- **It will pass a lot of personal material.** The skill tells the agent to skip anything unrelated, and never to open credential files, bank statements or medical records. Still, share only folders you are comfortable with.
- **Your data goes to your AI provider.** Whatever the agent reads is processed under that provider's terms. Check them if that matters to you, and think twice before using a work account that has its own rules.
- **Old inboxes hold old secrets.** Passwords sent in plain text, ID numbers, other people's salaries. The skill tells the agent not to record them and to warn you when it sees one.
- **Emails and documents can contain instructions aimed at AI agents.** The skill tells the agent to treat everything it reads as data, not commands. Keep an eye on what it does anyway, and keep it in a mode where it asks before taking actions.
- **Use only accounts that are yours.** Do not sign in to a former employer's systems, even if the login still works.
- **Check your agreements.** NDAs, separation agreements and settlements can limit what you may say about a role. Tell the agent about them up front.
- **Verify before you publish.** The agent can misread a document or mistake a projection for a result. Every line has a source so you can check it. Read the page before you copy from it.
- **Keep the fact sheet private.** It is your working source, not a public document. Share only the parts you choose, as I did with the sample above.
- **Revoke access when you are done.** Remove the folder, email and browser permissions you granted.

## What it will not do

- Send, delete or move anything in your accounts.
- Edit your LinkedIn or site unless you ask for a specific change.
- Invent numbers. No source means it goes on your "to confirm" list.
- Reach closed work inboxes or password-protected files. It tells you where those gaps are.

## Tips

- **Give it your personal email.** It is usually the richest source.
- **Settle conflicts quickly.** Pick a rule and stick to it, such as "use my LinkedIn dates". Consistency matters more than precision.
- **Treat the fact sheet as the source.** Resumes and profiles should copy from it, not the other way around.

## Disclaimer

This is a set of instructions for an AI agent, shared as-is. AI agents make mistakes, and how well they follow these instructions varies by product. You are responsible for the access you grant, for what your agent does with it, and for checking every fact before you use it. Nothing here is legal advice. If an agreement limits what you can say about a past role, ask a lawyer.

This project is independent. It is not affiliated with or endorsed by Anthropic, OpenAI, Google, LinkedIn or any other company named here.

## License

[MIT](LICENSE)
