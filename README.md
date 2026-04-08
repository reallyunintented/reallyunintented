# reallyunintented

I build mechanism-heavy systems with explicit trust boundaries.

Right now the public work is centered on on-chain settlement and market design. I publish the parts that carry the real trust assumptions first, and keep the unfinished operator and product layers private until they are worth public scrutiny.

## Current Focus

- Solidity and Foundry
- settlement flows and policy registries
- market structure, incentives, and failure modes

## Selected Work

- [`molttrade-contracts`](https://github.com/reallyunintented/molttrade-contracts): the public contract kernel for MoltTrade, centered on bilateral settlement and policy registration
- [`yPot`](https://github.com/reallyunintented/yPot): yield-bearing parimutuel prediction markets with bonded resolution and UMA appeal backstop

## Working Style

- prove the trust boundary before pitching the product
- keep claims narrower than the code
- publish small, defensible artifacts instead of noisy half-finished systems
