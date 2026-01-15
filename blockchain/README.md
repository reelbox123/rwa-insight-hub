# RWA NAV Coprocessor - Smart Contracts

[![Solidity](https://img.shields.io/badge/Solidity-0.8.13-blue)](https://docs.soliditylang.org/)
[![Foundry](https://img.shields.io/badge/Foundry-Framework-orange)](https://book.getfoundry.sh/)
[![Mantle Network](https://img.shields.io/badge/Mantle-Network-green)](https://mantle.xyz)
[![License](https://img.shields.io/badge/License-UNLICENSED-red)](./LICENSE)

Smart contracts for the RWA NAV Coprocessor platform, enabling on-chain NAV (Net Asset Value) tracking and verification for Real World Assets on Mantle Network.

## 📋 Overview

This repository contains the Solidity smart contracts that power the on-chain components of the RWA NAV Coprocessor. These contracts are designed to be deployed on **Mantle Network (Chain ID: 5000)** and provide:

- On-chain NAV registry and verification
- Quest staking mechanisms for protocol incentives
- Counter utilities for transaction tracking

## 🏗️ Architecture

```
blockchain/
├── src/                    # Smart contract source files
│   └── Counter.sol         # Base counter contract
├── script/                 # Deployment scripts
│   └── Counter.s.sol       # Counter deployment script
├── test/                   # Test files
│   └── Counter.t.sol       # Counter unit tests
├── lib/                    # Dependencies (forge-std)
├── foundry.toml           # Foundry configuration
└── README.md              # This file
```

## 📄 Smart Contracts

### Counter.sol

Base utility contract for on-chain tracking and verification.

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.13;

contract Counter {
    uint256 public number;

    function setNumber(uint256 newNumber) public {
        number = newNumber;
    }

    function increment() public {
        number++;
    }
}
```

**Functions:**
| Function | Description | Parameters |
|----------|-------------|------------|
| `setNumber(uint256)` | Set the counter to a specific value | `newNumber` - The value to set |
| `increment()` | Increment the counter by 1 | None |
| `number()` | Get the current counter value (view) | None |

## 🚀 Getting Started

### Prerequisites

- [Foundry](https://book.getfoundry.sh/getting-started/installation) - Smart contract development framework
- [Git](https://git-scm.com/) - Version control

### Installation

```bash
# Clone the repository
git clone https://github.com/OrsiniBr/rwa-insight-hub.git
cd rwa-insight-hub/blockchain

# Install dependencies
forge install

# Build contracts
forge build
```

### Running Tests

```bash
# Run all tests
forge test

# Run tests with verbosity
forge test -vvv

# Run specific test
forge test --match-test test_Increment

# Run fuzz tests
forge test --match-test testFuzz_SetNumber
```

### Test Output Example

```
Running 2 tests for test/Counter.t.sol:CounterTest
[PASS] test_Increment() (gas: 28356)
[PASS] testFuzz_SetNumber(uint256) (runs: 256, μ: 27476, ~: 28387)
Test result: ok. 2 passed; 0 failed; 0 skipped; finished in 12.45ms
```

## 🔧 Development

### Build

```bash
forge build
```

### Format Code

```bash
forge fmt
```

### Gas Snapshots

```bash
forge snapshot
```

### Local Development Node

```bash
# Start Anvil (local Ethereum node)
anvil
```

## 🌐 Deployment

### Deploy to Mantle Network

```bash
# Set environment variables
export PRIVATE_KEY=your_private_key
export MANTLE_RPC_URL=https://rpc.mantle.xyz

# Deploy to Mantle Mainnet
forge script script/Counter.s.sol:CounterScript \
    --rpc-url $MANTLE_RPC_URL \
    --private-key $PRIVATE_KEY \
    --broadcast

# Deploy to Mantle Testnet (Sepolia)
forge script script/Counter.s.sol:CounterScript \
    --rpc-url https://rpc.sepolia.mantle.xyz \
    --private-key $PRIVATE_KEY \
    --broadcast
```

### Verify Contract on Mantle Explorer

```bash
forge verify-contract \
    --chain-id 5000 \
    --compiler-version v0.8.13 \
    <DEPLOYED_CONTRACT_ADDRESS> \
    src/Counter.sol:Counter \
    --etherscan-api-key $MANTLESCAN_API_KEY
```

## 🔗 Network Configuration

### Mantle Mainnet

| Parameter | Value |
|-----------|-------|
| Network Name | Mantle |
| Chain ID | 5000 |
| RPC URL | https://rpc.mantle.xyz |
| Explorer | https://explorer.mantle.xyz |
| Currency | MNT |

### Mantle Sepolia Testnet

| Parameter | Value |
|-----------|-------|
| Network Name | Mantle Sepolia |
| Chain ID | 5003 |
| RPC URL | https://rpc.sepolia.mantle.xyz |
| Explorer | https://sepolia.mantlescan.xyz |
| Currency | MNT |

## 🧪 Test Coverage

```bash
# Generate coverage report
forge coverage

# Generate detailed coverage report
forge coverage --report lcov
```

## 📊 Gas Reports

```bash
# Run tests with gas reporting
forge test --gas-report
```

Example output:
```
| src/Counter.sol:Counter contract |                 |       |        |       |         |
|----------------------------------|-----------------|-------|--------|-------|---------|
| Deployment Cost                  | Deployment Size |       |        |       |         |
| 67017                            | 268             |       |        |       |         |
| Function Name                    | min             | avg   | median | max   | # calls |
| increment                        | 43394           | 43394 | 43394  | 43394 | 1       |
| number                           | 283             | 283   | 283    | 283   | 1       |
| setNumber                        | 23516           | 23516 | 23516  | 23516 | 2       |
```

## 🔐 Security

### Audit Status

- [ ] Internal review completed
- [ ] External audit pending

### Security Considerations

1. **Access Control**: Current contracts have no access control - consider adding `Ownable` for production
2. **Upgradability**: Contracts are not upgradeable - consider proxy patterns if needed
3. **Reentrancy**: No external calls, reentrancy not a concern

## 🛣️ Roadmap

- [x] Base Counter contract
- [x] Foundry test suite
- [x] Deployment scripts
- [ ] NAV Registry contract
- [ ] Quest Staking contract
- [ ] Multi-sig governance
- [ ] Oracle integration for price feeds
- [ ] Audit & security review

## 📚 Resources

- [Foundry Book](https://book.getfoundry.sh/)
- [Mantle Documentation](https://docs.mantle.xyz/)
- [Mantle Explorer](https://explorer.mantle.xyz/)
- [Solidity Documentation](https://docs.soliditylang.org/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is UNLICENSED - see the [LICENSE](./LICENSE) file for details.

## 🔗 Related Repositories

- **Frontend**: [RWA NAV Coprocessor Dashboard](https://rwa-insight-hub.lovable.app)
- **API Documentation**: See main [README.md](../README.md)

---

**Built with ❤️ for Mantle Network**
