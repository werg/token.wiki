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

Bitcoin and Ethereum Have been wildly successful, in terms of their valuation as an asset and market cap. However, they have been _cumbersome to use_ as a commercial currency, due to the size of the blockchain, bandwidth limitations imposed by the consensus protocol and difficulty exchanging with government fiat.
All these individual concerns aside, the big cryptocurrencies have been a truly **scandalous waste of energy** that is hurting society and our ecosystem as a whole. _Proof-of-stake_ alternatives to the wasteful _Proof-of-work_ approach have been suggested, but as of yet have not seen widespread adoption due to intrinsic difficulties.

Fundamentally, blockchain-based cryptocurrencies were conceived with the goal of being **trust-free**. This approach ends up trying to relegate trust to the realm of externalities only (such as choice of client and network discovery). Particularly, the concept of **reputation** in a repeated game of currency exchange has hardly been employed at all.

Finally, we posit that the focus on eliminating **double spend** has been significantly overblown. It is this focus that directly necessitates having **one centralized blockchain**, from which flow:
* Complex consensus protocols
* Wasteful competition to complete the next block
* Global transaction bandwidth limits

As detailed below, we propose an alternative approach that 


### The Token Way

Token is a non-blockchain cryptocurrency that uses byzantine-fault-tolerant 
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