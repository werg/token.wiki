# A Cryptocurrency that is efficient, extensible and relatively simple

Cryptocurrencies have taken public imagination by storm. Most hint both at unrestricted digital commerce and the opportunity to accumulate wealth by getting in early.

A dizzying array of highly advanced techniques from cryptography and distributed computing are used to build **trust** in two different respects:
1. **Value** of the currency.
    - Mining coins is computationally difficult. Cost of acquisition implies lower bound on price.
    - The total number of coins is limited. (implies scarcity)
    - Over time, mining becomes more difficult, contributing to sense of urgency.
2. **Validity** of transactions.
    - The public ledger serves as a record that anyone can check for infractions.
    - Cryptographic signatures provide relative confidence in identity without central control.
    - The consensus protocol protects against meddling by attackers, even in an open network.

(Even if some currencies do not make these exact technical choices, the overall public trust in the value and validity of cryptocurrencies as a whole has been based on these attributes.)

We will examine how these facets of trust are playing out in practice and arrive at a motivation for Token and its model of currency and distributed consensus. Token is intended to complement the design decisions made in popular cryptocurrencies such as Bitcoin or Ethereum, with a different set of objectives and trade-offs.


## Motivation

### Goals for Token

### Problems in BTC, ETH, etc.

Have been wildly successful, but not usable for currency (size of blockchain, consensus takes time, limits number of transactions, really bad for the environment)

### The Token Way

Focus on eliminating "double spend" has been vastly overblown. We can live with limited double spend, as long as we are resilient.


## How to run a Currency

Electable Central Bank board, market makers, floating relative to other currencies

## Token Architecture

### Technical Overview
### Sending Tokens
### Electing Witnesses
### Generalized Voting
(veto rights)
### Witness Discovery
### Protocol Extension
### Reputation
### Governance