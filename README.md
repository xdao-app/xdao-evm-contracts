<p align="center">
  <a href="https://www.xdao.app">
    <img alt="XDAO" src="https://raw.githubusercontent.com/xdao-app/.github/main/profile/assets/banner-dark.png" width="100%">
  </a>
</p>

# XDAO EVM contracts

Smart contracts behind [XDAO](https://www.xdao.app), the platform for digital autonomous organizations. A DAO created on XDAO holds its own treasury, issues LP tokens to its members and executes every action through on-chain voting. The same contracts run on 45+ EVM chains, including Ethereum, BNB Chain, Arbitrum, Base, Polygon, Optimism and Avalanche.

[Website](https://www.xdao.app)&nbsp;&nbsp;|&nbsp;&nbsp;[Launch app](https://www.xdao.app/42161)&nbsp;&nbsp;|&nbsp;&nbsp;[Docs](https://docs.xdao.app/evm)&nbsp;&nbsp;|&nbsp;&nbsp;[Dune](https://dune.com/xdaoapp/xdao-ecosystem)

## Repository layout

| Folder | What is inside |
|---|---|
| [`contracts/core`](./contracts/core) | `Factory` creates DAOs, `Dao` holds the treasury and runs votes, `LP` is the membership token, `Shop` sells LP through public and private offers |
| [`contracts/modules`](./contracts/modules) | Optional modules a DAO can switch on: crowdfunding, launchpad, vesting, dividends, payroll, private exit, document signing, subscriptions, timelock, Merkle distribution and cross-chain bridging |
| [`contracts/viewers`](./contracts/viewers) | Read-only helpers that collect DAO data for the app |
| [`contracts/interfaces`](./contracts/interfaces) | Interfaces for integrators |
| [`audits`](./audits) | Audit reports kept in this repository |

## Audits

XDAO contracts have been audited by [Quantstamp](https://certificate.quantstamp.com/full/xdao/2670863d-2e1c-42e6-a15c-5572dd4fef85/index.html), [CertiK](https://skynet.certik.com/projects/xdao), [Hacken](https://hacken.io/audits/xdao/sca-xdao-erc20-dao-sep2021/), [Pessimistic](https://github.com/pessimistic-io/audits/blob/main/xDao) and [Beosin](https://www.beosin.com/audits/Xdao_202506261630.pdf).

Found a vulnerability? Please email **hello@xdao.app** before disclosing it publicly. See our [security policy](https://github.com/xdao-app/.github/blob/main/SECURITY.md).

## Development

```bash
yarn            # install dependencies
yarn compile    # compile contracts
yarn test       # run tests
yarn coverage   # test coverage
```

## Licensing

The primary license for XDAO is the Business Source License 1.1 (`BUSL-1.1`), see [`LICENSE`](./LICENSE).

Exceptions, as indicated in the SPDX headers:

- files in `contracts/core/` are licensed under `GPL-2.0-or-later`;
- files in `contracts/interfaces/`, `contracts/mocks/` and `contracts/viewers/` are licensed under `MIT`.
