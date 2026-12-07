# MiniCoin: blockchain simulator

A small full-stack app that shows how a blockchain works: hash-linked blocks, Proof of Work mining, wallets, balances and tamper detection. It is a teaching tool, not a real cryptocurrency.

## Features

- Chain with a genesis block, SHA-256 hashing and `previousHash` links.
- Proof of Work mining. A block hash must start with a set number of zeros (difficulty 3). The UI shows the nonce and hash search live.
- Simplified wallets: a random private key and a SHA-256 derived public address. These are not real signatures or ECDSA keys.
- Transactions go to a mempool, then get mined into a block. Spending more than the balance is rejected.
- Mining reward of 100 MC per block.
- Balances and per-address history computed by scanning the chain.
- Chain validation, plus a tamper demo that edits a block so you can watch validation fail.
- Reset to genesis. Everything is in memory, so a restart also resets it.

## How it works

```text
Block #0 (genesis) --> Block #1 --> Block #2
hash: a1               prev: a1     prev: b2
                       hash: b2     hash: c3
```

1. Transactions wait in the mempool.
2. A miner bundles them into a block and adds a reward transaction.
3. The miner increments a nonce and re-hashes until the hash has the required leading zeros.
4. The block is appended, pointing at the previous block's hash.
5. Changing any old block changes its hash and breaks the next block's link.

## Tech stack

Node.js, Express 5, `cors`, the built-in `crypto` module. Frontend is plain HTML, CSS and JavaScript.

## Getting started

```bash
git clone https://github.com/Mubarak-D/Mini-Blockchain-Sim.git
cd Mini-Blockchain-Sim
npm install
node backend/server.js
```

Then open http://localhost:3000. There is no start script and no tests. No environment variables are documented.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/chain` | Full chain |
| GET | `/api/validate` | Validate every block and link |
| GET | `/api/info` | Difficulty and reward |
| GET | `/api/balance/:address` | Balance of an address |
| GET | `/api/transactions/:address` | History of an address |
| GET | `/api/pending` | Mempool |
| POST | `/api/wallet` | New key pair |
| POST | `/api/transaction` | Add a transaction (`fromAddress`, `toAddress`, `amount`) |
| POST | `/api/mine` | Mine pending transactions |
| POST | `/api/tamper` | Tamper with a block (demo) |
| POST | `/api/reset` | Back to genesis |

## Project structure

```text
backend/
  models/       Block.js, Blockchain.js, Transaction.js
  routes/       api.js
  server.js
frontend/       index.html, style.css, script.js
```

## Status

Finished as a learning project. Educational only, not for trading.
