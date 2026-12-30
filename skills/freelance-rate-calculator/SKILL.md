---
name: freelance-rate-calculator
description: Works out a freelancer's floor hourly rate from real living and business costs, tax set-aside and billable hours, then a target rate, day rate and minimum project size, and explains when to charge by the hour, by the project or by value. Use when someone asks how much to charge as a freelancer, what their freelance hourly rate should be, whether they are undercharging, how to convert a salary to a freelance rate, or how to price for clients in another country.
license: MIT
---

# Freelance Hourly Rate Calculator

New freelancers usually pick a rate by looking at what others charge, then wonder why they are busy and still short of money. The rate has to start from the user's own numbers: what life and the business cost, how much tax to set aside, and how many hours can really be billed. Market rates come second, as a check.

This is a planning aid, not tax or financial advice. Tax rules, social contributions and registration duties differ by country and change often. The agent asks where the user lives and tells them to confirm the tax part with a local accountant or the official tax authority.

## Step 1: Collect the user's numbers

Ask for monthly figures in the user's own currency:

- **Personal needs:** rent, food, transport, family support, debt payments. The amount they need to take home.
- **Business costs:** software subscriptions, hardware replacement spread over its life, internet, coworking, courses, accountant, bank and payment fees, insurance.
- **Savings goal:** emergency fund and retirement. A salaried job often provides these. A freelancer must fund them.
- **Tax set-aside:** ask the user what share of income they should reserve. If they do not know, do not guess a rate. Mark it as unknown and tell them to find out before they rely on the result.
- **Platform and payment fees:** marketplaces and payment services take a share or a fixed charge. Ask the user to look up the current figures on the provider's own fee page.

## Step 2: Find real billable hours

Billable hours are hours a client pays for. They are always fewer than working hours, because finding clients, admin, invoicing, learning and unpaid revisions take time.

```text
Working weeks a year  = 52 - holidays - sick days - public holidays - slow weeks (all counted in weeks)
Weekly working hours  = what the user can sustain, not their best week
Billable share        = the part of working time that is paid client work
Billable hours a year = working weeks x weekly hours x billable share
```

Ask the user for their own billable share from a past month if they track time. If they have no data, use a cautious assumption that they choose, and tell them to replace it after a month of tracking.

## Step 3: Calculate the floor rate

```text
Yearly need  = (personal needs + business costs + savings) x 12
Gross needed = yearly need / (1 - tax share), when tax is a share of gross
Floor rate   = gross needed / billable hours a year
Fee-adjusted = floor rate / (1 - platform fee share), if fees are a percentage
```

Worked example with hypothetical numbers in an imaginary currency:

```text
Personal needs 1,200 + business costs 200 + savings 200 = 1,600 a month
Yearly need = 19,200
Tax set-aside the user confirmed with an accountant: say 15% of gross
Gross needed = 19,200 / (1 - 0.15) = 22,588
Working weeks = 44, weekly hours = 40, billable share = 0.6
Billable hours = 44 x 40 x 0.6 = 1,056
Floor rate = 22,588 / 1,056 = about 21.4 an hour
If a platform keeps 10%: 21.4 / 0.9 = about 23.8 an hour
```

Check the sums before handing them over. A common slip is to add the fee as 21.4 x 1.1 = 23.5, which leaves the user short, because the platform takes its share of the higher figure. Some fees are fixed per payment or change with the amount billed, so use the method the platform's fee page describes.

The floor is the lowest rate at which the business pays its way. It is not the asking rate.

A single tax share is a simplification. Income tax is often charged in bands, some business costs may reduce taxable income, and social or pension contributions may be separate. Ask the accountant for an effective share that covers all of them, and redo the sum when it changes.

## Step 4: Set the target rate

Add a margin above the floor for growth, quiet months and late payers. Then check it against the market:

- Look at what freelancers with similar proof, in the same niche, show on their public profiles, and at any industry rate surveys the user trusts. Note the date and source of each figure.
- Clients in different countries pay different rates. Pricing for the client's market instead of the user's home cost of living is fair, as long as the quality and communication match that market.
- If the target is far above the market for the user's current proof, the fix is better proof and a narrower niche, not a lower floor.

Convert the hourly target into a **day rate** (the target hourly rate times the hours the user gives a client in one day, often rounded) and a **minimum project size** so small jobs do not cost more in admin than they pay.

## Hourly, fixed price or value

| Pricing | Fits when | Watch out for |
| --- | --- | --- |
| Hourly | Scope is unclear, ongoing support, research | Clients counting minutes; the user earns less as they get faster |
| Fixed project | Scope can be written down and agreed | Scope creep; needs a change process |
| Value-based | The result has a measurable business value the client shares | Needs trust and a client who will discuss value openly |
| Retainer | Regular monthly work | Define what is included and what happens to unused hours |

For fixed prices, estimate the hours, multiply by the target rate, then add a buffer for risk. The project-estimate-and-quote skill covers this in detail.

## Common mistakes to point out

- Using a salary divided by 2,080 hours. That ignores unpaid time, costs, tax and benefits.
- Forgetting that currency swings and transfer fees change what arrives in the bank.
- Pricing low "for now" with no date or trigger to raise it.
- Giving different rates to similar clients with no reason, which causes trouble when they talk.
- Letting the platform's suggested rate replace the user's own math.

## Output to give the user

Return a short table: floor rate, target rate, day rate, minimum project, and each assumption with its source (user said, user to confirm, unknown). List what they still need to check, the tax share first. Do not change rates on the user's profiles or send new rates to clients yourself; the user decides and publishes them.
