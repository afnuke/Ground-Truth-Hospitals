# Method

## Source

Every figure in this repo comes from the organization's own **IRS Form 990** and, for the hospital figures, **Schedule H** — the public tax filings nonprofit hospitals are required to make. Figures are read off the filing itself (the IRS e-file data / rendered filing, at the individual cell level), not from news coverage, rankings, or any third party's summary of the filing.

## Rules

- **As filed.** Numbers are published exactly as the organization reported them, with the organization name, EIN, tax period, and form part/schedule/line named alongside.
- **No third-party estimates.** If a figure is not in the filing, it does not appear here. Gaps are stated as gaps.
- **Gross and net travel together.** Where Schedule H reports both an expense and offsetting revenue against it, both numbers are always shown, with the reported net. A net figure is never published without the gross figures that produced it.
- **"Not reported" is not "zero."** A blank table in a filing is reported as blank. An explicit zero in a filing is reported as a reported zero. The two are different facts and are never merged.
- **One filing, one entity.** Ratios (charity care per $1 of revenue, CEO pay as a share of charity care) are computed only within a single filing, from that filing's own inputs. A parent organization's figures are never attributed to a subsidiary, and no system-combined total is presented as one hospital's number. Where a CEO is paid on one entity's filing and charity care is reported on another's, no ratio is computed.
- **Arithmetic is checked.** Schedule H rows and columns are cross-footed against the filing's own totals before anything is published.

## Known limits

- Filings do not all cover the same twelve months. Tax years differ by organization (the three filings in this repo all end Sep 30, 2025; other filers' years can end Jun 30 or Dec 31). Comparisons are filing-to-filing, not same-period.
- Form 990 compensation is reported for the calendar year ending within the fiscal year, and can include deferred amounts that were reported in earlier years. Where the filing flags that, the note travels with the figure.
- Some hospital systems file no Form 990 at all — governmental hospitals and for-profit hospitals. For those, this repo states why there is no filing instead of substituting another source's numbers.

Built by Bryan Lee (Afnuke), in AI collaboration.
