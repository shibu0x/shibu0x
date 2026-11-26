# Shivendra Mishra

**Full-stack & systems engineer · Rust · TypeScript · Solana**

I build real-time backends, on-chain systems and low-level Rust, with a focus on code that stays correct when real money is on the line. Based in India and open to **full-stack, Solana, and systems engineering roles** (remote preferred).

[shivendra.cc](https://shivendra.cc) · [LinkedIn](https://linkedin.com/in/shibu0x) · [X](https://x.com/shibu0x) · [Medium](https://medium.com/@shibu0x) · [shivendramishra.sm93@gmail.com](mailto:shivendramishra.sm93@gmail.com)

---

### Selected work

| Project | What it is | Stack |
|---|---|---|
| [**async-runtime**](https://github.com/shibu0x/async-runtime) | Async runtime from scratch with no dependencies beyond libc. Hand-built `Waker`/`RawWakerVTable` and a `kqueue` reactor over raw FFI. Blocks in `kevent` when idle, so it uses **0% CPU** where busy-polling burns a full core. | Rust, libc |
| [**veiled**](https://github.com/shibu0x/veiled) | Local-first terminal password manager. Argon2id, XChaCha20-Poly1305, zeroized memory, never touches the network. `cargo install veiled` · **40+ ★** | Rust, crypto |
| [**rsocket**](https://github.com/shibu0x/rsocket) | WebSocket protocol built from raw TCP: HTTP upgrade and frame parsing, byte by byte. | Rust, networking |
| [**order-matching**](https://github.com/shibu0x/order-matching) | Distributed matching engine: price-time priority, partial fills, Redis-backed queue, fills streamed over WebSocket, and no double-matching across API instances. | Rust, Axum, Redis |
| [**arcus**](https://github.com/shibu0x/arcus) *(in progress)* | Central limit order book engine: `BTreeMap` price levels, integer fixed-point prices, price-time priority with partial fills, and book-invariant checks covered by matching tests. | Rust |
| [**hoist**](https://github.com/shibu0x/hoist) | Terminal-first Google Drive client. Interrupted uploads and downloads resume where they stopped. | Rust, CLI |
| [**solx**](https://github.com/shibu0x/solana-transaction-analyzer) | Compute-unit profiler for Solana mainnet transactions. Breaks CU use down per instruction and flags hotspots. | Rust, Solana |
| [**kickoff**](https://github.com/shibu0x/kickoff) | Telegram bot that turns any group chat into a mini sportsbook for the World Cup. | TypeScript, Telegram |
| [**checkgit**](https://github.com/shibu0x/checkgit) | GitHub stats in your terminal. **7 ★** | Rust, CLI |

More on my [repositories page](https://github.com/shibu0x?tab=repositories).

---

### Open source
Merged PRs to [Solana Foundation Explorer](https://github.com/solana-foundation/explorer/pull/640), [Surfpool](https://github.com/solana-foundation/surfpool/pull/418) and [wallet-ui](https://github.com/wallet-ui/wallet-ui/pull/341).

### Recognition
- **4× hackathon winner**, including the Solana Privacy Hackathon and the Arcium side track
- **3× grant recipient**: Superteam and the Solana Foundation
- Selected for the **Rektoff Rust security bootcamp** (one of 75 Solana engineers)
- **2× Turbin3 graduate**

### Writing
- [How I Almost Got Hacked by a Job Assessment](https://medium.com/@shibu0x/how-i-almost-got-hacked-by-a-job-assessment-5ef44ce67a1e)
- [I Thought Bitcoin Was Private. It Wasn't.](https://medium.com/@shibu0x/i-thought-bitcoin-was-private-it-wasnt-a51f2e042356)
- [I Thought Encryption Was Enough. It Wasn't.](https://medium.com/@shibu0x/i-thought-encryption-was-enough-it-wasnt-99aa3ce4f5bc)
- [The LUNA/UST Death Spiral](https://medium.com/@shibu0x)

### Stack
- **Languages:** Rust · TypeScript · Python · Solidity
- **Backend:** Axum · Node.js · PostgreSQL · Redis · WebSockets · Docker
- **On-chain:** Solana · Anchor · Metaplex Bubblegum · Arcium MPC
- **Frontend:** Next.js · React · React Native · Tailwind

**Now:** going deeper into systems programming and low-level Rust, and learning AI/ML.
