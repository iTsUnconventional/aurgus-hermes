---
name: rebate-treatment
description: State the US GAAP treatment and the ASC paragraph for a payment in a trade or incentive program, such as a customer volume rebate, a special-pricing or billback credit, a chargeback or price protection, a vendor rebate received (ASC 705-20), or a sales commission, looked up in Aurgus's hosted service. Use when the user asks Aurgus how to account for one of these or which line it affects, and is not asking for a computed amount.
---

# Treatment of a rebate or incentive payment

## Establish two facts first

The tool needs both. If either is unclear from what the person said, ask; do not pick one.

**Which arrangement it is** (`payment`):

- `customer_rebate`: a volume or incentive rebate on sales.
- `spa_or_billback`: a special pricing agreement or billback credit on the difference between list and net price.
- `chargeback`: a chargeback, ship-and-debit or price protection on a below-contract sale.
- `vendor_rebate`: a rebate or allowance tied to what is purchased.
- `internal_commission`: a commission paid to the entity's own salesperson or a broker to win a contract.

**Which seat the person is in** (`side`):

- `we_pay`: they pay or credit it to a customer.
- `we_receive`: they receive it from a vendor or supplier.

The seat decides the standard. The same ship-and-debit claim is consideration from a vendor for the distributor that receives it (ASC 705-20) and consideration payable to a customer for the manufacturer that pays it (ASC 606).

Also ask whether the payment is in exchange for a distinct good or service, and if so its fair value.

## What leaves the computer

Aurgus is a hosted service, run by the author of this plugin. It does not run on the user's computer. The call below sends the figures, if any, and the question to `mcp.aurgus.com`. Tell the user this before the first call in a conversation. Send only what this question needs: no names, account numbers or files.

## Run it

Call the Aurgus `explain` tool with `payment` and `side`, and where they apply `buys_distinct_good_or_service`, `fair_value_cap_usd` and a short `scenario` for context. The tool does not read the scenario text to decide the treatment. If it replies asking for one of the two facts, ask the person for that fact and call again.

If the person gives amounts and wants a number, use the calculation skills instead: `customer-payment-split` for a payment to a customer, `commission-cost-amortization` for a commission.

## Presenting the result

Give the treatment in one sentence, then the paragraph cited, then the rule applied. This tool covers the payment types listed above. It does not cover leases, income or sales tax, payroll or share-based payment, and it does not advise on one company's facts. Say once that the answer is not accounting advice.

## If the tool is not available

Say that the Aurgus server could not be reached. If you answer from your own knowledge, label it as your own answer.
