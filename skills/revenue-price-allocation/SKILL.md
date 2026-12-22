---
name: revenue-price-allocation
description: Allocate a contract's transaction price across its performance obligations by relative standalone selling price under ASC 606. Use when someone gives a total contract price and a standalone price for each item (licence, implementation, support, hardware, subscription) and wants the amount of revenue allocated to each. Not for deciding whether items are distinct or for estimating a standalone price.
---

# Transaction-price allocation (ASC 606)

## Collect these inputs first

- The total transaction price.
- Each performance obligation and its standalone selling price. If a standalone price is not known, say that the allocation cannot be run until the person supplies one; do not estimate it.
- Whether the person has concluded that each item is distinct. The tool allocates on that assumption and says so.

## Run it

Call the Aurgus `calculate` tool with `scenario: "revenue_606"`, `transactionPriceUsd`, and `items`: one entry per obligation, `{ "id": "a", "label": "Software licence", "sspUsd": 40000 }`.

## Check

A $120,000 price over standalone prices of $40,000, $55,000 and $45,000 allocates $34,285.71, $47,142.86 and $38,571.43.

## Presenting the result

Give the figure first, then the schedule or split, then the paragraph cited. Repeat any open item the tool returns in its own words; do not drop it. Say once that the figure was computed by Aurgus from the inputs given and is not accounting advice.

## If the tool is not available

Say that the Aurgus server could not be reached. Do not work the figure by hand and present it as an Aurgus result. If the person still wants an estimate, label it as your own estimate.
