# Freelancing Skills: 19 agent skills for freelancers who want winning proposals, a fair hourly rate, clear quotes and scope, safer contracts and invoices that get paid

**Freelancing Skills is a free, open-source collection of 19 agent skills for freelancers: write proposals and cover letters, calculate your hourly rate, quote a project, write a scope of work, review a contract, handle scope creep, chase unpaid invoices and turn clients into retainers. Each skill is a SKILL.md file that teaches an agent the order of work, the traps and the checks for one real freelance job, and makes it ask before it sends anything for you. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/freelancing-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/freelancing-skills/actions/workflows/ci.yml) [![Skills: 19](https://img.shields.io/badge/skills-19-0c6b4e.svg)](#all-19-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/freelancing-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills help with process and wording. They are not legal, tax or financial advice. Contract, tax and late payment rules differ by country, so confirm them with a qualified professional where you work.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/freelancing-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/freelancing-skills --skill freelance-proposal-writer
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/freelancing-skills
/plugin install freelancing-skills@freelancing-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 19 skills

| Skill | What it does |
| --- | --- |
| [client-discovery-call](skills/client-discovery-call/SKILL.md) | Prepares a freelancer for a discovery call with a prospective client, with quick research beforehand, a timed 30-minute agenda, the questions to ask about goals, budget, decision makers and deadlines, and a follow-up summary email that leads to a proposal. |
| [client-dispute-resolution](skills/client-dispute-resolution/SKILL.md) | Helps a freelancer handle a difficult or unhappy client calmly, by separating facts from feelings, checking the scope and messages, choosing between a fix, a partial refund, a compromise or ending the project, and writing replies that lower the heat. |
| [client-email-writer](skills/client-email-writer/SKILL.md) | Writes clear, calm client emails and messages for everyday freelance work, including weekly status updates, asking for feedback or missing materials, reporting a delay, apologizing for a mistake, following up with a client who stopped responding and saying no politely. |
| [client-onboarding-kickoff](skills/client-onboarding-kickoff/SKILL.md) | Sets up a new freelance project after the client says yes, with a welcome email, a client onboarding checklist of access and materials to collect, safe handling of logins, a kickoff meeting agenda and agreed communication rules. |
| [direct-client-outreach](skills/direct-client-outreach/SKILL.md) | Plans lawful, respectful outreach to find freelance clients outside marketplaces, choosing a narrow target list, researching each business, writing short personal cold emails and at most a couple of follow-ups, and honoring opt-outs and anti-spam rules. |
| [freelance-contract-review](skills/freelance-contract-review/SKILL.md) | Reads a freelance or client contract clause by clause and flags what is missing, one-sided or unclear, covering payment terms, ownership of work, termination and kill fees, liability, confidentiality, non-compete and disputes, with plain-language questions to raise before signing. |
| [freelance-profile-optimizer](skills/freelance-profile-optimizer/SKILL.md) | Reviews and rewrites a freelancer's marketplace or website profile, including headline, overview or bio, services, portfolio picks, skills tags and rate, so it speaks to one type of client, uses the words they search and backs every claim with proof. |
| [freelance-proposal-writer](skills/freelance-proposal-writer/SKILL.md) | Writes a short, specific freelance proposal or cover letter for one job post, built around the client's problem, proof that you have solved it before, answers to every screening question, a clear first step and a price or a path to one. |
| [freelance-rate-calculator](skills/freelance-rate-calculator/SKILL.md) | Works out a freelancer's floor hourly rate from real living and business costs, tax set-aside and billable hours, then a target rate, day rate and minimum project size, and explains when to charge by the hour, by the project or by value. |
| [invoice-payment-follow-up](skills/invoice-payment-follow-up/SKILL.md) | Prepares a complete freelance invoice and a polite, firm sequence of payment reminders for late or unpaid invoices, from a friendly nudge to pausing work and a final notice, with a log of every step and the options if the client still does not pay. |
| [job-post-screening](skills/job-post-screening/SKILL.md) | Screens a freelance job post or a new client before you spend time or bid credits on it, scoring fit, budget realism, client signals and scam warning signs, and ends with bid, ask first, or skip. |
| [portfolio-case-study](skills/portfolio-case-study/SKILL.md) | Turns a finished freelance project into a short portfolio case study with the client's problem, the approach, the work and a measured or honest result, ready for a website, a marketplace portfolio or a proposal link, and checks permission to show it. |
| [project-estimate-and-quote](skills/project-estimate-and-quote/SKILL.md) | Breaks a freelance project into tasks, estimates each with a low and high range, adds named risk buffers and turns the result into a clear quotation with options, payment milestones and a validity date. |
| [project-handoff-offboarding](skills/project-handoff-offboarding/SKILL.md) | Closes a freelance project cleanly with a final delivery checklist, handover notes the client can use without the freelancer, transfer of files, accounts and licenses, removal of access, a final invoice and a close-out message that invites a review and future work. |
| [rate-increase-notice](skills/rate-increase-notice/SKILL.md) | Plans and writes a rate increase for existing freelance clients, deciding who gets the new rate, when, and with how much notice, then drafting a short, confident rate increase letter and replies for clients who push back. |
| [retainer-proposal](skills/retainer-proposal/SKILL.md) | Turns a finished freelance project into repeat or ongoing work by spotting the next need, then designing and pitching a monthly retainer or support plan with clear hours or deliverables, rollover rules, response times and an exit clause. |
| [scope-change-request](skills/scope-change-request/SKILL.md) | Handles scope creep on a freelance project by checking each new client request against the agreed scope, then writing a friendly change request with the extra price, time and effect on deadlines, or a swap for something already planned. |
| [scope-of-work-document](skills/scope-of-work-document/SKILL.md) | Turns a client conversation into a written scope of work with goals, deliverables, exclusions, acceptance criteria, revision limits, responsibilities and a timeline, so both sides agree what done means before work starts. |
| [testimonial-referral-request](skills/testimonial-referral-request/SKILL.md) | Asks happy clients for testimonials, marketplace reviews and referrals at the right moment, with guided questions that produce specific, believable quotes, honest rules on consent and incentives, and a simple way to track who was asked. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| I send proposals every day and almost nobody replies | [freelance-proposal-writer](skills/freelance-proposal-writer/SKILL.md) |
| I have no idea how much to charge per hour | [freelance-rate-calculator](skills/freelance-rate-calculator/SKILL.md) |
| The client keeps adding small extras for free | [scope-change-request](skills/scope-change-request/SKILL.md) |
| My invoice is three weeks overdue and the client is silent | [invoice-payment-follow-up](skills/invoice-payment-follow-up/SKILL.md) |
| A client sent me a contract and I do not understand half of it | [freelance-contract-review](skills/freelance-contract-review/SKILL.md) |
| Is this job post a scam or worth my bid? | [job-post-screening](skills/job-post-screening/SKILL.md) |

## Who it is for

For freelancers in any field, from developers and designers to writers, virtual assistants and bookkeepers, whether they are new and winning a first client or experienced and tired of scope creep and late payments. You get proposals written around the client's problem, a rate built from your real costs, quotes and scopes that hold up, contract questions worth raising, calm replies for hard moments, and a plan for turning one project into steady work. The agent drafts and checks; you decide and send.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the freelance-proposal-writer skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### How do I calculate my freelance hourly rate?

Add your monthly personal needs, business costs and savings, gross that up for the tax you must set aside, and divide by the hours you can really bill in a year, which is always fewer than the hours you work. That gives a floor rate; your asking rate sits above it and is checked against what freelancers with similar proof charge.

### How do I write a freelance proposal that gets replies?

Open with the client's problem in their words, then your closest proof, a short plan specific to the job, one smart question, and a clear next step with a price or a priced first milestone. Keep it short, follow any instruction in the post, and answer every screening question.

### How do I stop scope creep as a freelancer?

Agree a written scope with checkable deliverables, an out-of-scope list and counted revision rounds before you start. When a new request arrives, compare it to the scope and offer the client a choice: add it for a price and a new date, swap it for something planned, or move it to a later phase.

### What should I do if a client does not pay my invoice?

Check the invoice reached the person who pays, then follow up politely in writing on a planned schedule, ask for an expected payment date, and pause work if your agreement allows it. If that fails, options such as the platform's dispute process, mediation or small claims depend on where you are and have deadlines, so check local rules or ask a lawyer.

### Do I need a contract for small freelance jobs?

A short written agreement helps even for small jobs, because it records the scope, price, payment terms and who owns the work. On a marketplace the platform's terms cover much of this, and for larger or unusual work a lawyer in your country should review the contract.

### Is it legal to send cold emails to find freelance clients?

It depends on the country of the sender and the recipient: some places allow relevant messages to business addresses with a clear opt-out, and others require prior consent. Read your regulator's guidance, identify yourself honestly, write only to published business contacts and stop when someone asks.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/freelancing-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
