# Description

Should be description here

- **License:** Licence of the project
- **Solidity:** Solidity version
- **Security contact:** Contact

---

## Table of Contents

- [Architecture](#architecture)
  - [Roles](#roles)
  - [Flows](#flows)
  - [Configuration Setters](#configuration-setters)
- [Installation](#installation)
- [Build & Compile](#build--compile)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contract Documentation](#contract-documentation)

---

## Architecture

### Roles

### Flows

### Configuration Setters

---

## Installation

```bash
git clone <repo-link>
cd compound-pricefeeds
pnpm i
```

---

## Build & Compile

```bash
# Compile Solidity contracts
pnpm build
```

```bash
# Clean all build artifacts
pnpm clean
```

---

## Testing

```bash
# Run all tests
pnpm test
```

```bash
# Test coverage
pnpm coverage
```

---

## Deployment

Deployment uses [Hardhat Ignition](https://hardhat.org/ignition/docs/getting-started).

### Configuration

...

### Deploy to mainnet

```bash
npx hardhat keystore set MAINNET_RPC_URL
npx hardhat keystore set MAINNET_PRIVATE_KEY
```

### Deploy to Sepolia

```bash
npx hardhat keystore set SEPOLIA_RPC_URL
npx hardhat keystore set SEPOLIA_PRIVATE_KEY
```

---

## Contract Documentation

Contract documentation is auto-generated from NatSpec comments:

```bash
pnpm gen:docs
```

Generated markdown is written to `docs/`.
