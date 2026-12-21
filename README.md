# Ground Truth — Hospitals

<iframe width="315" height="560" src="https://www.youtube.com/embed/tzoA480aBsE" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Watch on YouTube: https://youtube.com/shorts/tzoA480aBsE

Nonprofit hospitals file a public tax return every year — IRS Form 990, with a Schedule H for the hospital itself. That filing states, in the hospital's own numbers, what the CEO was paid and what the hospital spent on charity care: free or discounted care for people who can't pay.

This repo puts those two numbers side by side, exactly as filed. Nothing here is estimated, modeled, or taken from a third party's summary. Every figure names the organization, its EIN, its tax year, and the form line it came from.

## What's here so far

Three South Carolina hospital filings, read at the cell level off the IRS filings themselves:

- **Prisma Health-Upstate** (Greenville) — charity care of **$100,046,513** (net, Schedule H line 7a), against CEO pay of **$3,374,451**. Charity care came to 2.78 cents per $1 of revenue; the CEO's pay was 3.37% of the charity-care figure.
- **Lexington Health** (West Columbia) — the Schedule H community-benefit table in its filing is **blank**. No charity care reported at all. The same Schedule H does report **$111,911,685** in bad debt. Its CEO was paid **$4,261,823**.
- **McLeod Health** (Florence) — reported $100,622,538 of charity-care expense, offset by $126,759,987 of revenue against it, for a reported net of **$0**. The filing does not explain what that offsetting revenue is. Its CEO was paid **$2,430,056**.

Full figures, with form lines, are in [hospitals.md](hospitals.md). How the numbers are gathered — and the rules they are published under — are in [METHOD.md](METHOD.md).

## What is not here, and why

Some big South Carolina systems file no Form 990 at all, so there is no filing to read:

- **MUSC / Medical University Hospital Authority** — a component unit of a state university. Governmental units don't file Form 990. Its numbers live in South Carolina state audited financial statements instead.
- **Spartanburg Regional** — a governmental hospital district. Same situation: no 990 for the hospital operator.
- **Trident Health** — for-profit, owned by HCA Healthcare. For-profit hospitals file no 990 and no Schedule H.

Where there is no filing, this repo says so rather than filling the gap with somebody else's estimate.

## The stance

This repo doesn't tell anyone what a hospital should spend. It shows what the hospital reported spending, next to what it reported paying the person at the top — and lets the two numbers sit together.

Built by Bryan Lee (Afnuke), in AI collaboration.
