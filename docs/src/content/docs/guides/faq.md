---
title: FAQ
description: Common questions about RotaFi — testnet setup, wallets, tokens, and how the protocol works.
---

## General

### What is RotaFi?

RotaFi is a decentralized ROSCA (rotating savings and credit association)
protocol on Stellar/Soroban. Members contribute a fixed amount each round,
one member receives the pot per round, and the smart contracts enforce the
rules — no organizer can run off with the funds. See
[What is RotaFi?](/overview/introduction) for the full picture.

### Is RotaFi on mainnet?

No. Everything currently runs on the **Stellar testnet** — the contracts,
the backend, and the frontend defaults all point at testnet. There is no
real money involved yet.

### Which wallets are supported?

The frontend works with any wallet that supports Soroban transactions on
Stellar — **Freighter**, **xBull**, and **Rabet** are the ones we test
against. See [Creating a Circle](/guides/creating-a-circle) for the
connect flow.

### Which tokens can circles use?

Circles are denominated in a single asset chosen at creation: **XLM**,
**USDC**, **EURC**, or any custom Stellar asset. The defaults are the
testnet SAC token addresses in `backend/.env.example`; you can override
them per deployment.

## Testnet and funding

### How do I get testnet XLM?

Use [Friendbot](https://friendbot.stellar.org) — paste your public key and
it sends a small amount of testnet XLM. You can request more than once if
you run out.

### Where do I get testnet USDC or EURC?

- **USDC** — the Stellar testnet USDC faucet (Circle's)
- **EURC** — Circle's testnet faucet as well
- **Custom assets** — mint from the token issuer, or deploy your own SAC

You need the token for contributions *and* for the refundable collateral
stake each member posts on joining.

### Why do I need testnet XLM if my circle uses USDC?

Soroban transaction fees are paid in XLM regardless of which asset the
circle uses, so every wallet needs a little testnet XLM for fees even when
all the money movement is in USDC or EURC.

## Running the stack

### Do I need Docker?

No — you can run each component manually ([Running Locally](/guides/running-locally))
or the whole stack with [Docker Compose](/guides/docker-compose). Docker is
the faster path if you just want to poke at the UI.

### Do I need to run the contracts myself?

Only if you're developing contracts. The frontend and backend default to
the deployed testnet contract addresses (see
[Deployed Addresses](/contracts/deployed-addresses)), so for app work you
can skip `contract/` entirely.

### The keeper isn't doing anything — is that a problem?

The keeper is what advances rounds on-chain (it submits the round
transactions when it's their turn). If you're only clicking around the UI
against the deployed contracts, rounds won't advance without it. Run it
with the backend env vars — see
[Troubleshooting](/guides/troubleshooting) if it stays idle.

## Contributing

### Where do I report bugs or ask questions?

Open an issue on
[GitHub](https://github.com/RotaFi-Protocol/RotaFi/issues). For security
issues use the process in [SECURITY.md](https://github.com/RotaFi-Protocol/RotaFi/blob/master/SECURITY.md)
instead of a public issue.
