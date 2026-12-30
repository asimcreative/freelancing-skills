---
name: project-estimate-and-quote
description: Breaks a freelance project into tasks, estimates each with a low and high range, adds named risk buffers and turns the result into a clear quotation with options, payment milestones and a validity date. Use when someone needs a quote, estimate, quotation template, price breakdown or fixed-price bid for a client project, asks how to estimate a freelance project or how long it will take, or wants to offer good, better and best packages.
license: MIT
---

# Freelance Project Estimate and Quote

A quote is a promise. A wrong one costs the freelancer unpaid weeks or costs the client trust. Good estimates come from breaking the work down until each piece is small enough to judge, being honest about what is unknown, and writing the assumptions into the quote so the price only holds for the work described.

## Before estimating

Confirm with the user:

- The client's goal and the list of deliverables as the client described them.
- What the client will provide (content, logins, brand files, data) and by when.
- The deadline, and whether it is fixed (an event, a launch) or a wish.
- The user's target hourly rate. If they have none, run the freelance-rate-calculator skill first.
- Whether the client asked for a single price, a range, or options.

If key facts are missing, the first output is a short list of questions for the client, not a number.

## Break the work down

List tasks under phases. Every task should be something the user can picture doing in a day or less. A task estimated at more than about two days usually hides several tasks.

Always include the work people forget:

- Discovery and kickoff call
- Setup: accounts, environments, tools, file structure
- Client feedback rounds and the revisions they cause
- Testing on the devices, browsers or formats that matter
- Project management: messages, status updates, calls
- Handover: documentation, training, final files
- Fixes after launch inside the warranty period, if offered

## Estimate with ranges

For each task, write a low estimate (everything goes smoothly) and a high estimate (the usual problems happen). Do not use the impossible best case.

```text
Task                              Low h   High h   Notes
Kickoff + requirements             2       3
Design 3 page layouts             10      16       2 revision rounds
Build pages                       14      22       content supplied by client
Contact form + email setup         2       5       depends on hosting access
Testing (3 browsers, 2 phones)     3       5
Handover video + guide             2       3
Project communication              4       6       about a tenth of the rest
Total                             37      60
```

Hypothetical figures. To price it, take a point between low and high based on how well the user knows this kind of job: closer to high for a new type of project or an unknown client, closer to the middle for repeat work they have done many times. For example, at a hypothetical target rate of 40 an hour, 37 to 60 hours is 1,480 to 2,400. For a job type the user has done a few times, pricing at 52 hours gives 2,080 before any risk line.

## Add buffers for real risk

Add a separate risk line, not hidden padding, when:

- The user depends on a third party (a hosting company, an outside API, another contractor).
- The client has not supplied content yet.
- The technology or subject is new to the user.
- Decision makers are many, or unclear.

Name the risk in the quote's assumptions so the client understands the price.

## Write the quotation

```text
QUOTATION  [number]          Date: [date]     Valid until: [date]
For: [client name, company]
From: [user's business name and contact]

Project: [one-line goal]

What is included
1. [Deliverable] - [short description]
2. ...

Not included
- [Common requests that are out of scope]

Assumptions
- Client provides [content/logins] by [date]
- Up to [N] rounds of revisions per deliverable
- [Risk named above]

Price
[Fixed price or range, currency stated]
[Taxes: state whether included, as required where the user is registered]

Payment
- [Deposit share] before work starts
- [Milestone share] on [milestone]
- Balance on delivery, before final files are handed over

Timeline
[Start date depends on deposit and client materials]
[Milestones with dates or durations]

Next step
[How to accept: sign, reply, pay deposit]
```

The deposit and milestone shares are the user's choice. Upfront deposits are common in freelance work, but there is no single standard figure, so ask the user what they want.

## Offering options

Three options often help a client decide: a basic version that solves the core problem, a recommended version, and a fuller version. Rules:

- Each option is a real, complete package, not a decoy.
- The difference between options is in deliverables, not in effort or quality.
- Put the recommended option in the middle and say why it is recommended.

## Checks before sending

- [ ] Every deliverable in the client's request appears in "included" or "not included".
- [ ] Revisions are limited and counted.
- [ ] The currency, taxes and validity date are stated.
- [ ] Payment is tied to milestones, not only to the end.
- [ ] The timeline starts from the deposit and materials, not from today.
- [ ] The total matches the sum of the lines.

Present the estimate sheet and the quotation draft to the user. Point out the riskiest assumptions. The user decides the final price. Do not send the quote, or create an offer on a platform, without the user's OK.
