# Celestia Mainnet Services

[![Chain](https://img.shields.io/badge/Chain-celestia%20mainnet-blue)](https://snapshots.apollo-validator.eu/celestia/)
[![Snapshots](https://img.shields.io/badge/Snapshots-active-brightgreen)](https://snapshots.apollo-validator.eu/celestia/)
[![RPC](https://img.shields.io/badge/Public%20RPC-active-brightgreen)](https://rpc.apollo-validator.eu/celestia/status)

Public infrastructure for the **Celestia mainnet** (chain-id `celestia`) by Apollo Validator.

## Services

| # | Service | Endpoint | Status |
|---|---------|----------|--------|
| 1 | [Snapshots](#snapshots) | [snapshots.apollo-validator.eu/celestia/](https://snapshots.apollo-validator.eu/celestia/) | 🟢 Active |
| 2 | [Peers List](#peers-list) | [snapshots.apollo-validator.eu/celestia/peers.html](https://snapshots.apollo-validator.eu/celestia/peers.html) | 🟢 Active |
| 3 | [Public RPC](#public-rpc) | [rpc.apollo-validator.eu/celestia/](https://rpc.apollo-validator.eu/celestia/status) | 🟢 Active |
| 4 | [State Sync](#state-sync) | [snapshots.apollo-validator.eu/celestia/statesync.html](https://snapshots.apollo-validator.eu/celestia/statesync.html) | 🟢 Active |
| 5 | [Validator Guide](guide.md) | [guide.md](guide.md) | 🟢 Active |
| 6 | Validator Monitor Bot | [@celestia_monitoring_bot](https://t.me/celestia_monitoring_bot) | 🟢 Active |

## Public RPC

Tendermint RPC, proxied from our node:

```bash
# Node status
curl -s https://rpc.apollo-validator.eu/celestia/status | jq .result.sync_info

# Latest block
curl -s https://rpc.apollo-validator.eu/celestia/block | jq .result.block.header

# Validator set
curl -s https://rpc.apollo-validator.eu/celestia/validators | jq '.result.validators | length'
```

- Chain ID: `celestia`
- Endpoint base: `https://rpc.apollo-validator.eu/celestia/`
- Upstream: `127.0.0.1:36657` (local node, pruning: custom, keep-recent 100 — historical blocks are pruned)

## Snapshots

- **Page:** [snapshots.apollo-validator.eu/celestia/](https://snapshots.apollo-validator.eu/celestia/)
- **Every 6 hours**, only the latest archive is kept (`data/` of a pruned node, lz4)
- Typical size: **~48 GB** compressed and growing with chain height (pruning `custom` keep-recent 100 / interval 19, `min-retain-blocks` 600000, indexer off) — always take the exact size from the API below

```bash
# Latest metadata (height / size / sha256)
curl -s https://snapshots.apollo-validator.eu/api/celestia/snapshots/latest | jq

# Download (current file — see latest.json for the exact name)
wget https://snapshots.apollo-validator.eu/celestia/snapshots/celestia-mainnet-HEIGHT.tar.lz4
```

### Restore from Snapshot

Full 8-step procedure (incl. `celestia-appd tendermint unsafe-reset-all --keep-addr-book`
and `priv_validator_state.json` backup) is on the [snapshot page](https://snapshots.apollo-validator.eu/celestia/).

## State Sync

Join the network in minutes without downloading a tarball. Our node publishes
CometBFT state-sync snapshots every **1500 blocks** (keeps last 2).

**Full step-by-step page:** [snapshots.apollo-validator.eu/celestia/statesync.html](https://snapshots.apollo-validator.eu/celestia/statesync.html)

Quick config (`~/.celestia-app/config/config.toml`):

```toml
[statesync]
enable = true
rpc_servers = "https://rpc.apollo-validator.eu/celestia/,https://celestia-mainnet-rpc.itrocket.net"
trust_height = <TRUST_HEIGHT>
trust_hash = "<TRUST_HASH>"
```

```bash
HEIGHT=$(curl -s https://rpc.apollo-validator.eu/celestia/status | jq -r .result.sync_info.latest_block_height)
HASH=$(curl -s "https://rpc.apollo-validator.eu/celestia/block?height=$HEIGHT" | jq -r .result.block_id.hash)
echo "trust_height = $HEIGHT"
echo "trust_hash = \"$HASH\""
```

Then start `celestia-appd` — it downloads a recent state snapshot and syncs the tail.

## Peers List

- **Page:** [snapshots.apollo-validator.eu/celestia/peers.html](https://snapshots.apollo-validator.eu/celestia/peers.html)
- **Raw:** [peers.md](https://snapshots.apollo-validator.eu/celestia/peers.md)
- Verified every 6 hours (TCP probe)

### Quick Setup

<!-- PEERS:BEGIN -->
Auto-updated every 6 hours · last run: 2026-12-02 00:04 UTC

```bash
PEERS="d9bfa29e0cf9c4ce0cc9c26d98e5d97228f93b0b@65.109.88.38:12056,060e559c6111d3ace413f9fdc61cf5c5ac54d93e@69.72.83.70:26656,b5436af232fcb06fb1dd788388524e2434a90272@195.154.103.146:26656,0791a7bfeef924152bae87a5e408031e1f79f415@108.171.199.226:26656,da2e194590fa122b68a487d3d417fe6cd0b8e457@85.195.79.254:26656,4a0ac3d1451c91882454e2af841ec6e0c3e977eb@103.190.242.70:12656,f63f84d496b4f5e5408c7ce60bbfcf5d4ec3c4d4@109.228.35.84:26656,1866c9bb1db3f040142adb10ab4a9934eb01e9a7@147.135.222.167:26656,1feff4b55abf62298ab8b8f92f095878d68b974f@195.154.103.156:26656,26fcc26e2823e212118b43be6c26e61fc051f4b5@85.195.116.219:26656,ae9f99ea8ba1cd3a28b58676bc374279ca454d77@88.99.2.250:11656,292c560bca440b3e73a2c42f3118a0ed68b22174@102.207.62.106:10656,7f067f54987cccfe489fbe302ff1bf6c56aaf02f@79.127.178.236:23656,3666a13ae086942cf6cda89b07b85491b5214669@65.21.227.52:26656,1f216d7c3530b1d7dd62e337f4282a61c2d48a98@64.31.28.74:26656,fc25a389790d9f1e8dc39496313e1e0fe2b138f7@135.181.138.95:2890,1a3697e07371c1a69da0beb8b89df9d1336c1a1e@148.251.236.116:26656,c11d266d45279fae912d7b6ac6ff011306e2cc12@31.7.196.106:26656,ab82169cc06182d4272f7c738f4040a04274aaea@3.221.124.218:26656,721bf9063ce0c5f16019a1f288556e7116697047@67.213.124.3:26656,930dab493fd7e407734ac93ca12fe6b46b62c709@188.245.224.42:26656,ce99d7da2530f75d05880d13d9eda384d5a1afe4@57.128.22.78:23356"

sed -i "s/^persistent_peers = .*/persistent_peers = \"$PEERS\"/" ~/.celestia-app/config/config.toml

sudo systemctl restart celestia-appd
```
<!-- PEERS:END -->

## Official Seeds

```
acca7837e4eb5f9dc7f5a94ed1d82edda6931ff8@seed.celestia.pops.one:26656
12ad7c73c7e1f2460941326937a039139aa78884@celestia-mainnet-seed.itrocket.net:40656
```

Source: [celestiaorg/networks/celestia/seeds.txt](https://github.com/celestiaorg/networks/blob/main/celestia/seeds.txt)

## Installation Guide

Full install **and** upgrade guide in [guide.md](guide.md): hardware, Go, pinned
`celestia-app` build, genesis + sha256, config, sync (snapshot / state sync /
block sync), validator registration, on-chain upgrade procedure, cheat sheet.

## Chain Information

| | |
|---|---|
| Chain ID | `celestia` |
| Binary | `celestia-appd` **v10.5.0** (compatible version per [networks overview](https://docs.celestia.org/operate/networks/overview); never run a binary newer than the chain requires — check gov proposals / official release notes before upgrading) |
| Genesis | [celestiaorg/networks/celestia/genesis.json](https://raw.githubusercontent.com/celestiaorg/networks/main/celestia/genesis.json) |
| Genesis SHA256 | `9727aac9bbfb021ce7fc695a92f901986421283a891b89e0af97bc9fad187793` (87,995,175 bytes) |
| Ports | P2P `36656`, RPC `36657` (proxied publicly), gRPC `36090` |
| Node home / service | `~/.celestia-app` (`/root/.celestia-app` on our node), `celestia-appd.service` |
| Pruning | `custom`, keep-recent `100`, interval `19`; `min-retain-blocks = 600000`; indexer `null` |
| Our validator | `celestiavaloper1mcjmn4s8ee5ce0wsuat98kqxggfrhk04te0d38` (Apollo Validator) |

## Validator Monitor Bot

Telegram watchlist bot for Celestia mainnet: **[@celestia_monitoring_bot](https://t.me/celestia_monitoring_bot)**.

- Node status, live peers, latest snapshot
- Watchlist (`/add` moniker / hex / celestiavaloper…) with missed-block alerts
- `/check` uptime over the last 50 blocks
- Alerts are **watchlist-based only** (no auto-watch of the whole active set)

## Links

- Website: [apollo-validator.eu/networks/celestia/](https://apollo-validator.eu/networks/celestia/)
- Snapshots: [snapshots.apollo-validator.eu/celestia/](https://snapshots.apollo-validator.eu/celestia/)
- RPC: [rpc.apollo-validator.eu/celestia/](https://rpc.apollo-validator.eu/celestia/status)
- Docs: [celestia.org/docs](https://docs.celestia.org/)
- Repo: [celestiaorg/celestia-app](https://github.com/celestiaorg/celestia-app)

---
Provided by [Apollo Validator](https://apollo-validator.eu)
