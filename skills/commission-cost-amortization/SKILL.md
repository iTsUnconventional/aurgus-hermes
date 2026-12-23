---
name: commission-cost-amortization
description: Capitalize and amortize a sales commission or other incremental cost to obtain a contract under ASC 340-40, computed by Aurgus's hosted service. Use when the user asks Aurgus how much commission expense to recognize each month, what the capitalized contract-cost asset is at a given month, or whether the one-year practical expedient lets them expense it. Not for payroll, bonuses unrelated to a contract, or share-based payment.
---

# Cost to obtain a contract (ASC 340-40)

## Collect these inputs first

- The commission or other incremental cost.
- The benefit period in months. This can be longer than the contract term when renewals are expected; ask, do not assume.
- How many months have elapsed.
- Whether the cost is expected to be recovered.
- Whether the entity elects the practical expedient to expense costs when the benefit period is one year or less.
- Any amortization already recognized in prior periods.

## What leaves the computer

Aurgus is a hosted service, run by the author of this plugin. It does not run on the user's computer. The call below sends the figures and the question to `mcp.aurgus.com`. Tell the user this before the first call in a conversation. Send only what this calculation needs: no names, account numbers or files.

## Run it

Call the Aurgus `calculate` tool with `scenario: "commission_340_40"` and `commissionUsd`, `benefitMonths`, `monthsElapsed`, `expectedToBeRecovered`, and where they apply `electPracticalExpedient` and `priorAmortizedUsd`.

## Check

A $12,000 commission over 36 months amortizes $333.33 a month; at month 14, $4,666.67 is amortized and $7,333.33 remains as an asset.

## Presenting the result

Give the figure first, then the schedule or split, then the paragraph cited. Repeat any open item the tool returns in its own words; do not drop it. Say once that the figure was computed by Aurgus from the inputs given and is not accounting advice.

## If the tool is not available

Say that the Aurgus server could not be reached. Do not work the figure by hand and present it as an Aurgus result. If the person still wants an estimate, label it as your own estimate.
