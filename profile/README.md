# SoroStream

**Real-time USDC payment streaming on Stellar Soroban.**

Stream money by the second — for salaries, subscriptions, vesting schedules, and grant disbursements. Lock tokens in a smart contract and let them flow continuously to the recipient, claimable at any time.

## How It Works

1. Sender locks USDC into the StreamContract for a recipient over a defined duration
2. Contract releases tokens continuously at `flow_rate = amount / duration_seconds`
3. Recipient withdraws earned tokens at any time
4. Sender can cancel (recipient gets earned amount, sender gets remainder) or top up to extend the stream

## Repositories

| Repo | Description |
|------|-------------|
| [sorostream-contracts](https://github.com/SoroStream/sorostream-contracts) | Rust/Soroban smart contract |
| [sorostream-sdk](https://github.com/SoroStream/sorostream-sdk) | TypeScript SDK for interacting with the contract |
| [sorostream-app](https://github.com/SoroStream/sorostream-app) | Next.js 14 streaming dashboard |

## Live Demo

[sorostream-app.vercel.app](https://sorostream-app.vercel.app)

## Contributing

This project participates in the **Stellar Wave Program** on [Drips Wave](https://drips.network/wave). Contributors earn rewards for resolving issues during weekly Wave sprints.

Browse open issues in any of the repos above to get started.

> **Note:** Do not start coding until assigned to an issue by a maintainer.
