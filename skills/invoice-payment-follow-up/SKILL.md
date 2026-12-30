---
name: invoice-payment-follow-up
description: Prepares a complete freelance invoice and a polite, firm sequence of payment reminders for late or unpaid invoices, from a friendly nudge to pausing work and a final notice, with a log of every step and the options if the client still does not pay. Use when someone needs to make an invoice, asks what a freelance invoice must include, needs a payment reminder or overdue invoice email, or asks what to do when a client will not pay.
license: MIT
---

# Freelance Invoice and Late Payment Reminders

Getting paid is part of the job, not a favor to ask for. Many late payments are not bad intent: the invoice went to the wrong person, lacked a purchase number, or sat in someone's inbox. A clear invoice and a steady, polite follow-up sequence solve most of them. This skill covers both, and knows when to stop and suggest outside help.

Invoice content rules, tax lines and late payment rights depend on the country where the user is registered, and sometimes on the client's country. The agent asks where the user is based and tells them to check their tax authority's rules or an accountant before adding tax or legal lines.

## Part 1: The invoice

### What to collect

- The user's business or legal name, address and contact, and any tax or registration number they are required to show.
- The client's legal name and billing address, and the person or department that pays invoices. Ask the client for this at the start of a project.
- Any purchase order number or reference the client needs.
- The work being billed: milestone, hours, or items, matching the quote or contract.
- Payment terms from the contract: days to pay, accepted methods, currency.

### Invoice layout

```text
INVOICE                          Invoice no: [unique, sequential]
                                 Issue date: [date]
                                 Due date:   [date]
From: [business name, address, contact, tax/registration no. if required]
To:   [client legal name, billing address, PO / reference]

Description                          Qty   Rate     Amount
[Milestone 2: product pages, as per
 quote #Q-014]                         1   [x]      [x]
[Change request #3: members area]      1   [x]      [x]

Subtotal                                            [x]
[Tax line, only if the user is required to charge it]
Total due                                           [x] [currency]

Payment details: [bank or payment link]
Terms: [days], as agreed in [contract/quote reference]
Questions: [email]
```

Checks: the numbers add up, the invoice number is not reused, the description matches the agreed work, and the due date matches the contract. For clients abroad, state the currency and who pays transfer and conversion fees, or the amount that arrives may be short.

Payment details are a target for fraud: criminals send fake invoices with changed bank details. Keep the user's details the same on every invoice. If they ever change, tell the client by a second channel, such as a call, and ask them to confirm before paying. Never put card numbers or online banking logins on an invoice.

On marketplaces, payment usually runs through the platform's own milestones or timesheets. In that case, the "invoice" is the platform's request, and follow-up uses the platform's messages and its dispute or support process. Tell the user to read the platform's payment protection rules, which change from time to time.

## Part 2: The follow-up sequence

Agree the timing with the user. A common shape:

| When | Step | Tone |
| --- | --- | --- |
| A few days before due | Friendly reminder that it is coming due | Helpful |
| Day after due date | It is now due; check it reached the right person | Neutral |
| About a week late | Second reminder, ask for an expected payment date | Firm |
| About two weeks late | Pause further work, as allowed by the contract | Firm, clear |
| About a month late | Final notice before next steps | Formal |

These are examples, not rules. The user picks the gaps and the steps their contract allows.

### Message drafts

```text
Due date passed:
Hi [name], a quick note that invoice [no] for [amount] was due on [date]. Could you check it reached the right person? I have attached it again. Thank you.
```

```text
Asking for a date:
Hi [name], invoice [no] for [amount] is now [n] days overdue. Could you let me know when I can expect payment? If there is a problem with the invoice, tell me and I will fix it right away.
```

```text
Pausing work:
Hi [name], invoice [no] is still unpaid, [n] days after the due date. As set out in our agreement, I am pausing work on [project] until it is settled. Work will continue as soon as payment arrives. Payment details are below.
```

```text
Final notice:
Hi [name], this is a final reminder that invoice [no] for [amount], due on [date], is unpaid. Please pay by [date]. If payment is not received by then, I will [next step the user has decided on].
```

Never threaten a step the user is not ready to take.

## Rules for chasing

- Write to the person who pays as well as the person who hired, when they differ.
- Keep every message in writing, even after a call. Log date, channel and reply.
- Stay polite at every stage. A firm, polite trail helps if outside help is needed later.
- Do not hand over final files or transfer ownership before full payment, if the contract ties rights to payment.
- Do not publicly name or shame a client online. It can create legal risk and rarely gets the money.

## When the sequence fails

List options for the user to consider, without recommending a legal step: the platform's dispute process, a formal demand letter, mediation, a small claims process where available, or a collection service. Rules, costs and time limits differ by country, and every route has a deadline (to open a platform dispute, to answer a chargeback, to file a claim), so find the relevant one early. Suggest the user checks their local small claims or consumer court guidance, or speaks to a lawyer for larger amounts.

Late payment interest or fees may be allowed by law or by contract in some places. Tell the user to check what applies before adding any charge to an invoice.

## Approval

Draft the invoice and messages. The user checks the numbers, sends invoices and reminders, and decides any pause or escalation. Do not send an invoice, a reminder or a payment request for the user, and never collect or move money yourself.
