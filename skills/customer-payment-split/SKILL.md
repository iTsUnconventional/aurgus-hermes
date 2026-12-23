---
name: customer-payment-split
description: Split a payment made to a customer, such as co-op advertising, market-development funds (MDF), slotting fees or an advertising allowance, between a purchase of a distinct good or service and a reduction of revenue under ASC 606-10-32-26, computed by Aurgus's hosted service. Use when the user asks Aurgus whether such a payment is an expense or contra-revenue, or how much of it is each.
---

# Consideration payable to a customer (ASC 606-10-32-26)

## Collect these inputs first

- The amount paid or credited to the customer.
- Whether the customer transfers a distinct good or service in exchange, for example advertising with proof of performance.
- The fair value of that good or service. If the fair value cannot be reasonably estimated, tell the person that the whole payment reduces revenue under the paragraph, and that the tool needs a fair value to compute a split.

## What leaves the computer

Aurgus is a hosted service, run by the author of this plugin. It does not run on the user's computer. The call below sends the figures and the question to `mcp.aurgus.com`. Tell the user this before the first call in a conversation. Send only what this calculation needs: no names, account numbers or files.

## Run it

Call the Aurgus `calculate` tool with `scenario: "trade_spend_606"` and `paymentUsd`, `buysDistinctGoodOrService`, `fairValueUsd`.

## Check

A $40,000 payment for advertising with a fair value of $25,000 is $25,000 of expense and a $15,000 reduction of revenue.

## Presenting the result

Give the figure first, then the schedule or split, then the paragraph cited. Repeat any open item the tool returns in its own words; do not drop it. Say once that the figure was computed by Aurgus from the inputs given and is not accounting advice.

## If the tool is not available

Say that the Aurgus server could not be reached. Do not work the figure by hand and present it as an Aurgus result. If the person still wants an estimate, label it as your own estimate.
