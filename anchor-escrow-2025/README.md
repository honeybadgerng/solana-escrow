**Anchor Escrow 2025** provides:

- Full compatibility with the latest Rust, Agave CLI, Node.js, Anchor, and Solana Kit.
- Clean builds with zero warnings or errors.
- Testing via npm and Node.js, avoiding third-party package managers or test runners.

## Introduction

This Solana program implements an **escrow**, enabling secure token swaps between users. For example, Alice can offer 10 USDC in exchange for 100 WIF.

Without an escrow, users face significant risks:

- **Traditional finance** charges 1-6% in fees, eating into your funds.
- **Manual swaps** are prone to fraud. If Bob takes Alice's 10 USDC but doesn't send the 100 WIF, or if Alice fails to deliver after receiving Bob's tokens, someone gets burned.

The **Anchor Escrow 2025** program acts as a trusted intermediary, releasing tokens only when both parties meet the agreed terms. This ensures Alice and Bob each receive 100% of their desired tokens, securely and without middleman fees.

## Versions

Verify your local environment with:

```bash
bash show-versions.sh
```

This repository was tested with:

```
OS:
  MacOS 15.4.1
Solana CLI:
  solana-cli 2.1.21 (src:8a085eeb; feat:1416569292, client:Agave)
Anchor:
  anchor-cli 0.32.1
Node:
  v22.14.0
Rust:
  rustc 1.86.0 (05f9846f8 2025-03-31)
build-sbf version:
  solana-cargo-build-sbf 2.1.21
```

Using different versions may cause compatibility issues.

## Usage

1. Clone the repository:


2. Install dependencies:

   ```bash
   npm install
   ```

3. Run TypeScript tests:

   ```bash
   anchor test
   ```

4. Run LiteSVM tests:

   ```bash
   cd programs/escrow
   cargo test
   ```

5. Deploy the program:
   ```bash
   anchor deploy
   ```

## Changelog and Credits

See the [CHANGELOG](CHANGELOG.md) for updates and contributor credits.
