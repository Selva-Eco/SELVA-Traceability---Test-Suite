# SELVA Traceability System - Test Suite v2.0

## Blockchain-based Traceability for Amazonian Copaiba Oil-Resin Supply Chains

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.17-blue.svg)](https://docs.soliditylang.org/)
[![Ethereum](https://img.shields.io/badge/Ethereum-Ganache-orange.svg)](https://trufflesuite.com/ganache/)

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [System Requirements](#system-requirements)
3. [Quick Start Guide](#quick-start-guide)
4. [Detailed Setup Instructions](#detailed-setup-instructions)
5. [Running the Tests](#running-the-tests)
6. [Test Scenarios](#test-scenarios)
7. [Troubleshooting](#troubleshooting)
8. [Technical Details](#technical-details)

---

## Overview

This repository contains the complete test suite for validating the SELVA blockchain-based traceability system for Amazonian copaiba oil-resin supply chains. The system demonstrates:

- **Operational Workflow (Section S4.1):** Complete traceability from producer registration to product transfer
- **Fraud Prevention (Section S5.1):** Six fraud scenarios testing system security
- **Gas Optimization:** Reduced transaction costs compared to v1.0

### What's New in v2.0

- ✅ Fixed producer authorization bug (now correctly promotes specified user address)
- ✅ Optimized gas consumption (using `uint64`, `uint128`, `immutable`, `calldata`)
- ✅ Improved test flow with distinct accounts for owner/producer/buyer
- ✅ Added comprehensive error handling and logging
- ✅ Enhanced UI with real-time console output

---

## System Requirements

### Hardware
- CPU: 2+ cores
- RAM: 4 GB minimum
- Storage: 500 MB free space

### Software
| Component | Version | Purpose |
|-----------|---------|---------|
| Node.js | v16.x or later | JavaScript runtime |
| Ganache | v7.x (GUI recommended) | Local Ethereum blockchain |
| MetaMask | Latest | Browser wallet |
| Remix IDE | Web-based | Smart contract deployment |
| Modern Browser | Chrome/Firefox/Brave | Test interface |

---

## Quick Start Guide

```bash
# 1. Clone the repository
git clone https://github.com/Selva-Eco/SELVA-Traceability---Test-Suite.git
cd SELVA-Traceability---Test-Suite

# 2. Start Ganache (GUI)
# Download from: https://archive.trufflesuite.com/ganache/
# Click "QUICKSTART" to create local blockchain

# 3. Open Remix IDE in browser
# https://remix.ethereum.org/

# 4. Deploy smart contract (see detailed instructions below)

# 5. Open selva-test.html in browser

# 6. Connect MetaMask and run tests
```

---

## Detailed Setup Instructions

### Step 1: Install and Configure Ganache

1. **Download Ganache:**
   - Windows: Download `.exe` from https://archive.trufflesuite.com/ganache/
   - macOS: Download `.dmg` and drag to Applications
   - Linux: Download AppImage and make executable

2. **Launch Ganache:**
   - Open the application
   - Click **"QUICKSTART"** (Ethereum)
   - Note the RPC Server URL: `HTTP://127.0.0.1:7545`

3. **Ganache will provide:**
   - 10 pre-funded accounts (100 ETH each)
   - Chain ID: 1337
   - Instant block mining

### Step 2: Configure MetaMask

1. **Add Ganache Network:**
   - Open MetaMask → Settings → Networks → Add Network
   - Network Name: `Ganache Local`
   - RPC URL: `http://127.0.0.1:7545`
   - Chain ID: `1337`
   - Currency Symbol: `ETH`

2. **Import Test Accounts:**
   - In Ganache, click the key icon next to Account 0
   - Copy the private key
   - In MetaMask: Account menu → Import Account → Paste private key
   - **Repeat for Accounts 1 and 2** (needed for multi-account tests)

### Step 3: Deploy Smart Contract

1. **Open Remix IDE:** https://remix.ethereum.org/

2. **Create Contract File:**
   - In File Explorer, create new file: `SELVATraceability.sol`
   - Copy the entire content from `SELVATraceability.sol` in this repository

3. **Compile:**
   - Go to Solidity Compiler tab
   - Select compiler version: `0.8.17`
   - Click "Compile SELVATraceability.sol"
   - Ensure no errors (warnings are OK)

4. **Deploy:**
   - Go to Deploy & Run Transactions tab
   - Environment: **"Injected Provider - MetaMask"**
   - MetaMask will prompt to connect - approve it
   - Ensure Account 0 (first imported account) is selected
   - Click "Deploy"
   - Confirm transaction in MetaMask

5. **Copy Contract Address:**
   - After deployment, contract appears under "Deployed Contracts"
   - Click the copy icon next to the contract address
   - Save this address - you'll need it for testing

### Step 4: Open Test Interface

1. Open `selva-test.html` in your browser
2. You can open it directly (file://) or serve via local server:
   ```bash
   # Python 3
   python -m http.server 8000
   # Then open http://localhost:8000/selva-test.html
   ```

---

## Running the Tests

### Initial Setup in Test Interface

1. **Connect Wallet:**
   - Click "🦊 Connect MetaMask"
   - Approve connection in MetaMask popup
   - Status should show "Connected"

2. **Set Contract Address:**
   - Paste the deployed contract address
   - Click "✓ Set Contract Address"
   - Click "🔍 Test Connection" to verify

### Execute Test Suites

#### Section S4.1 - Operational Scenario
Click **"▶️ Run Complete Workflow"** to execute:
- Step 1: User Registration
- Step 2: Producer Authorization
- Step 3: Product Registration
- Step 4: Ownership Transfer
- Step 5: Audit Trail Verification

#### Section S5.1 - Fraud Prevention
Click **"🔍 Run 6 Fraud Tests"** to execute:
- Test 1: Duplicate Registration Prevention
- Test 2: Unauthorized Transfer Prevention
- Test 3: Data Immutability Validation
- Test 4: Volume Inflation Detection
- Test 5: Transaction Non-Repudiation
- Test 6: Over-exploitation Detection (GPS)

### Manual Testing
Use the individual tools to:
- Register users manually
- Add products with custom parameters
- Transfer products between accounts
- List all registered products

---

## Test Scenarios

### Operational Tests (S4.1)

| Step | Description | Expected Result |
|------|-------------|-----------------|
| 1 | Register user with name and CPF | UserHash returned, event emitted |
| 2 | Promote user to producer | isProducer returns true |
| 3 | Add product (lotId, volume, origin) | Product stored, history created |
| 4 | Transfer product to buyer | currentOwner updated |
| 5 | Query product history | Complete audit trail returned |

### Fraud Prevention Tests (S5.1)

| Test | Fraud Type | Prevention | Detection |
|------|-----------|------------|-----------|
| 1 | Duplicate registration | ✅ Automatic | Immediate |
| 2 | Unauthorized transfer | ✅ Automatic | Immediate |
| 3 | Data tampering | ✅ Impossible | N/A |
| 4 | Volume inflation | ❌ Not prevented | Forensic |
| 5 | Transaction repudiation | ✅ Impossible | ECDSA proof |
| 6 | Over-exploitation | ❌ Not prevented | GPS analysis |

---

## Troubleshooting

### MetaMask Issues

**"Wrong network" error:**
- Ensure MetaMask is connected to Ganache network (Chain ID 1337)
- Check Ganache is running on port 7545

**"Insufficient funds" error:**
- Import a Ganache account with ETH balance
- Each Ganache account starts with 100 ETH

**Transaction pending forever:**
- Reset MetaMask account: Settings → Advanced → Clear activity tab data
- Restart Ganache and redeploy contract

### Contract Issues

**"User not registered" error:**
- Register the user before promoting to producer
- Use the same account that will be the producer

**"Only producers can add products" error:**
- Ensure the connected account has been promoted to producer
- Use "Test Connection" to verify producer status

**"Only owner can transfer" error:**
- Transfer must be initiated by current product owner
- Check product ownership with getProduct()

### Gas Issues

**"Out of gas" error:**
- Increase gas limit in MetaMask transaction
- v2.0 uses optimized gas, but complex operations may need 300,000+ gas

---

## Technical Details

### Smart Contract Architecture

```
SELVATraceability
├── User Management
│   ├── registerUser(name, cpf) → bytes32 userHash
│   └── makeProducer(address) → void [onlyOwner]
├── Product Management
│   ├── addProduct(lotId, volume, origin, docHash) [onlyProducer]
│   ├── transferProduct(lotId, newOwner) [onlyCurrentOwner]
│   └── deactivateProduct(lotId) [onlyOwner]
└── View Functions
    ├── getProduct(lotId) → ProductDetails
    ├── getProductHistory(lotId) → AuditTrail
    ├── listAllLotIds() → string[]
    └── listAllProducers() → address[]
```

### Gas Consumption (Approximate)

| Operation | Gas Used | Notes |
|-----------|----------|-------|
| registerUser | ~80,000 | First registration |
| makeProducer | ~50,000 | Admin action |
| addProduct | ~150,000 | Includes history entry |
| transferProduct | ~70,000 | Updates owner + history |

### Data Structures

```solidity
struct Product {
    string lotId;           // Unique identifier
    uint128 volume;         // Liters (gas optimized)
    string origin;          // Location + species
    address producer;       // Original extractor
    address currentOwner;   // Current holder
    bytes32 documentHash;   // SHA-256 of license
    uint64 createdAt;       // Timestamp
    bool active;            // Status flag
}
```

---

## Repository Structure

```
SELVA-Traceability---Test-Suite/
├── SELVATraceability.sol   # Smart contract (v2.0)
├── selva-test.js           # Test suite JavaScript
├── selva-test.html         # Web interface
└── README.md               # This file
```

---

## License

MIT License - See LICENSE file for details.

---

## Authors

SELVA Research Team  
Federal University of Amazonas (UFAM)  
Contact: rafael.paixao@ufam.edu.br

---

## Acknowledgments

- Truffle Suite for Ganache development tools
- Ethereum Foundation for smart contract documentation
- CNPq and FAPEAM for research funding
