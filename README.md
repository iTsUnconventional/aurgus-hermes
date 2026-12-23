# Aurgus for Hermes Agent

Ask an accounting question with your numbers. Aurgus computes the figure under US GAAP, shows each step, and cites the paragraph each step relies on. The arithmetic is done by a fixed engine, so the same inputs always give the same figure.

No account and no sign-in.

## Install

```bash
hermes plugins install aurgus
hermes plugins enable aurgus
```

Then start a new session and ask one of the questions below. Name Aurgus in the question, for example "Ask Aurgus for the lease liability on a 36-month lease at $3,000 a month, paid in arrears, at 6%." The skills are written for questions that name Aurgus, not for general accounting questions.

## What you can ask

| Question | Answer |
| --- | --- |
| What is the lease liability on a 36-month lease at $3,000 a month, paid in arrears, at 6%? | $98,613.05, with the right-of-use asset and the schedule by period (ASC 842) |
| We paid a $12,000 commission on a contract with a 36-month benefit period. What is left at month 14? | $7,333.33 still on the balance sheet, amortizing at $333.33 a month (ASC 340-40) |
| Allocate a $120,000 contract across items with standalone prices of $40,000, $55,000 and $45,000. | $34,285.71, $47,142.86 and $38,571.43 (ASC 606) |
| We paid a customer $40,000 for co-op advertising worth $25,000. | $25,000 of expense and a $15,000 reduction of revenue (ASC 606-10-32-26) |
| How do we account for a volume rebate from a vendor? | The treatment and its paragraph in ASC 705-20 |

When an input is missing, Aurgus asks for it. It does not assume a discount rate, a standalone price or a benefit period.

## What is in the package

This is an Agent Plugins v1 package: `plugin.json`, `mcp.json` and five skills. It contains configuration and instructions only. No code from this package runs on your machine.

| Skill | Use it for |
| --- | --- |
| `rebate-treatment` | How a rebate, billback, chargeback, vendor rebate or commission is treated |
| `lease-liability-schedule` | A lessee's lease liability, right-of-use asset and schedule |
| `revenue-price-allocation` | Allocating a contract price by standalone selling price |
| `commission-cost-amortization` | Capitalizing and amortizing a cost to obtain a contract |
| `customer-payment-split` | Co-op, MDF, slotting and advertising payments to a customer |

The hosted server, `https://mcp.aurgus.com/api/mcp/calculator`, offers three tools: `calculate`, `explain` and `help`. All three are marked read-only. Hermes runs them without asking before each call. To be asked each time, add this to `config.yaml`. An entry there takes priority over the one in this package:

```yaml
mcp_servers:
  aurgus:
    url: https://mcp.aurgus.com/api/mcp/calculator
    trust: untrusted
```

## What it sends, and where

Each tool call sends the numbers and the question for that one calculation to `mcp.aurgus.com`, run by MyDeals Group LLC, which operates Aurgus. Aurgus computes the answer and returns it. It does not store the inputs or the result. It records that a tool was used: which tool, the date, and a session identifier if the assistant supplies one. The full statement is at https://aurgus.com/privacy/.

Each skill says this before its call step and tells the assistant to say it to you before the first call.

The answer is returned to Hermes, so it also reaches the model provider you use. The list of tools is served by the remote server and can change without a new version of this package.

The package has no telemetry of its own, no background process, no stored credentials and no self-update.

## What it does not do

It does not classify a lease, cover lessor accounting, decide whether promised goods or services are distinct, or estimate a standalone selling price. It does not cover income tax, sales tax, payroll or share-based payment. It does not read your files or post to a ledger. Its output is not accounting advice; a qualified person remains responsible for the entry.

## Support

support@aurgus.com · https://aurgus.com

## Licence

MIT for the files in this repository. The hosted service is provided under https://aurgus.com/terms/.
