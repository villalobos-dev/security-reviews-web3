# Web3 Security Reviews

Smart contract security reviews by **Javier Villalobos** ([@villalobos-dev](https://github.com/villalobos-dev)).

These are practice audits on educational codebases from the [Cyfrin Updraft](https://updraft.cyfrin.io/) security course.

## Reviews

| Protocol | Type | H | M | L | Info | Gas | Report |
|---|---|:-:|:-:|:-:|:-:|:-:|---|
| TSwap | AMM / DEX | 5 | 0 | 2 | 13 | 1 | [PDF](./2026-12-28-tswap-audit.pdf) |
| PuppyRaffle | NFT raffle | 3 | 2 | 1 | 7 | 2 | [PDF](./07-11-2026-puppyRaffle-audit.pdf) |
| PasswordStore | On-chain password storage | 2 | 0 | 0 | 1 | 0 | [PDF](./27-11-2026-passwordStore-audit.pdf) |

## Highlighted findings

- **TSwap:** broken `x * y = k` invariant, wrong fee calculation (users charged about 10x) and missing slippage protection.
- **PuppyRaffle:** reentrancy in `refund`, weak randomness and integer overflow in fee accounting.
- **PasswordStore:** "private" data readable on-chain and missing access control.

## Approach

- Manual code review
- Proofs of concept, fuzz and invariant testing with [Foundry](https://book.getfoundry.sh/)
- Static analysis

Severity follows the [CodeHawks](https://docs.codehawks.com/) impact / likelihood matrix.

## Disclaimer

Each review is time-boxed and covers only the Solidity code at the commit stated in the report. It is not a guarantee that the code is free of vulnerabilities.
