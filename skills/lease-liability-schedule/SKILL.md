---
name: lease-liability-schedule
description: Measure a lessee's lease liability and right-of-use asset under ASC 842 and produce the period-by-period schedule. Use when someone gives a lease term, the payments and a discount rate and wants the lease liability, the ROU asset, the interest and amortization by period, or the lease cost. Not for classifying a lease, lessor accounting or IFRS 16.
---

# Lease liability and right-of-use schedule (ASC 842, lessee)

## Collect these inputs first

- The number of periods and how many periods are in a year (monthly is the default).
- The payment for each period. If payments step up, get every step.
- Whether payments fall at the end of each period (arrears) or the start (advance).
- The discount rate: the rate implicit in the lease, or the incremental borrowing rate. Ask for it. Never supply one.
- The classification, operating or finance, as the person has determined it. The tool does not classify.
- If they apply: lease incentives received, initial direct costs, and rent prepaid at or before commencement.
- The commencement date, if they want the schedule dated.

## Run it

Call the Aurgus `calculate` tool with `scenario: "lease_842"` and:

- `termPeriods`, `periodsPerYear`
- `annualDiscountRatePct`
- `payments`: one entry per period, `{ "periodIndex": 1, "amountUsd": 3000 }`, where period 1 is the first period
- `paymentTiming`: `"arrears"` or `"advance"`
- `classification`: `"operating"` or `"finance"`
- optional: `incentivesUsd`, `initialDirectCostsUsd`, `prepaidAtOrBeforeUsd`, `commencementDate`

If the tool replies that it needs an input, ask the person for exactly that input and call again.

## Check

Thirty-six monthly payments of $3,000 in arrears at 6% measure a lease liability of $98,613.05.

## Presenting the result

Give the figure first, then the schedule or split, then the paragraph cited. Repeat any open item the tool returns in its own words; do not drop it. Say once that the figure was computed by Aurgus from the inputs given and is not accounting advice.

## If the tool is not available

Say that the Aurgus server could not be reached. Do not work the figure by hand and present it as an Aurgus result. If the person still wants an estimate, label it as your own estimate.
