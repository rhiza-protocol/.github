<div align="center">

# 🌿 Rhiza Protocol

### The Root of True Decentralization

**A revolutionary currency protocol — no blockchain, no mining, no staking.**

[![Website](https://img.shields.io/badge/Website-rhiza--protocol.github.io-10b981?style=for-the-badge&logo=github-pages&logoColor=white)](https://rhiza-protocol.github.io)
[![Whitepaper](https://img.shields.io/badge/Whitepaper-Read%20Now-8b5cf6?style=for-the-badge&logo=gitbook&logoColor=white)](https://github.com/rhiza-protocol/rhiza/blob/main/WHITEPAPER.md)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](https://github.com/rhiza-protocol/rhiza/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/Built%20with-Rust-ef4444?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/rhiza-protocol/rhiza)

---

</div>

## Why Rhiza?

Crypto promised decentralization but delivered the opposite — mining pools control 65%+ of hashpower, PoS lets whales dominate, and every network requires internet. **Rhiza fixes this.**

<table>
<tr>
<td width="50%">

### ❌ Old Crypto
- Mining centralization (3 pools = 65%+)
- Wealth = Power (PoS favors whales)
- Slow blocks, high fees
- Always requires internet
- Public ledger, no privacy

</td>
<td width="50%">

### ✅ Rhiza
- **No mining at all** — Proof of Relay
- **Equal participation** for everyone
- **Instant finality, zero fees**
- **Mesh networking** — works offline
- **ZK-private** by default

</td>
</tr>
</table>

## Core Architecture

| Component | Technology | Purpose |
|-----------|-----------|---------|
| 📊 **Structure** | DAG (Directed Acyclic Graph) | Parallel transactions, no blocks |
| 🔄 **Consensus** | Proof of Relay (PoR) | Earn by relaying, not mining |
| 📡 **Network** | Mesh (TCP, WiFi, BT, LoRa) | Works without internet |
| 🔐 **Signatures** | Ed25519 | Military-grade authentication |
| ⚡ **Hashing** | BLAKE3 | Fastest secure hash function |
| 🏷️ **Addresses** | Bech32m (`rhz1...`) | Human-readable, error-detecting |

## Protocol Constants

```
Max Supply:         21,000,000 RHZ
Transaction Fees:   0 (zero, always)
Base Relay Reward:  0.01 RHZ
Finality:           ~seconds (cumulative weight)
```

## Quick Start

```bash
# Clone and build
git clone https://github.com/rhiza-protocol/rhiza.git
cd rhiza && cargo build --release

# Create your wallet
cargo run --bin rhiza-cli -- wallet create
# 🌿 Rhiza Wallet Created!
# 📍 Address: rhz1qw508d6qejxtdg4y5r3z...

# Start your node
cargo run --bin rhiza-node -- init
cargo run --bin rhiza-node -- start
```

## Repositories

| Repo | Description |
|------|-------------|
| **[rhiza](https://github.com/rhiza-protocol/rhiza)** | Core protocol, node daemon, CLI wallet (Rust) |
| **[rhiza-protocol.github.io](https://github.com/rhiza-protocol/rhiza-protocol.github.io)** | Official website |

---

<div align="center">

**The root system grows. Join the revolution.**

*Rhiza (ρίζα) — Greek for "root"*

[🌐 Website](https://rhiza-protocol.github.io) · [📄 Whitepaper](https://github.com/rhiza-protocol/rhiza/blob/main/WHITEPAPER.md) · [⭐ Star the Repo](https://github.com/rhiza-protocol/rhiza)

</div>
