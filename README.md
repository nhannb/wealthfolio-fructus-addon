# Fructus

A [Wealthfolio](https://wealthfolio.app) add-on for fixed-term deposits: exact interest by each bank's rules, money
added and taken out during a term, and when your cash is free. No bank connection, and it never moves money.

![The terms page: summary cards and a table of deposits per account](docs/images/terms.png)

<details>
<summary>More screenshots</summary>

| | |
| :---: | :---: |
| ![A term's money in and out under its row, with the interest at maturity before and after](docs/images/top-ups.png) | ![A Japanese super time deposit template: half-yearly compounding, 20.315% tax and its early-withdrawal schedule](docs/images/templates.png) |
| **[Money in and out](docs/user-guide/term-deposits.md#money-in-and-out-of-a-term)**: top-ups and withdrawals under each term, with what they do to its interest. | **[Rules per country](docs/dsl/index.md)**: 20 products in 12 countries, or write your own in JSON. |
| ![Need money? planner: the cheapest plan to raise 30,000 by a date](docs/images/planner.png) | ![What if I break this term: the cash you get and the interest given up](docs/images/withdraw.png) |
| **[Need money?](docs/user-guide/liquidity-and-planning.md#i-need-money-before-my-deposits-mature)**: the cheapest way to raise cash by a date. | **[What if I break this term](docs/user-guide/withdrawal-and-termination.md#simulate-breaking-a-term)**: what it costs, by its rules. |
| ![When your money becomes available: free now, within weeks and months, and locked](docs/images/liquidity-ladder.png) | ![Coming in by month: principal and interest returned in the next 12 months](docs/images/coming-in.png) |
| **[Liquidity](docs/user-guide/liquidity-and-planning.md)**: what is free now, soon, or locked. | **Coming in by month**: principal and interest due back. |

Select an image to see it at full size.

</details>

Also: renewals, the bank's interest matched to expected payments, deposit-insurance warnings, and calendar and CSV
export. Figures are projections until the bank's interest is recorded; read the
[known limitations](docs/user-guide/overview.md#known-limitations).

## Install

Needs Wealthfolio 3.13.0 or later and a cash account. Download `wealthfolio-fructus-addon-<version>.zip` from the
[releases](https://github.com/nhannb/wealthfolio-fructus-addon/releases), then in Wealthfolio choose **Settings → Add-ons → Install
from file**. Then record [your first deposit](docs/getting-started/first-deposit.md).

## Learn more

- [How do I…?](docs/user-guide/how-do-i.md): common tasks, step by step. All pages: [documentation](docs/index.md).
  Planned work: [roadmap](ROADMAP.md).
- Found a problem? **Report a problem**, at the bottom of the add-on's page, starts a
  [bug report](https://github.com/nhannb/wealthfolio-fructus-addon/issues/new?template=bug_report.yml). Leave out account names and
  balances.

## Develop

Needs Node.js 22.18 or later ([setup](docs/development/setup.md)).

```bash
npm install
npm run check      # type-check, test, build, check doc links
npm run preview    # the add-on in a simulated Wealthfolio, http://localhost:5174
npm run bundle     # the installable zip
```

Contributions are welcome, especially rules for your country's products, with sources: read the
[contributing guide](CONTRIBUTING.md). [MIT License](LICENSE).
