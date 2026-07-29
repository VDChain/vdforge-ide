<div align="center">

<img src="https://raw.githubusercontent.com/VDChain/brand-assets/main/logo_256.png" width="80" height="80" alt="VDChain Logo" />

# VDForge IDE

### Browser-Based Smart Contract Development Environment for VDChain

[![Live](https://img.shields.io/badge/Status-Live-22C55E?style=for-the-badge)](https://remix.vdscan.io)
[![Chain](https://img.shields.io/badge/Chain%20ID-882026-3B82F6?style=for-the-badge)](https://vdscan.io)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.x-8B5CF6?style=for-the-badge)](https://remix.vdscan.io)
[![Remix](https://img.shields.io/badge/Powered%20by-Remix%20IDE-F59E0B?style=for-the-badge)](https://remix.vdscan.io)

**[Launch IDE](https://remix.vdscan.io)** · **[Explorer](https://vdscan.io)** · **[GitHub](https://github.com/VDChain)**

</div>

---

## Overview

VDForge is the official browser-based smart contract development environment for VDChain Mainnet (Chain ID: 882026). Built on the industry-standard Remix IDE and customized under the VDChain brand, VDForge provides a zero-setup, fully-featured Solidity development environment accessible from any browser — no installation required.

Developers can write, compile, test, and deploy smart contracts directly to VDChain Mainnet or any EVM-compatible network without leaving the browser. All Remix IDE features are fully supported including plugin system, import URLs, multi-version Solidity compiler, debugger, and static analysis tools.

---

## Features

### Development Environment
- **Browser-Based** — No installation required, works on any device with a browser
- **Solidity Editor** — Full-featured code editor with syntax highlighting, autocomplete, and error detection
- **Multi-File Support** — Organize contracts across multiple files and folders
- **File Explorer** — Built-in workspace file manager with import/export
- **Dark & Light Mode** — Comfortable coding in any environment

### Compiler
- **Multi-Version Support** — All Solidity versions supported (0.4.x through 0.8.x)
- **EVM Version Control** — Target specific EVM versions (Paris, Shanghai, Cancun)
- **Optimization Settings** — Configure compiler optimization runs
- **ABI & Bytecode Export** — One-click export of compiled artifacts
- **Error Highlighting** — Real-time compile error display in editor

### Deployment & Interaction
- **MetaMask Integration** — Deploy directly to VDChain via injected Web3 provider
- **Multi-Network Support** — Deploy to VDChain, BSC, Ethereum, or any EVM chain
- **Contract Interaction** — Read and write to deployed contracts directly in IDE
- **Transaction History** — Track all deployment and interaction transactions
- **Gas Estimation** — Automatic gas estimation before deployment

### Import & Libraries
- **GitHub Import** — Import contracts directly from GitHub repositories
- **NPM Import** — Import OpenZeppelin and other packages via npm URL
- **HTTPS Import** — Import any contract via direct URL
- **OpenZeppelin** — Full OpenZeppelin contracts library available out of the box
- **Flattener Plugin** — Flatten contracts for VDScan verification

### Testing & Debugging
- **JavaScript VM** — Local in-browser EVM for rapid testing without gas costs
- **Remix Tests** — Built-in unit testing framework for Solidity
- **Debugger** — Step-through transaction debugger
- **Static Analyzer** — Automatic security and quality checks
- **Gas Profiler** — Analyze gas consumption per function

---

## Solidity Versions Supported

VDForge supports all major Solidity compiler versions:

| Range | Versions |
|-------|---------|
| Legacy | 0.4.x, 0.5.x, 0.6.x, 0.7.x |
| Stable | 0.8.0 — 0.8.20 |
| Latest | 0.8.21 — 0.8.29 |

### Recommended for VDChain
VDChain EVM is fully compatible with **Solidity 0.8.20** and below with `evmVersion: "paris"` or `"shanghai"`.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;
// Recommended compiler settings for VDChain:
// Compiler: 0.8.20
// EVM Version: paris or shanghai
// Optimization: Enabled, 200 runs
```

---

## Quick Start

### Deploy Your First Contract on VDChain

**Step 1 — Open VDForge**
https://remix.vdscan.io

**Step 2 — Create a new file**
In the File Explorer, click `+` and create `MyToken.sol`

**Step 3 — Write your contract**
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts@4.9.3/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts@4.9.3/access/Ownable.sol";

contract MyToken is ERC20, Ownable {
    constructor(uint256 initialSupply)
        ERC20("My Token", "MTK")
    {
        _mint(msg.sender, initialSupply * 10 ** decimals());
    }
}
```

**Step 4 — Compile**
- Go to **Solidity Compiler** tab
- Select version `0.8.20`
- Set EVM version to `paris`
- Click **Compile MyToken.sol**

**Step 5 — Deploy to VDChain**
- Go to **Deploy & Run** tab
- Set **Environment** to `Injected Provider - MetaMask`
- Ensure MetaMask is on **VDChain** (Chain ID: 882026)
- Enter constructor parameters
- Click **Deploy** and confirm in MetaMask

**Step 6 — Verify on VDScan**
https://vdscan.io/address/YOUR_CONTRACT_ADDRESS

---

## Import Examples

### Import from OpenZeppelin (npm)
```solidity
import "@openzeppelin/contracts@4.9.3/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts@4.9.3/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts@4.9.3/access/Ownable.sol";
import "@openzeppelin/contracts@4.9.3/security/ReentrancyGuard.sol";
```

### Import from GitHub
```solidity
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v4.9.3/contracts/token/ERC20/ERC20.sol";
```

### Import from URL
```solidity
import "https://raw.githubusercontent.com/VDChain/smart-contracts/main/contracts/VDToken.sol";
```

---

## VDChain Network Configuration

### MetaMask — Add VDChain
Network Name: VDChain
RPC URL:      https://rpc.vdscan.io
Chain ID:     882026
Symbol:       VDC
Explorer:     https://vdscan.io

### Compiler Settings for VDChain
```json
{
  "language": "Solidity",
  "settings": {
    "optimizer": {
      "enabled": true,
      "runs": 200
    },
    "evmVersion": "paris",
    "outputSelection": {
      "*": {
        "*": ["abi", "evm.bytecode", "evm.deployedBytecode"]
      }
    }
  }
}
```

---

## Common Contract Templates

### ERC-20 Token
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts@4.9.3/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts@4.9.3/access/Ownable.sol";

contract VDToken is ERC20, Ownable {
    constructor(
        string memory name,
        string memory symbol,
        uint256 supply
    ) ERC20(name, symbol) {
        _mint(msg.sender, supply * 10 ** decimals());
    }
}
```

### ERC-721 NFT
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts@4.9.3/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts@4.9.3/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts@4.9.3/access/Ownable.sol";

contract VDNFT is ERC721URIStorage, Ownable {
    uint256 private _tokenIds;

    constructor() ERC721("VD NFT", "VDNFT") {}

    function mint(address to, string memory tokenURI)
        public onlyOwner returns (uint256)
    {
        _tokenIds++;
        _mint(to, _tokenIds);
        _setTokenURI(_tokenIds, tokenURI);
        return _tokenIds;
    }
}
```

---

## Plugins Available

| Plugin | Description |
|--------|-------------|
| Solidity Compiler | Multi-version Solidity compilation |
| Deploy & Run | Contract deployment and interaction |
| Solidity Unit Testing | Automated contract testing |
| Debugger | Transaction step-through debugger |
| Static Analyzer | Security and code quality analysis |
| Contract Flattener | Flatten for explorer verification |
| Git | Version control integration |
| DGIT | Decentralized Git integration |

---

## Network Info

| Parameter | Value |
|-----------|-------|
| Chain Name | VDChain Mainnet |
| Chain ID | 882026 |
| EVM Version | Paris / Shanghai compatible |
| Max Solidity | 0.8.20 (recommended) |
| RPC URL | https://rpc.vdscan.io |
| Explorer | https://vdscan.io |
| IDE URL | https://remix.vdscan.io |

---

## Links

| Resource | URL |
|----------|-----|
| Launch IDE | https://remix.vdscan.io |
| Block Explorer | https://vdscan.io |
| Token Tools | https://token.vdscan.io |
| Smart Contracts | https://github.com/VDChain/smart-contracts |
| GitHub Organization | https://github.com/VDChain |

---

<div align="center">

**Built on VDChain Mainnet · Chain ID: 882026 · Powered by VDC**

</div>
