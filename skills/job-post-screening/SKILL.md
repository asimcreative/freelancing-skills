---
name: job-post-screening
description: Screens a freelance job post or a new client before you spend time or bid credits on it, scoring fit, budget realism, client signals and scam warning signs, and ends with bid, ask first, or skip. Use when someone asks whether a job is worth applying to, whether a client is legit or a scam, how to spot freelance job scams or fake clients, why a post feels off, or which of several posts to bid on first.
license: MIT
---

# Freelance Job Post Screening and Scam Check

Most wasted freelance time is spent on jobs that were never a good fit: budgets that cannot cover the work, clients who never hire, and scams dressed as jobs. A five-minute screen before writing a proposal saves hours. This skill gives a verdict with reasons the user can check.

## Inputs to collect

- The full post text and the title.
- Everything the platform shows about the client: account age, payment verification, total spent, hire rate, number of jobs posted, reviews from past freelancers, location, and any notes like "last viewed".
- How many proposals have already been sent, if shown.
- The user's own rate, skills and current workload.

If the job came by email or a social message instead of a platform, ask for the sender's details and how they found the user.

## Score the job on four questions

Rate each as good, unclear or bad, and write one line of reason.

**1. Is it my kind of work?** The core task must match what the user does well today, not what they hope to learn. One unfamiliar tool in a familiar job is fine. A whole new field is not.

**2. Can the budget pay for it?** Estimate the hours the described work really takes (use the project-estimate-and-quote skill if the job is large). Divide the budget by those hours. If the result is far below the user's floor rate, the job is bad on budget, unless the client says the budget is flexible and the user is willing to ask.

**3. Does the client behave like a buyer?** Good signs: payment verified, past hires, reviews that mention paying on time, a clear post with goals. Weak signs: new account with nothing spent (not bad by itself, many good clients are new), vague post, many jobs posted and few hires.

**4. Is the scope stable?** A post that lists ten features "and more", asks for "ongoing small tasks" at a fixed price, or says "should be easy" for complex work is a scope risk.

## Scam and abuse warning signs

Treat any one of these as a reason to stop and warn the user:

- Asks the user to move to a chat app or email before a contract, especially in the first message.
- Sends a "check" or payment and asks for part of it to be sent back or forwarded.
- Asks the user to pay for training, software, a starter kit or a "registration fee" to get the job.
- Asks for personal documents, bank logins, or to install remote-access software on the user's computer.
- Asks for a "free test" that is the actual deliverable (a full article, a full logo, a working feature).
- Asks the user to create accounts, verify phone numbers or receive codes on their behalf.
- Asks the user to receive and reship packages, or to accept money into their own account and pass it on. This can make the user part of a fraud.
- Offers pay far above the market for trivial work.
- Uses a company name that does not match the email domain, or a brand-new domain.

Explain each sign found in plain words. Never tell the user a client is "definitely" a scam or "definitely" safe. Say what the evidence shows and what to verify.

## Free tests versus fair samples

A short, clearly limited test can be reasonable: a 20-minute task, a sample on dummy data, or a paid trial. A test is a problem when it is the real work, has no time limit, or the client will not say how it is judged. Suggest the user offers a paid trial milestone or points to an existing portfolio piece instead.

## Verdict format

```text
Verdict: Bid / Ask first / Skip

Fit:      good - matches your last three projects (React dashboards)
Budget:   unclear - fixed 300 for what looks like 25-35 hours; ask if flexible
Client:   good - payment verified, 14 hires, reviews mention fast payment
Scope:    bad - "plus any other features we need" in a fixed-price post

Warning signs: none found

If you bid: ask which features are in the first release and whether the budget covers only those.
Question to send first: "..."
```

The figures in that block are a hypothetical layout. Fill them from the real post.

## Ranking several posts

When the user pastes several posts, score each, then sort by: no warning signs first, then fit, then budget, then client signals. Point out the one or two worth a carefully written proposal instead of sending quick ones to all.

## What the agent must not do

- Do not contact the client, report the post or apply on the user's behalf. Suggest the action and let the user decide.
- Do not invent client history that is not on the page.
- Do not judge a client by their country or name. Judge by behavior and evidence.
- If the user is new and has no reviews, say that new freelancers often accept smaller jobs to build history, and that this is the user's choice, not a rule.
