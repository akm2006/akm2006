<div align="center">
  <a href="https://github.com/akm2006">
    <img src="assets/avatar.png" width="96" height="96" alt="Aakash Mandal" />
  </a>
  <h1>Aakash Mandal</h1>
  <p>
    <strong>Systems &amp; Protocol Infrastructure Engineer</strong><br />
    <em>Windows / Rust Networking &bull; DeFi Settlement &amp; Execution Layers &bull; Zero-Knowledge &bull; Embedded DSP</em>
  </p>
  <p>
    <a href="https://aakash-portfolio-lyart.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-aakash--portfolio-09090b?style=flat-square&logo=vercel&logoColor=white&labelColor=18181b" alt="Portfolio" /></a>
    <a href="https://x.com/aakashbeyond"><img src="https://img.shields.io/badge/X-@aakashbeyond-09090b?style=flat-square&logo=x&logoColor=white&labelColor=18181b" alt="X @aakashbeyond" /></a>
    <a href="mailto:aakashmandal10@gmail.com"><img src="https://img.shields.io/badge/Email-aakashmandal10@gmail.com-09090b?style=flat-square&logo=gmail&logoColor=white&labelColor=18181b" alt="Email" /></a>
    <a href="https://www.linkedin.com/in/aakash-mandal"><img src="https://img.shields.io/badge/LinkedIn-aakash--mandal-09090b?style=flat-square&logo=linkedin&logoColor=0A66C2&labelColor=18181b" alt="LinkedIn" /></a>
    <img src="https://img.shields.io/badge/Kolkata%2C%20India-09090b?style=flat-square&logo=google-maps&logoColor=EA4335&labelColor=18181b" alt="Location" />
  </p>
</div>

---

### Focus Areas

Building lean native Windows networking tools, on-chain admission and execution layers, confidential Soroban protocols, and scoped smart account systems.

| Area | Implementation | Engineering Detail |
| :--- | :--- | :--- |
| **Native Windows Networking** | **LARP** (`v1.0.0`, Rust / Win32) | ~4–5 MB idle RAM tray switcher embedding WireGuardNT, MASQUE `:443`, and dynamic WFP kill switch |
| **DeFi Settlement Scheduling** | **AquaQoS** (1inch Aqua & SwapVM) | Custom `CAPACITY_GUARD` opcode (`0x05`) + restricted vault guarding shared ERC-20 inventory |
| **Sub-200ms Feed** | **Solana SVM Yellowstone gRPC Ingestion** | Custom Rust Carbon instruction parser & Redis atomic deduplication |
| **On-Chain ZK Verifier** | **Stellar Soroban Shielded Vault** | Circom Groth16 circuit proofs over native Soroban BN254 host functions |
| **Autonomous Rails** | **Machine-to-Machine HTTP Micropayments** | Stateless x402 protocol + scoped MetaMask ERC-7710/7715 delegations |
| **IoT Telemetry** | **ESP32 True RMS AC Power DSP** | Discrete C++ signal processing with noise-gating & MQTT WebSockets loop |

---

### Flagship Projects

#### 1. [LARP](https://github.com/akm2006/larp) — Lightweight Adaptive Routing Panel for Windows
> *Native Rust/Win32 tray switcher for Cloudflare WARP, WireGuard, OpenVPN, AmneziaWG, and per-site/app Smart Routing.*

- **Problem:** Official VPN and WARP clients idle at 150–510 MB RAM behind Electron/Flutter UIs and force all-or-nothing toggling whenever banking, UPI, or streaming sites reject a VPN exit IP.
- **Shipped:**
  - Single native Win32 tray app at **~4–5 MB private RAM** and `0.00 s` idle CPU, packaged as a **~3.15 MiB** installer with signed `wireguard.dll` and `wintun.dll` — **0 daily UAC prompts** via least-privilege service DACLs.
  - Built-in WireGuardNT enrollment, native Rust TLS/HTTP2 **MASQUE (`:443`)** fallback, multi-server VPN pool with parallel RTT probes and failover, and crash-safe **Dynamic WFP Kill Switch & App Leak Lock**.
  - **Smart Routing** across Direct, WARP, and VPN lanes via local PAC + HTTP/SOCKS5 proxy (optional TLS ClientHello split) and optional headless `sing-box` per-app TUN routing.
- **Stack:** `Rust` &bull; `Win32` &bull; `WireGuardNT` &bull; `Wintun / MASQUE` &bull; `WFP` &bull; `PAC / SOCKS5` &bull; `sing-box`
- **Links:** [Repository](https://github.com/akm2006/larp) &bull; [v1.0.0 Release](https://github.com/akm2006/larp/releases/tag/v1.0.0) &bull; [Pre-1.0 History (`larp-dev`)](https://github.com/akm2006/larp-dev) &bull; [![CI](https://github.com/akm2006/larp/actions/workflows/ci.yml/badge.svg)](https://github.com/akm2006/larp/actions/workflows/ci.yml)

<details>
  <summary>Preview screenshots</summary>
  <br />
  <table>
    <tr>
      <td align="center" width="32%">
        <img src="https://raw.githubusercontent.com/akm2006/larp/main/assets/screenshots/tray-flyout.png" alt="LARP Tray Flyout" /><br />
        <sub><b>Tray Flyout</b> — 1-click mode switching</sub>
      </td>
      <td align="center" width="68%">
        <img src="https://raw.githubusercontent.com/akm2006/larp/main/assets/screenshots/smart-routing-websites.png" alt="LARP Smart Routing Websites" /><br />
        <sub><b>Smart Routing</b> — presets, categories &amp; custom rules</sub>
      </td>
    </tr>
  </table>
</details>

---

#### 2. [AquaQoS](https://aquaqos.vercel.app) — Protected-Capacity Scheduling on 1inch Aqua & SwapVM
> *Admission guard and restricted maker vault preventing shared-inventory settlement failures across independent Aqua strategies.*

- **Problem:** Aqua tracks virtual balances independently per strategy while real ERC-20 inventory stays shared — sibling strategies can each quote as funded, then fail at final token transfer on the second fill.
- **Shipped:**
  - Custom SwapVM instruction **`CAPACITY_GUARD` (opcode `0x05`)** paired with a restricted maker vault (`AquaQoSVault.sol`) checking real balance, allowance, and transaction-scoped reservations *before* canonical Aqua settlement.
  - Protects configured entitlements (**guaranteed**), keeps excess inventory available (**burstable**), and reverts unservable fills with `InsufficientCapacity` ahead of transfer.
  - Verified with **30 Solidity tests**, **3 × 256 fuzz runs**, **327,168 bounded capacity-model cases**, **239 replayed transactions**, **22 Sepolia transactions** (Sourcify exact-match), and an authenticated Ethereum-fork DAI/WETH proof. Gas overhead (~84.8% low-contention) and v0 limits are documented explicitly. *(Scoped engineering prototype, not an external audit.)*
- **Stack:** `Solidity 0.8.30` &bull; `1inch Aqua / SwapVM` &bull; `Hardhat 3` &bull; `forge-std` &bull; `Next.js` &bull; `TypeScript`
- **Links:** [Live App](https://aquaqos.vercel.app) &bull; [Repository](https://github.com/akm2006/AquaQoS) &bull; [Onchain Proof](https://aquaqos.vercel.app/onchain/) &bull; [Docs](https://aquaqos.vercel.app/docs/) &bull; [Router (`0xE2EE…5496`)](https://sepolia.etherscan.io/address/0xE2EE332421bb0aE4177d0dE764ce5969bA0A5496) &bull; [Sourcify](https://repo.sourcify.dev/11155111/0xE2EE332421bb0aE4177d0dE764ce5969bA0A5496) &bull; [Vault (`0x22a3…C252`)](https://sepolia.etherscan.io/address/0x22a305FDB19C8856a427f4AEaB3264618Ca5C252)

<details>
  <summary>Architecture diagram</summary>
  <br />
  <div align="center">
    <img src="https://raw.githubusercontent.com/akm2006/AquaQoS/main/docs/assets/capacity-guard.svg" alt="AquaQoS CAPACITY_GUARD Architecture" width="820" />
  </div>
</details>

---

#### 3. [Stellalpha](https://stellalpha.xyz) — Autonomous Non-Custodial Intent & Execution Layer
> *Sub-second trade intent detection and allocation-weight execution on Solana SVM.*

- **Problem:** Copy-trading bots blindly mirror raw wallet transactions. Heterogeneous follower balances cause portfolio drift, front-running slippage, and custodial key risk.
- **Architecture:**
  - Dual ingestion pairing **Yellowstone gRPC** (~200ms signature capture) with **Helius Enhanced Webhooks** and Upstash Redis atomic locks.
  - Custom Rust **SevenLabs Carbon SVM parser** decoding instructions at the source for Jupiter, Raydium, and Meteora.
  - On-chain Anchor vault program (`stellalpha_vault`) implementing isolated `UserVault -> TraderState` PDAs with delegated Jupiter swap policies (zero withdrawal rights).
  - Asymmetric execution policy that drops stale BUYs older than 10s while guaranteeing exits.
- **Stack:** `Solana SVM` &bull; `Rust` &bull; `Anchor` &bull; `Yellowstone gRPC` &bull; `SevenLabs Carbon` &bull; `Jupiter SDK` &bull; `Redis` &bull; `TypeScript`
- **Links:** [Live App (stellalpha.xyz)](https://stellalpha.xyz) &bull; [App Repository](https://github.com/akm2006/stellalpha) &bull; [Vault Program](https://github.com/akm2006/stellalpha_vault) &bull; [Whitepaper (PDF)](https://stellalpha.xyz/whitepaper.pdf) &bull; [DoraHacks BUIDL](https://dorahacks.io/buidl/32072)

---

#### 4. [Vayyl](https://vayyl.vercel.app) — Confidential Settlement Infrastructure for Stellar Soroban
> *Zero-knowledge private balance and shielded settlement pools on native Soroban BN254.*

- **Problem:** Public ledgers turn every treasury movement, trade strategy, supplier payment, and payroll transfer into permanently exposed public metadata.
- **Architecture:**
  - Shielded pool contracts on Soroban enabling users to deposit public XLM, hold encrypted note commitments, and withdraw to unlinked addresses via ZK proofs.
  - Circom Groth16 circuits using Poseidon2 hashing for note commitments and nullifier generation, verified on-chain via **native Soroban BN254 host functions**.
  - Client-side browser Web Worker proof generation inside Next.js (zero private key or witness data leaves the client device).
  - Decoupled transaction relayer service deployed on Railway for fee-bumped anonymous withdrawals.
- **Stack:** `Stellar Soroban` &bull; `Rust` &bull; `Circom 2.x` &bull; `Groth16` &bull; `Poseidon2` &bull; `BN254 Host Functions` &bull; `snarkjs` &bull; `Railway`
- **Links:** [Live DApp (vayyl.vercel.app)](https://vayyl.vercel.app) &bull; [Protocol Docs](https://github.com/akm2006/Vayyl-docs) &bull; [Testnet Fixed-Note Pool Contract](https://stellar.expert/explorer/testnet/contract/CBUNTVFHCNN5CYNA3TLTSWPVYX5ED5V6W6X3Y5EAHUOZYJRUPYNAX33A)

---

<details>
  <summary><b>More Shipped Systems</b> — TaskMarket402, ProofDrop, WattWave &amp; Synapse Yield</summary>
  <br />

#### 5. [TaskMarket402](https://github.com/akm2006/TaskMarket402) — Mission Budget WorkGraph for Autonomous Agent Teams
> *Connecting scoped MetaMask permissions to machine-to-machine x402 HTTP micropayments.*

- Single bounded budget permission granted via **MetaMask Smart Accounts** (ERC-7715 / ERC-7710 / EIP-7702).
- Manager Agent splits mission budgets into sub-budgets and delegates payments to specialist agents (Contract Scanner, Wallet Profiler, Market Context).
- Stateless **x402 HTTP payment protocol** on Base Sepolia + interactive ReactFlow WorkGraph rendering real-time budget trails, payment receipts, and blocked safety gates.
- **Stack:** `ERC-7710` &bull; `ERC-7715` &bull; `x402` &bull; `MetaMask Smart Accounts` &bull; `Base Sepolia` &bull; `ReactFlow` &bull; `TypeScript`
- **Links:** [Code Repository](https://github.com/akm2006/TaskMarket402) &bull; *Proven on Base Sepolia Testnet*

#### 6. ProofDrop — ZK Private Eligibility & Anti-Duplicate Claim Protocol
> *Poseidon Merkle membership proofs and on-chain nullifiers on Stellar Soroban.*

- Circom eligibility circuits proving knowledge of a secret committed to a Poseidon Merkle tree without revealing the leaf index or recipient identity.
- Soroban smart contracts atomically verifying Groth16 proofs, registering nullifier hashes, and rejecting duplicate claims with error `NullifierAlreadyUsed`.
- **Stack:** `Circom 2.x` &bull; `SnarkJS` &bull; `Poseidon Merkle Tree` &bull; `Stellar Soroban` &bull; `Rust` &bull; `Freighter`
- **Links:** [Claim Transaction](https://stellar.expert/explorer/testnet/tx/ff7ba75035894be52b70f3856cd772cb5e6d6077ccaad9913d20ee5034848197) &bull; [Verifier Contract](https://stellar.expert/explorer/testnet/contract/CAL5F45XD77LBE52HOHM6AFC3S6LH4LV767ONRHHR6PFAFZT5IW6T3ZU) &bull; [Campaign Contract](https://stellar.expert/explorer/testnet/contract/CC2MFYRDIMCTFUZACW5MG3OO4MTDQOVXWJTZ5J24PW7WAC4D3TOKQ3SO)

#### 7. [WattWave](https://wattwave.vercel.app) — IoT Energy Telemetry & Control Plane
> *Full-stack IoT energy monitoring system with True RMS AC DSP and MQTT WebSockets command center.*

- Custom ESP32 C++ firmware with continuous ADC sampling calculating **True RMS AC voltage, current, active power, and power factor**, with software noise-gating.
- Bidirectional **MQTT over WebSockets** pipeline for low-latency telemetry reporting and relay control.
- **Stack:** `ESP32 (C++)` &bull; `FreeRTOS` &bull; `MQTT WebSockets` &bull; `Next.js 14` &bull; `Recharts` &bull; `Supabase`
- **Links:** [Live App (wattwave.vercel.app)](https://wattwave.vercel.app) &bull; [Code Repository](https://github.com/akm2006/wattwave)

#### 8. [Synapse Yield](https://github.com/akm2006/synapse-yield) — Automated DeFi Yield Optimizer (Monad Testnet)
> *Scoped MetaMask keeper delegations and ERC-4337 UserOperations for non-custodial rebalancing.*

- Non-custodial yield rebalancer orchestrating staking positions across Kintsu (`sMON`) and Magma (`gMON`) on Monad Testnet via ERC-7710 scoped EIP-712 keeper permissions.
- ERC-4337 UserOperation batching and submission via Pimlico bundler and EntryPoint contract.
- **Stack:** `Monad Testnet` &bull; `ERC-4337` &bull; `MetaMask Delegation Toolkit` &bull; `Pimlico` &bull; `Envio` &bull; `Solidity`
- **Links:** [Code Repository](https://github.com/akm2006/synapse-yield) &bull; [HackQuest Page](https://www.hackquest.io/projects/MetaMask-Smart-Accounts-x-Monad-Dev-Cook-Off-Synapse-Yield) &bull; [Demo Video](https://www.youtube.com/watch?v=LlatPV-aHzg)

</details>

---

### Engineering Stack

- **Systems & Networking:** Rust, Win32, Windows Filtering Platform (WFP), WireGuardNT, Wintun / MASQUE, `sing-box`
- **On-Chain & Protocol:** Solidity, Hardhat 3, `forge-std`, 1inch Aqua / SwapVM, Solana SVM, Anchor, Yellowstone gRPC, Carbon Parser, Stellar Soroban
- **Zero-Knowledge & Agent Rails:** Circom 2.x, SnarkJS, Groth16, Poseidon2, BN254 Host Functions, x402, MetaMask Smart Accounts (ERC-7710 / 7715)
- **Web & Embedded:** TypeScript, Next.js, React, Redis, ESP32 C++, FreeRTOS, MQTT WebSockets

---

### Developer Tools & Open-Source Utilities

| Package / Repository | Description | Domain & Stack |
| :--- | :--- | :--- |
| [`smart-mailto`](https://github.com/akm2006/smart-mailto)<br>[![npm](https://img.shields.io/npm/v/smart-mailto?style=flat-square&color=cb3837)](https://www.npmjs.com/package/smart-mailto) | Zero-dependency TypeScript library providing smart webmail routing (Gmail, Outlook, Proton, Yahoo) with automated clipboard fallbacks. | **NPM Package**<br>`TypeScript` &bull; `React` |
| [`solana-wallet-cleaner`](https://github.com/akm2006/solana-wallet-cleaner) | Automated CLI utility scanning SPL and Token-2022 accounts: swaps dust to SOL via Jupiter, burns spam tokens, and closes empty ATAs to reclaim ~0.002 SOL rent per account. | **Solana Automation**<br>`Node.js` &bull; `Jupiter SDK` |
| [`0xGasless Smart Wallet Debugger`](https://github.com/akm2006/smart-wallet-controller) | Open-source GUI debugger for testing and executing 0xGasless smart accounts directly on Avalanche Mainnet with direct AgentKit controls. | **Developer Tooling**<br>`Viem` &bull; `@0xgasless/agentkit` |
| [`TP-Link Firmware Stripper`](https://github.com/akm2006/tplink-firmware-stripper)<br>[Live Web Tool](https://tplink-firmware-stripper.vercel.app) | Browser-based client binary buffer tool stripping 131,584-byte OEM bootloader headers for OpenWRT recovery, with an authoritative [Community Restoration Guide](https://github.com/akm2006/tplink-oem-restore). | **Embedded Firmware**<br>`Client Binary Buffer` |
| [`gatepass`](https://github.com/akm2006/gatepass) | Multi-role residential campus gate pass management system featuring tokenized multi-step approvals and real-time security QR check-in/out verification. | **Full-Stack Web**<br>`Next.js 15` &bull; `React 19` &bull; `MongoDB` |

---

### GitHub Activity

<div align="center">
  <a href="https://github.com/akm2006">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=akm2006&theme=github_dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=akm2006&theme=default" />
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=akm2006&theme=github_dark" alt="GitHub Profile Details" width="85%" />
    </picture>
  </a>
</div>

---

<div align="center">
  <sub>&copy; 2026 Aakash Mandal &bull; <a href="https://x.com/aakashbeyond">@aakashbeyond</a></sub>
</div>
