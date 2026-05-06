# cNFT Sender API

> A Node.js REST API for creating, minting, and transferring compressed NFTs (cNFTs) on Solana using the Metaplex Bubblegum protocol.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Node.js](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen)
![Network](https://img.shields.io/badge/Solana-devnet%20%7C%20mainnet-purple)

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
   - [System Diagram](#system-diagram)
   - [Component Responsibilities](#component-responsibilities)
   - [Data Flow Sequences](#data-flow-sequences)
   - [Storage Model](#storage-model)
   - [External Dependencies](#external-dependencies)
3. [Prerequisites](#prerequisites)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Quickstart](#quickstart)
7. [API Reference](#api-reference)
   - [Conventions](#conventions)
   - [Health Check](#health-check)
   - [Create Tree](#create-tree)
   - [Get Tree](#get-tree)
   - [Get All Trees](#get-all-trees)
   - [Mint cNFT](#mint-cnft)
   - [Transfer cNFT (Traditional)](#transfer-cnft-traditional)
   - [Transfer cNFT by Asset ID](#transfer-cnft-by-asset-id)
   - [Bulk Transfer cNFTs](#bulk-transfer-cnfts)
   - [Create Wallet](#create-wallet)
   - [Get Wallets](#get-wallets)
8. [Web UI](#web-ui)
9. [Security](#security)
10. [Operations](#operations)
11. [Troubleshooting](#troubleshooting)
12. [Development](#development)
13. [Contributing](#contributing)
14. [License](#license)

---

## Overview

The cNFT Sender API provides a self-hosted HTTP service for working with **compressed NFTs (cNFTs)** on the Solana blockchain. Compressed NFTs use on-chain Merkle trees (via the [Metaplex Bubblegum](https://developers.metaplex.com/bubblegum) program) to store token state at a fraction of the cost of traditional SPL NFTs.

**Key capabilities:**

- **Merkle Tree management** — create and query trees that hold cNFT state.
- **Minting** — mint cNFTs directly to any recipient address.
- **Transfer (traditional)** — transfer by providing tree address, nonce, and leaf index.
- **Transfer by asset ID** — transfer using only the asset ID; tree metadata is resolved automatically via the Helius DAS API.
- **Bulk transfers** — transfer many cNFTs concurrently with configurable parallelism.
- **Wallet management** — create Solana wallets stored locally with AES-256-GCM encrypted private keys.
- **Web UI** — browser dashboard for performing all operations without writing code.

---

## Architecture

### System Diagram

```mermaid
flowchart TD
    Client(["Browser / curl / App"])
    Express["Express.js Server\nserver.js :3000"]
    Service["cNFT Service\nservices/cnft-service.js"]
    DB[("SQLite\ndb.js")]
    Helius_RPC["Helius RPC\n(Solana node)"]
    Helius_DAS["Helius DAS API\n(asset lookup + proof)"]
    Bubblegum["Metaplex Bubblegum\n(on-chain program)"]

    Client -->|HTTP REST| Express
    Express -->|reads/writes wallets & trees| DB
    Express -->|delegates cNFT ops| Service
    Service -->|transaction signing + submit| Helius_RPC
    Service -->|asset details + proof fetch| Helius_DAS
    Helius_RPC -->|executes| Bubblegum
```

### Component Responsibilities

| File | Role |
|------|------|
| `server.js` | Express application: route definitions, request validation, error handling middleware, EJS view rendering |
| `db.js` | SQLite setup via `better-sqlite3`; wallet and tree CRUD; AES-256-GCM encryption/decryption for private keys |
| `services/cnft-service.js` | Core Bubblegum logic: tree creation, minting, transfer, bulk transfer, DAS proof resolution; uses Umi + Bubblegum SDK |
| `views/` | EJS templates rendered server-side for the Web UI |
| `public/` | Static assets (CSS, JS) served by Express |
| `.env` | Runtime configuration — never commit this file |

### Data Flow Sequences

#### Mint cNFT

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Express
    participant S as cnft-service
    participant R as Helius RPC

    C->>E: POST /api/mint-nft {payerSecretKey, treeAddress, recipientAddress, metadata}
    E->>S: mintNFT(payer, tree, recipient, metadata)
    S->>R: fetch tree account state
    R-->>S: account data
    S->>S: build mintToCollectionV1 (or mintV1) instruction
    S->>R: sendAndConfirmTransaction
    R-->>S: signature
    S-->>E: {signature, assetId}
    E-->>C: 201 {success: true, signature, assetId}
```

#### Transfer by Asset ID

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Express
    participant S as cnft-service
    participant DAS as Helius DAS
    participant R as Helius RPC

    C->>E: POST /api/transfer-cnft-by-asset {sender_private_key, recipient_pubkey, asset_id}
    E->>S: transferByAssetId(sender, recipient, assetId)
    S->>DAS: getAsset(assetId)
    DAS-->>S: {treeAddress, nonce, index, leafOwner, ...}
    S->>DAS: getAssetProof(assetId)
    DAS-->>S: {proof, root, ...}
    S->>S: build transfer instruction (Bubblegum)
    S->>R: sendAndConfirmTransaction
    R-->>S: signature
    S-->>E: {signature}
    E-->>C: 200 {success: true, signature}
```

#### Bulk Transfer

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Express
    participant S as cnft-service
    participant R as Helius RPC

    C->>E: POST /api/transfer-cnft-bulk {transfers: [...]}
    E->>S: bulkTransfer(transfers, concurrency)
    loop Concurrency-limited batches
        S->>R: transfer(i)
        R-->>S: result(i)
    end
    S-->>E: [{index, success, signature?, error?}]
    E-->>C: 200 {results, totalSuccess, totalFailed}
```

### Storage Model

The SQLite database (default path: `cnft-sender.db`) contains two tables:

**`wallets`**

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment ID |
| `name` | TEXT | Human-readable label |
| `public_key` | TEXT | Base58 Solana public key |
| `encrypted_private_key` | TEXT | AES-256-GCM ciphertext (hex-encoded) |
| `created_at` | DATETIME | Creation timestamp |

**`trees`**

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-increment ID |
| `address` | TEXT | Base58 Merkle tree public key |
| `max_depth` | INTEGER | Tree depth (determines max capacity: 2^depth leaves) |
| `max_buffer_size` | INTEGER | Concurrent update buffer |
| `creator_public_key` | TEXT | Wallet that paid for tree creation |
| `created_at` | DATETIME | Creation timestamp |

> Private keys are encrypted using a SHA-256 hash of `ENCRYPTION_KEY` as the AES-256-GCM secret. The IV and auth tag are stored alongside the ciphertext.

### External Dependencies

| Service | Purpose | Required |
|---------|---------|----------|
| **Helius RPC** | Solana RPC node for transaction submission and account reads | Yes |
| **Helius DAS API** | Digital Asset Standard — asset lookup and merkle proof fetching | Yes (for transfer-by-asset) |
| **Metaplex Bubblegum** | On-chain compressed NFT program (`BGUMAp9Gq7iTEuizy4pqaxsTyUCBK68MDfK752saRPUY`) | On-chain |
| **Umi** | Metaplex client framework used throughout `cnft-service.js` | npm dependency |
| **better-sqlite3** | Synchronous SQLite bindings for Node.js | npm dependency |

---

## Prerequisites

| Requirement | Version / Notes |
|-------------|-----------------|
| Node.js | `>= 18.0.0` (ESM + fetch support) |
| npm | `>= 9.0.0` |
| Helius account | Free tier sufficient for devnet; paid plan recommended for mainnet bulk ops |
| SOL balance | Payer wallet must hold SOL to pay transaction + storage fees |
| Solana network | `devnet` for development, `mainnet-beta` for production |

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/your-org/cnft-sender-api.git
cd cnft-sender-api

# 2. Install dependencies
npm install

# 3. Create environment file
cp .env.example .env

# 4. Edit .env with your configuration
#    At minimum, set HELIUS_RPC_URL and ENCRYPTION_KEY
nano .env

# 5. Start the server
npm run dev
```

The server starts at `http://localhost:3000` (or the `PORT` you configured).

---

## Configuration

All configuration is read from environment variables (loaded via a `.env` file at startup).

| Variable | Required | Default | Description | Example |
|----------|----------|---------|-------------|---------|
| `PORT` | No | `3000` | HTTP port the Express server listens on | `8080` |
| `HELIUS_RPC_URL` | **Yes** | — | Full Helius RPC endpoint URL including API key | `https://devnet.helius-rpc.com/?api-key=abc123` |
| `SOLANA_NETWORK` | No | `devnet` | Solana cluster to target. Use `mainnet-beta` for production | `devnet` |
| `ENCRYPTION_KEY` | **Yes** | — | Arbitrary secret string used to derive the AES-256-GCM encryption key for stored private keys | `my-super-secret-32-char-passphrase` |
| `DATABASE_PATH` | No | `cnft-sender.db` | File path to the SQLite database | `./data/cnft.db` |
| `BULK_CONCURRENCY` | No | `3` | Maximum number of concurrent transfers during bulk operations | `5` |

**Security notes:**

- Never commit your `.env` file. Add it to `.gitignore`.
- If you change `ENCRYPTION_KEY` after wallets have been created, existing encrypted private keys **cannot be decrypted**. Back up your raw keys before rotating.
- Use a long, random string for `ENCRYPTION_KEY` — at least 32 characters.

---

## Quickstart

The following five steps go from a fresh server to a completed cNFT transfer.

**Step 1 — Start the server**
```bash
npm run dev
```

**Step 2 — Create a wallet** (or use an existing base58 private key directly in API calls)
```bash
curl -s -X POST http://localhost:3000/api/create-wallet \
  -H "Content-Type: application/json" \
  -d '{"name": "my-payer"}' | jq .
```
Note the `wallet_id` (e.g. `1`) and fund the `public_key` with SOL on devnet:
```bash
solana airdrop 1 <public_key> --url devnet
```

**Step 3 — Create a Merkle tree**
```bash
curl -s -X POST http://localhost:3000/api/create-tree \
  -H "Content-Type: application/json" \
  -d '{
    "payerSecretKey": "<base58_private_key>",
    "maxDepth": 14,
    "maxBufferSize": 64
  }' | jq .
```
Note the `treeAddress` in the response.

**Step 4 — Mint a cNFT**
```bash
curl -s -X POST http://localhost:3000/api/mint-nft \
  -H "Content-Type: application/json" \
  -d '{
    "payerSecretKey": "<base58_private_key>",
    "treeAddress": "<tree_address>",
    "recipientAddress": "<recipient_pubkey>",
    "metadata": {
      "name": "My First cNFT",
      "symbol": "MCNFT",
      "uri": "https://example.com/metadata.json"
    }
  }' | jq .
```
Note the `assetId` in the response.

**Step 5 — Transfer the cNFT by asset ID**
```bash
curl -s -X POST http://localhost:3000/api/transfer-cnft-by-asset \
  -H "Content-Type: application/json" \
  -d '{
    "sender_private_key": "<base58_private_key>",
    "recipient_pubkey": "<new_owner_pubkey>",
    "asset_id": "<asset_id_from_step_4>"
  }' | jq .
```

---

## API Reference

### Conventions

- **Base URL**: `http://localhost:3000` (configurable via `PORT`)
- **Content-Type**: All `POST` requests must include `Content-Type: application/json`
- **Authentication**: None — the API is designed for local/internal use. Deploy behind an authenticated reverse proxy for external exposure.
- **Private keys**: Accepted as base58-encoded strings or as a `wallet_id` referencing an encrypted entry in the database.

#### Error Response Envelope

All error responses use a consistent JSON shape:

```json
{
  "success": false,
  "error": "Short error message",
  "details": "Optional longer description or stack trace excerpt"
}
```

#### HTTP Status Codes

| Code | Meaning |
|------|---------|
| `200` | Request succeeded |
| `201` | Resource created successfully |
| `400` | Invalid or missing request parameters |
| `404` | Resource (tree, wallet, asset) not found |
| `409` | Conflict — e.g. duplicate wallet name |
| `500` | Internal server error |
| `502` | RPC or DAS upstream error |

---

### Health Check

```
GET /api/health
```

Returns server liveness status. Use this for uptime monitoring or load balancer health checks.

**Response `200`**

```json
{
  "status": "ok",
  "timestamp": "2024-01-15T12:00:00.000Z"
}
```

**cURL**
```bash
curl http://localhost:3000/api/health
```

---

### Create Tree

```
POST /api/create-tree
```

Creates a new on-chain Merkle tree account to hold cNFT state. The payer wallet is charged SOL for account rent (cost scales with `maxDepth`).

**Request Body**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `payerSecretKey` | string | Yes | Base58-encoded private key of the fee payer | `"5wiZBn..."` |
| `maxDepth` | integer | Yes | Tree depth. Capacity = 2^maxDepth leaves. Common values: `14` (16,384), `20` (1,048,576) | `14` |
| `maxBufferSize` | integer | Yes | Concurrent update buffer size. Must match a valid Bubblegum pair (e.g. depth=14→buffer=64, depth=20→buffer=256) | `64` |

> Valid `(maxDepth, maxBufferSize)` pairs: `(3,8)`, `(5,8)`, `(14,64)`, `(15,64)`, `(16,64)`, `(17,64)`, `(18,64)`, `(19,64)`, `(20,256)`, `(24,512)`, `(26,512)`, `(30,512)`.

**Response `201`**

```json
{
  "success": true,
  "treeAddress": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
  "signature": "5KtP9...2vRx",
  "maxDepth": 14,
  "maxBufferSize": 64
}
```

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `400` | `Missing required fields` | `payerSecretKey`, `maxDepth`, or `maxBufferSize` absent |
| `400` | `Invalid maxDepth/maxBufferSize combination` | Pair not supported by Bubblegum |
| `400` | `Invalid payerSecretKey` | Key cannot be decoded as base58 |
| `500` | `Failed to create tree` | Transaction simulation or submission failure |
| `502` | `RPC error` | Helius RPC unreachable or returned an error |

**cURL**
```bash
curl -X POST http://localhost:3000/api/create-tree \
  -H "Content-Type: application/json" \
  -d '{
    "payerSecretKey": "5wiZBnvYbkcyRe3VhqkAGDkaHaADJzgpxDx7dRvvy4rPecMdj69dcAtWBW1ExxzEoEvnJD6i8VT3rQcd4CbN4YsF",
    "maxDepth": 14,
    "maxBufferSize": 64
  }'
```

---

### Get Tree

```
GET /api/tree/:treeAddress
```

Retrieves stored tree metadata by its on-chain address.

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `treeAddress` | string | Base58 public key of the Merkle tree |

**Response `200`**

```json
{
  "success": true,
  "tree": {
    "id": 1,
    "address": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
    "max_depth": 14,
    "max_buffer_size": 64,
    "creator_public_key": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
    "created_at": "2024-01-15T12:00:00.000Z"
  }
}
```

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `404` | `Tree not found` | Address not in database |

**cURL**
```bash
curl http://localhost:3000/api/tree/7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH
```

---

### Get All Trees

```
GET /api/trees
```

Lists all trees stored in the local database as a JSON array.

**Response `200`**

```json
{
  "success": true,
  "trees": [
    {
      "id": 1,
      "address": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
      "max_depth": 14,
      "max_buffer_size": 64,
      "creator_public_key": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
      "created_at": "2024-01-15T12:00:00.000Z"
    }
  ]
}
```

**cURL**
```bash
curl http://localhost:3000/api/trees
```

---

### Mint cNFT

```
POST /api/mint-nft
```

Mints a new compressed NFT into the specified Merkle tree and assigns ownership to the recipient.

**Request Body**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `payerSecretKey` | string | Yes | Base58 private key of the fee payer (must own or have authority over the tree) | `"5wiZBn..."` |
| `treeAddress` | string | Yes | Base58 public key of the target Merkle tree | `"7nE9Gv..."` |
| `recipientAddress` | string | Yes | Base58 public key of the initial cNFT owner | `"9mBdi1..."` |
| `metadata.name` | string | Yes | Display name of the NFT (max 32 chars) | `"My NFT #1"` |
| `metadata.symbol` | string | Yes | Token symbol (max 10 chars) | `"MNFT"` |
| `metadata.uri` | string | Yes | URL pointing to the off-chain JSON metadata file | `"https://example.com/1.json"` |
| `metadata.sellerFeeBasisPoints` | integer | No | Royalty in basis points (0–10000). Default `0` | `500` |
| `metadata.creators` | array | No | Array of `{address, verified, share}` creator objects | See example |
| `metadata.isMutable` | boolean | No | Whether metadata can be updated after mint. Default `true` | `false` |

**Response `201`**

```json
{
  "success": true,
  "signature": "5KtP9xzV...2vRx",
  "assetId": "BFv5b9ySxPVeBcjyxkPLPomN2p2768bAkZ267EGPuqXg"
}
```

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `400` | `Missing required fields` | Required body fields absent |
| `400` | `Invalid treeAddress` | Cannot decode as base58 |
| `400` | `Tree capacity exceeded` | Tree is full |
| `500` | `Mint failed` | Transaction error; check server logs |
| `502` | `RPC error` | Helius RPC unreachable |

**cURL**
```bash
curl -X POST http://localhost:3000/api/mint-nft \
  -H "Content-Type: application/json" \
  -d '{
    "payerSecretKey": "5wiZBnvYbkcyRe3VhqkAGDkaHaADJzgpxDx7dRvvy4rPecMdj69dcAtWBW1ExxzEoEvnJD6i8VT3rQcd4CbN4YsF",
    "treeAddress": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
    "recipientAddress": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
    "metadata": {
      "name": "My First cNFT",
      "symbol": "MCNFT",
      "uri": "https://example.com/metadata.json"
    }
  }'
```

---

### Transfer cNFT (Traditional)

```
POST /api/transfer-cnft
```

Transfers a cNFT by providing the tree address, nonce, and leaf index directly. Use this when you already know the on-chain location of the asset.

**Request Body**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `sender_private_key` | string | Yes | Base58 private key of the current leaf owner | `"5wiZBn..."` |
| `recipient_pubkey` | string | Yes | Base58 public key of the new owner | `"9mBdi1..."` |
| `tree_address` | string | Yes | Base58 public key of the Merkle tree holding the asset | `"7nE9Gv..."` |
| `nonce` | integer | Yes | Leaf nonce (sequential ID within the tree, 0-indexed) | `0` |
| `index` | integer | Yes | Leaf index in the tree (usually equal to nonce) | `0` |

> **Tip**: If you don't know the nonce/index, use [`POST /api/transfer-cnft-by-asset`](#transfer-cnft-by-asset-id) instead — it resolves these values automatically.

**Response `200`**

```json
{
  "success": true,
  "signature": "3aXp7q...9Yz"
}
```

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `400` | `Missing required fields` | Any required field absent |
| `400` | `Invalid root recomputed from proof` | Sender does not own the asset, or the proof is stale |
| `500` | `Transfer failed` | Transaction error |
| `502` | `RPC error` | Helius RPC unreachable |

**cURL**
```bash
curl -X POST http://localhost:3000/api/transfer-cnft \
  -H "Content-Type: application/json" \
  -d '{
    "sender_private_key": "5wiZBnvYbkcyRe3VhqkAGDkaHaADJzgpxDx7dRvvy4rPecMdj69dcAtWBW1ExxzEoEvnJD6i8VT3rQcd4CbN4YsF",
    "recipient_pubkey": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
    "tree_address": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
    "nonce": 0,
    "index": 0
  }'
```

---

### Transfer cNFT by Asset ID

```
POST /api/transfer-cnft-by-asset
```

Transfers a cNFT using **only the asset ID**. The server automatically:

1. Fetches asset details from the Helius DAS API (tree address, nonce, index, current owner).
2. Fetches the current Merkle proof via a direct HTTP call to the Helius DAS API.
3. Builds and submits the Bubblegum transfer instruction.

**Request Body**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `sender_private_key` | string | Yes* | Base58 private key of the current leaf owner. Required unless `wallet_id` is provided | `"5wiZBn..."` |
| `wallet_id` | integer | Yes* | ID of a wallet stored in the local database. Alternative to `sender_private_key` | `1` |
| `recipient_pubkey` | string | Yes | Base58 public key of the new owner | `"9mBdi1..."` |
| `asset_id` | string | Yes | Base58 asset ID of the cNFT to transfer | `"BFv5b9..."` |
| `leaf_owner_private_key` | string | No | Base58 private key of the leaf owner if different from the sender (e.g. delegate scenarios) | `"4aRt7k..."` |

\* Provide exactly one of `sender_private_key` or `wallet_id`.

**Response `200`**

```json
{
  "success": true,
  "signature": "3aXp7q...9Yz",
  "assetId": "BFv5b9ySxPVeBcjyxkPLPomN2p2768bAkZ267EGPuqXg"
}
```

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `400` | `Missing required fields` | `asset_id`, `recipient_pubkey`, or both sender fields absent |
| `400` | `Provide either sender_private_key or wallet_id, not both` | Both sender fields supplied |
| `404` | `Wallet not found` | `wallet_id` does not match any stored wallet |
| `404` | `Asset not found` | DAS API returned no asset for the given ID |
| `400` | `Invalid root recomputed from proof` | Sender is not the current owner |
| `500` | `Transfer failed` | Transaction execution error |
| `502` | `DAS API error` | Helius DAS endpoint unreachable or rate-limited |

**cURL — using private key**
```bash
curl -X POST http://localhost:3000/api/transfer-cnft-by-asset \
  -H "Content-Type: application/json" \
  -d '{
    "sender_private_key": "5wiZBnvYbkcyRe3VhqkAGDkaHaADJzgpxDx7dRvvy4rPecMdj69dcAtWBW1ExxzEoEvnJD6i8VT3rQcd4CbN4YsF",
    "recipient_pubkey": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
    "asset_id": "BFv5b9ySxPVeBcjyxkPLPomN2p2768bAkZ267EGPuqXg"
  }'
```

**cURL — using stored wallet**
```bash
curl -X POST http://localhost:3000/api/transfer-cnft-by-asset \
  -H "Content-Type: application/json" \
  -d '{
    "wallet_id": 1,
    "recipient_pubkey": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
    "asset_id": "BFv5b9ySxPVeBcjyxkPLPomN2p2768bAkZ267EGPuqXg"
  }'
```

---

### Bulk Transfer cNFTs

```
POST /api/transfer-cnft-bulk
```

Submits multiple cNFT transfers with controlled concurrency (default: `BULK_CONCURRENCY` concurrent transfers). Each transfer in the array uses the same schema as [`POST /api/transfer-cnft`](#transfer-cnft-traditional). The endpoint returns a result per item — partial failure is supported; the overall HTTP status is `200` even if some individual transfers failed.

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `transfers` | array | Yes | Array of transfer objects (see schema below) |
| `concurrency` | integer | No | Override the default concurrency for this request (max 10) |

Each object in `transfers`:

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `sender_private_key` | string | Yes | Base58 private key of the current leaf owner | `"5wiZBn..."` |
| `recipient_pubkey` | string | Yes | Base58 public key of the new owner | `"9mBdi1..."` |
| `tree_address` | string | Yes | Merkle tree holding the asset | `"7nE9Gv..."` |
| `nonce` | integer | Yes | Leaf nonce | `0` |
| `index` | integer | Yes | Leaf index | `0` |

**Response `200`**

```json
{
  "success": true,
  "totalSuccess": 2,
  "totalFailed": 1,
  "results": [
    {
      "index": 0,
      "success": true,
      "signature": "3aXp7q...9Yz"
    },
    {
      "index": 1,
      "success": true,
      "signature": "7bKr2m...4Wx"
    },
    {
      "index": 2,
      "success": false,
      "error": "Invalid root recomputed from proof"
    }
  ]
}
```

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `400` | `transfers must be a non-empty array` | Missing or empty `transfers` field |
| `400` | `concurrency must be between 1 and 10` | Out-of-range override value |

**cURL**
```bash
curl -X POST http://localhost:3000/api/transfer-cnft-bulk \
  -H "Content-Type: application/json" \
  -d '{
    "transfers": [
      {
        "sender_private_key": "5wiZBnvYbkcyRe3VhqkAGDkaHaADJzgpxDx7dRvvy4rPecMdj69dcAtWBW1ExxzEoEvnJD6i8VT3rQcd4CbN4YsF",
        "recipient_pubkey": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
        "tree_address": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
        "nonce": 0,
        "index": 0
      },
      {
        "sender_private_key": "5wiZBnvYbkcyRe3VhqkAGDkaHaADJzgpxDx7dRvvy4rPecMdj69dcAtWBW1ExxzEoEvnJD6i8VT3rQcd4CbN4YsF",
        "recipient_pubkey": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
        "tree_address": "7nE9GvcwsqzYxmJLSrXnfkfpNgYxWq8kMes7v8DXxWqH",
        "nonce": 1,
        "index": 1
      }
    ]
  }'
```

---

### Create Wallet

```
POST /api/create-wallet
```

Generates a new Solana keypair, stores it in the local SQLite database with the private key encrypted at rest, and returns the public key and database ID.

**Request Body**

| Field | Type | Required | Description | Example |
|-------|------|----------|-------------|---------|
| `name` | string | Yes | Human-readable label for the wallet | `"airdrop-wallet-1"` |

**Response `201`**

```json
{
  "success": true,
  "wallet": {
    "id": 1,
    "name": "airdrop-wallet-1",
    "public_key": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
    "created_at": "2024-01-15T12:00:00.000Z"
  }
}
```

> The private key is **never returned** by the API after creation. Store it separately if you need it outside the database.

**Error Responses**

| Status | Error | Cause |
|--------|-------|-------|
| `400` | `name is required` | Missing `name` field |
| `409` | `Wallet name already exists` | Duplicate wallet name |

**cURL**
```bash
curl -X POST http://localhost:3000/api/create-wallet \
  -H "Content-Type: application/json" \
  -d '{"name": "airdrop-wallet-1"}'
```

---

### Get Wallets

```
GET /api/wallets
```

Returns all wallets stored in the database. **Private keys are never included in the response.**

**Response `200`**

```json
{
  "success": true,
  "wallets": [
    {
      "id": 1,
      "name": "airdrop-wallet-1",
      "public_key": "9mBdi1Gm3raWRJRxXTgVNY6x1ygP4Rk5bmJmtLuqRCzH",
      "created_at": "2024-01-15T12:00:00.000Z"
    }
  ]
}
```

**cURL**
```bash
curl http://localhost:3000/api/wallets
```

---

## Web UI

A browser-based dashboard is served by the Express application. All pages use server-side EJS rendering.

| Route | Purpose |
|-------|---------|
| `/` | Dashboard — overview of wallets and trees |
| `/wallets` | List all wallets; create new wallets with a form |
| `/trees` | List all Merkle trees with depth/buffer details |
| `/mint` | Form to mint a cNFT to any recipient |
| `/transfer` | Form for traditional cNFT transfer (tree + nonce + index) |
| `/create-real-wallets` | Batch wallet creation form |

> **Screenshots**: UI screenshots will be added in a future update. Start the server with `npm run dev` and navigate to `http://localhost:3000` to explore.

---

## Security

### Encryption Scheme

Private keys stored in the database are encrypted using **AES-256-GCM**:

1. The `ENCRYPTION_KEY` environment variable is hashed with **SHA-256** to produce a 32-byte key.
2. A random 12-byte **IV** is generated per encryption operation.
3. The ciphertext, IV, and authentication tag are stored together (hex-encoded) in the `encrypted_private_key` column.
4. Decryption authenticates the tag before returning plaintext, preventing tampered-ciphertext attacks.

### Threat Model

| Threat | Mitigation |
|--------|------------|
| Database file exfiltration | Private keys are AES-256-GCM encrypted; without `ENCRYPTION_KEY` they are unreadable |
| API abuse (unauthorized transfers) | Deploy behind an authentication layer (e.g. nginx + HTTP basic auth, or a VPN); API has no built-in auth |
| Private key in request body | Keys appear only in request bodies (not URLs/logs at `info` level); use TLS in production |
| `ENCRYPTION_KEY` leakage | Store in a secrets manager (Vault, AWS SSM) and inject at runtime; never hard-code |
| Stale Merkle proof | Proofs are fetched fresh per request from the DAS API; concurrent tree updates can still cause `Invalid root` errors (retry) |

### Deployment Hardening

- Run behind a TLS-terminating reverse proxy (nginx, Caddy) — **never expose HTTP on a public interface**.
- Restrict the port to `localhost` or a private network.
- Set `ENCRYPTION_KEY` from a secrets manager, not a static string.
- Set the `DATABASE_PATH` to a directory with filesystem-level access controls.
- Consider read-only filesystem mounts in containerized deployments.

---

## Operations

### Logging

The server logs to stdout. Each request is logged with method, path, status, and duration. Detailed error messages (including RPC responses) are logged at the `error` level.

### Retry and Backoff

`cnft-service.js` implements automatic retry with **exponential backoff** for transient errors:

- Default: up to **3 retries**.
- Backoff: `500ms × 2^attempt` (500ms, 1s, 2s).
- Retried conditions: network timeouts, RPC `429 Too Many Requests`, `502 Bad Gateway`.

### Rate Limiting with Helius

Helius free-tier devnet endpoints allow ~50 requests/second. For production or high-volume minting/transferring:

| Scenario | Recommendation |
|----------|---------------|
| Bulk transfers | Keep `BULK_CONCURRENCY` at `3–5` on free tier |
| High-volume minting | Upgrade Helius plan; consider `BULK_CONCURRENCY=10` |
| DAS proof fetches | Each transfer-by-asset call makes 2 DAS requests; budget accordingly |
| Mainnet | Use a dedicated Helius endpoint with reserved capacity |

### Tuning `BULK_CONCURRENCY`

Start at the default (`3`) and increase by 2 until you observe `429` errors in the logs, then reduce by 1. The practical ceiling with a Helius Growth plan is around `10`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `"Invalid root recomputed from proof"` | Sender is not the current leaf owner, or the proof is stale due to concurrent tree activity | Verify ownership with a DAS `getAsset` lookup; retry the request |
| `"params is not iterable"` | RPC compatibility issue with Umi's `getLeafProof` | The service now uses direct HTTP calls to the DAS API; ensure `HELIUS_RPC_URL` is a Helius endpoint |
| `"getLeafProof is not a function"` | Mismatched `@metaplex-foundation/mpl-bubblegum` version | Run `npm install` to restore the pinned dependency versions |
| Transaction simulation failure | Wrong network, insufficient SOL, or malformed instruction | Check `SOLANA_NETWORK` matches the tree's network; ensure payer has SOL; inspect server logs |
| `"Asset not found"` from DAS | Asset ID is incorrect, or the asset is on a different network than `HELIUS_RPC_URL` | Confirm the asset exists on the correct network via Helius Explorer |
| Insufficient SOL | Payer wallet balance too low for rent + fees | Airdrop (devnet: `solana airdrop 2`) or fund the wallet |
| Invalid Helius API key | `HELIUS_RPC_URL` contains a wrong or expired key | Verify the key in your Helius dashboard; regenerate if needed |
| Devnet/mainnet mismatch | `SOLANA_NETWORK=devnet` but `HELIUS_RPC_URL` points to mainnet (or vice versa) | Align both variables |
| `"database is locked"` | Multiple server processes sharing the same SQLite file | Ensure only one server process runs per `DATABASE_PATH`; avoid concurrent `npm run dev` instances |
| `"unable to decrypt private key"` | `ENCRYPTION_KEY` was changed after wallets were created | Restore the original `ENCRYPTION_KEY`, or re-import wallets with the new key |

---

## Development

### Project Structure

```
cnft-sender-api/
├── server.js                  # Express app: routes, middleware, view rendering
├── db.js                      # SQLite database setup, wallet/tree CRUD, AES-256-GCM encryption
├── services/
│   └── cnft-service.js        # Core Bubblegum operations (create tree, mint, transfer, bulk)
├── views/                     # EJS templates for the Web UI
│   ├── index.ejs              # Dashboard
│   ├── wallets.ejs
│   ├── trees.ejs
│   ├── mint.ejs
│   └── transfer.ejs
├── public/                    # Static assets (CSS, client-side JS)
├── test-asset-fetch.js        # Script: test Helius DAS asset lookup
├── test-transfer-api.js       # Script: test traditional transfer endpoint
├── test-asset-transfer-api.js # Script: test transfer-by-asset endpoint
├── .env.example               # Environment variable template
├── .env                       # Local configuration (gitignored)
├── package.json
└── README.md
```

### npm Scripts

| Script | Command | Description |
|--------|---------|-------------|
| `dev` | `node --watch server.js` | Start server with file-watch auto-restart |
| `start` | `node server.js` | Start server (production) |

### Running Tests

```bash
# Test Helius DAS asset fetching
node test-asset-fetch.js

# Test traditional transfer endpoint
node test-transfer-api.js

# Test transfer-by-asset endpoint
node test-asset-transfer-api.js
```

Test scripts connect to a running server instance. Start the server in a separate terminal before running tests.

---

## Contributing

1. Fork the repository and create a feature branch (`git checkout -b feat/my-feature`).
2. Keep changes focused — one feature or fix per pull request.
3. Follow the existing code style: CommonJS modules, 2-space indent, async/await over callbacks.
4. Update this README (and add tests) for any new endpoints or configuration variables.
5. Open a pull request with a clear description of the change and motivation.

Bug reports and feature requests are welcome via GitHub Issues.

---

## License

[MIT](LICENSE)
