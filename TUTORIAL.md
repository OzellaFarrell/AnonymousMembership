# Hello FHEVM: Your First Confidential dApp Tutorial

Welcome to the complete beginner's guide to building your first confidential application using Fully Homomorphic Encryption Virtual Machine (FHEVM). This tutorial will take you from zero FHEVM knowledge to deploying a fully functional privacy-preserving membership system.

## Table of Contents

1. [What You'll Learn](#what-youll-learn)
2. [Prerequisites](#prerequisites)
3. [Understanding FHEVM Basics](#understanding-fhevm-basics)
4. [Project Overview](#project-overview)
5. [Setting Up Your Development Environment](#setting-up-your-development-environment)
6. [Building the Smart Contract](#building-the-smart-contract)
7. [Creating the Frontend](#creating-the-frontend)
8. [Testing Your Application](#testing-your-application)
9. [Common Pitfalls and Solutions](#common-pitfalls-and-solutions)
10. [Next Steps](#next-steps)

## What You'll Learn

By the end of this tutorial, you will:

- Understand what FHEVM is and why it matters
- Know how to work with encrypted data on-chain
- Build a complete dApp with both smart contracts and frontend
- Handle encrypted inputs and outputs in your application
- Deploy and interact with confidential smart contracts
- Create a user-friendly interface for encrypted operations

## Prerequisites

Before starting, make sure you have:

- **Basic Solidity knowledge**: You should be comfortable writing simple smart contracts
- **Ethereum development familiarity**: Experience with tools like Hardhat, MetaMask, and basic Web3 concepts
- **JavaScript/HTML/CSS basics**: For building the frontend interface
- **Node.js installed**: Version 16 or higher
- **MetaMask wallet**: For testing and interacting with your dApp

**No cryptography or advanced mathematics knowledge required!**

## Understanding FHEVM Basics

### What is FHEVM?

FHEVM (Fully Homomorphic Encryption Virtual Machine) allows you to perform computations on encrypted data without ever decrypting it. Think of it as a magic box where you can:

1. Put encrypted data in
2. Perform calculations on the encrypted data
3. Get encrypted results out
4. Only the authorized person can decrypt the final result

### Why Use FHEVM?

Traditional blockchain applications expose all data publicly. FHEVM enables:

- **Privacy**: Keep sensitive data encrypted on-chain
- **Confidentiality**: Perform calculations without revealing intermediate values
- **Transparency**: Maintain blockchain's transparency while protecting individual privacy
- **Trust**: No need to trust third parties with your sensitive data

### Key Concepts

- **Encrypted Types**: `euint8`, `euint16`, `euint32`, etc. - these are encrypted versions of regular integers
- **TFHE Library**: The toolset for working with encrypted data in Solidity
- **Encrypted Inputs**: Data that users encrypt before sending to your contract
- **Decryption**: Converting encrypted results back to readable form (only for authorized users)

## Project Overview

We'll build an **Anonymous Membership System** that demonstrates core FHEVM concepts:

### Features
- **Anonymous Registration**: Users can register without revealing personal information
- **Private Activity Tracking**: Record encrypted activity scores
- **Confidential Level Calculation**: Determine membership levels on encrypted data
- **Secure Token Generation**: Create anonymous access tokens

### Smart Contract Functionality
- Encrypted member registration
- Private activity score recording
- Automatic level progression based on encrypted thresholds
- Administrative functions with privacy preservation

### Frontend Features
- Wallet connection
- Encrypted data submission
- Real-time status updates
- User-friendly interface for complex cryptographic operations

## Setting Up Your Development Environment

### Step 1: Install Dependencies

```bash
npm install --save-dev hardhat
npm install --save-dev @nomicfoundation/hardhat-toolbox
npm install fhevmjs
npm install ethers
```

### Step 2: Initialize Hardhat Project

```bash
npx hardhat init
```

### Step 3: Configure Hardhat for FHEVM

Create or update `hardhat.config.js`:

```javascript
require("@nomicfoundation/hardhat-toolbox");

module.exports = {
  solidity: "0.8.19",
  networks: {
    zama: {
      url: "https://devnet.zama.ai/",
      accounts: [process.env.PRIVATE_KEY],
      chainId: 8009,
    },
  },
};
```

### Step 4: Install FHEVM Dependencies

```bash
npm install tfhe-hardhat-plugin
```

Add to your `hardhat.config.js`:

```javascript
require("tfhe-hardhat-plugin");
```

## Building the Smart Contract

### Step 1: Understanding Encrypted Types

In FHEVM, instead of using regular `uint` types, we use encrypted versions:

```solidity
// Regular Solidity
uint256 public score = 100;

// FHEVM
euint32 private encryptedScore;
```

### Step 2: Import TFHE Library

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "fhevm/lib/TFHE.sol";
```

### Step 3: Core Contract Structure

Let's examine our main contract:

```solidity
contract AnonymousMembership {
    using TFHE for euint32;

    struct Member {
        bool isRegistered;
        bool isAnonymous;
        euint32 encryptedActivityScore;
        uint256 joinTimestamp;
        uint8 membershipLevel;
    }

    mapping(address => Member) public members;
    mapping(bytes32 => bool) public validTokens;

    address public admin;
    uint256 public totalMembers;
}
```

### Step 4: Encrypted Registration Function

```solidity
function registerAnonymous(bytes32 anonymousToken, bytes calldata encryptedScore) external {
    require(validTokens[anonymousToken], "Invalid token");
    require(!members[msg.sender].isRegistered, "Already registered");

    // Convert encrypted input to euint32
    euint32 score = TFHE.asEuint32(encryptedScore);

    members[msg.sender] = Member({
        isRegistered: true,
        isAnonymous: true,
        encryptedActivityScore: score,
        joinTimestamp: block.timestamp,
        membershipLevel: 1
    });

    totalMembers++;
    validTokens[anonymousToken] = false; // Use token once
}
```

### Step 5: Encrypted Activity Recording

```solidity
function recordPrivateActivity(bytes calldata encryptedNewScore) external {
    require(members[msg.sender].isRegistered, "Not registered");

    euint32 newScore = TFHE.asEuint32(encryptedNewScore);

    // Add to existing score (computation on encrypted data!)
    members[msg.sender].encryptedActivityScore =
        TFHE.add(members[msg.sender].encryptedActivityScore, newScore);

    // Update membership level based on encrypted score
    _updateMembershipLevel(msg.sender);
}
```

### Step 6: Level Calculation on Encrypted Data

```solidity
function _updateMembershipLevel(address member) private {
    euint32 score = members[member].encryptedActivityScore;

    // Create encrypted thresholds
    euint32 bronzeThreshold = TFHE.asEuint32(100);
    euint32 silverThreshold = TFHE.asEuint32(500);
    euint32 goldThreshold = TFHE.asEuint32(1000);

    // Compare encrypted values
    ebool isGold = TFHE.gte(score, goldThreshold);
    ebool isSilver = TFHE.gte(score, silverThreshold);
    ebool isBronze = TFHE.gte(score, bronzeThreshold);

    // This is a simplified version - in production, you'd need more complex logic
    // to handle the conditional updates while keeping data encrypted

    emit MembershipLevelUpdated(member, block.timestamp);
}
```

## Creating the Frontend

### Step 1: HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anonymous Membership System</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <header>
            <h1>Anonymous Membership System</h1>
            <p>Privacy-focused membership with FHEVM encryption</p>
        </header>

        <div class="wallet-section">
            <button id="connectWallet">Connect Wallet</button>
        </div>

        <div id="mainContent" class="hidden">
            <!-- Your app content here -->
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/ethers@6.15.0/dist/ethers.umd.min.js"></script>
    <script type="module" src="app.js"></script>
</body>
</html>
```

### Step 2: JavaScript for FHEVM Integration

```javascript
import { createFhevmInstance } from 'fhevmjs';

class FHEVMApp {
    constructor() {
        this.provider = null;
        this.signer = null;
        this.contract = null;
        this.fhevmInstance = null;
        this.contractAddress = "YOUR_CONTRACT_ADDRESS";
        this.contractABI = []; // Your contract ABI
    }

    async init() {
        // Initialize FHEVM instance
        this.fhevmInstance = await createFhevmInstance({
            chainId: 8009,
            networkUrl: "https://devnet.zama.ai/",
        });

        this.setupEventListeners();
    }

    async connectWallet() {
        if (typeof window.ethereum !== 'undefined') {
            try {
                await window.ethereum.request({ method: 'eth_requestAccounts' });
                this.provider = new ethers.BrowserProvider(window.ethereum);
                this.signer = await this.provider.getSigner();

                this.contract = new ethers.Contract(
                    this.contractAddress,
                    this.contractABI,
                    this.signer
                );

                this.updateUI();
            } catch (error) {
                console.error('Failed to connect wallet:', error);
            }
        }
    }

    async encryptValue(value) {
        // Encrypt the value using FHEVM
        const encrypted = this.fhevmInstance.encrypt32(value);
        return encrypted;
    }

    async registerAnonymous(token, activityScore) {
        try {
            // Encrypt the activity score
            const encryptedScore = await this.encryptValue(activityScore);

            // Call contract function
            const tx = await this.contract.registerAnonymous(
                ethers.id(token), // Convert token to bytes32
                encryptedScore
            );

            await tx.wait();
            this.showMessage('Registration successful!', 'success');
        } catch (error) {
            console.error('Registration failed:', error);
            this.showMessage('Registration failed', 'error');
        }
    }

    async recordActivity(activityScore) {
        try {
            const encryptedScore = await this.encryptValue(activityScore);

            const tx = await this.contract.recordPrivateActivity(encryptedScore);
            await tx.wait();

            this.showMessage('Activity recorded successfully!', 'success');
        } catch (error) {
            console.error('Activity recording failed:', error);
            this.showMessage('Failed to record activity', 'error');
        }
    }
}

// Initialize the app
const app = new FHEVMApp();
app.init();
```

### Step 3: Handling Encrypted Data

One of the key challenges with FHEVM is handling encrypted data properly:

```javascript
// Encrypting user input
async function encryptUserInput(value) {
    // Validate input
    if (isNaN(value) || value < 0) {
        throw new Error('Invalid input value');
    }

    // Encrypt using FHEVM instance
    const encrypted = await fhevmInstance.encrypt32(parseInt(value));
    return encrypted;
}

// Decrypting results (only possible if you have permission)
async function decryptResult(encryptedResult, userAddress) {
    try {
        // Generate decryption key (requires user's private key)
        const decryptionKey = await fhevmInstance.generatePublicKey({
            verifyingContract: contractAddress,
        });

        // Request decryption from contract
        const decrypted = await contract.decrypt(encryptedResult, decryptionKey);
        return decrypted;
    } catch (error) {
        console.error('Decryption failed:', error);
        return null;
    }
}
```

## Testing Your Application

### Step 1: Local Testing

```javascript
// test/AnonymousMembership.test.js
const { expect } = require("chai");
const { ethers } = require("hardhat");

describe("AnonymousMembership", function () {
    let contract;
    let owner;
    let member;

    beforeEach(async function () {
        [owner, member] = await ethers.getSigners();

        const AnonymousMembership = await ethers.getContractFactory("AnonymousMembership");
        contract = await AnonymousMembership.deploy();
        await contract.deployed();
    });

    it("Should register anonymous member", async function () {
        // Generate test token
        const token = ethers.id("test-token");
        await contract.generateAnonymousToken();

        // Encrypt test score
        const testScore = 150;
        const encryptedScore = await encryptValue(testScore);

        // Register member
        await contract.connect(member).registerAnonymous(token, encryptedScore);

        // Verify registration
        const memberData = await contract.members(member.address);
        expect(memberData.isRegistered).to.be.true;
        expect(memberData.isAnonymous).to.be.true;
    });
});
```

### Step 2: Integration Testing

Test the complete flow from frontend to contract:

```javascript
async function testCompleteFlow() {
    // 1. Connect wallet
    await app.connectWallet();

    // 2. Generate admin token
    await app.contract.generateAnonymousToken();

    // 3. Register anonymous member
    await app.registerAnonymous("test-token-123", 150);

    // 4. Record activity
    await app.recordActivity(75);

    // 5. Check membership level update
    const member = await app.contract.members(app.signer.address);
    console.log('Member level:', member.membershipLevel);
}
```

## Common Pitfalls and Solutions

### 1. Encrypted Type Mismatches

**Problem**: Using wrong encrypted types or mixing encrypted/unencrypted values.

```solidity
// ❌ Wrong
euint32 encrypted = 100; // Can't assign plain value to encrypted type

// ✅ Correct
euint32 encrypted = TFHE.asEuint32(encryptedInput);
```

### 2. Forgetting Encryption Frontend

**Problem**: Sending plain values instead of encrypted ones.

```javascript
// ❌ Wrong
await contract.recordActivity(150);

// ✅ Correct
const encrypted = await fhevmInstance.encrypt32(150);
await contract.recordActivity(encrypted);
```

### 3. Trying to Read Encrypted Values Directly

**Problem**: Attempting to read encrypted values without proper decryption.

```solidity
// ❌ Wrong - This won't work
function getScore() public view returns (uint32) {
    return members[msg.sender].encryptedActivityScore; // Can't return encrypted as plain
}

// ✅ Correct - Use view functions with decryption
function getScore() public view returns (bytes memory) {
    return TFHE.decrypt(members[msg.sender].encryptedActivityScore);
}
```

### 4. Gas Estimation Issues

**Problem**: FHEVM operations consume more gas than regular operations.

```javascript
// ✅ Always specify higher gas limits for FHEVM transactions
const tx = await contract.recordActivity(encrypted, {
    gasLimit: 500000 // Much higher than normal
});
```

### 5. Network Configuration

**Problem**: Wrong network settings for FHEVM.

```javascript
// ✅ Correct Zama testnet configuration
const ZAMA_NETWORK = {
    chainId: 8009,
    name: "Zama Devnet",
    rpcUrl: "https://devnet.zama.ai/",
    blockExplorer: "https://main.explorer.zama.ai/"
};
```

## Advanced Concepts

### Working with Conditional Logic

FHEVM provides encrypted boolean operations:

```solidity
function updateLevelWithConditions(address member) private {
    euint32 score = members[member].encryptedActivityScore;
    euint32 threshold = TFHE.asEuint32(500);

    // Encrypted comparison
    ebool qualifiesForSilver = TFHE.gte(score, threshold);

    // Conditional execution (simplified)
    // Note: Real implementation requires more complex patterns
    if (TFHE.decrypt(qualifiesForSilver)) {
        members[member].membershipLevel = 2;
    }
}
```

### Handling Multiple Encrypted Inputs

```solidity
function complexCalculation(
    bytes calldata encInput1,
    bytes calldata encInput2,
    bytes calldata encInput3
) external {
    euint32 val1 = TFHE.asEuint32(encInput1);
    euint32 val2 = TFHE.asEuint32(encInput2);
    euint32 val3 = TFHE.asEuint32(encInput3);

    // Perform encrypted arithmetic
    euint32 sum = TFHE.add(val1, TFHE.add(val2, val3));
    euint32 average = TFHE.div(sum, TFHE.asEuint32(3));

    // Store encrypted result
    results[msg.sender] = average;
}
```

## Best Practices

### 1. Security Considerations

- Always validate encrypted inputs
- Use proper access controls
- Never expose raw encrypted data unnecessarily
- Implement proper event logging for auditability

### 2. Gas Optimization

- Batch multiple encrypted operations when possible
- Use appropriate encrypted types (euint8 vs euint32)
- Cache frequently used encrypted values
- Consider off-chain computation for complex operations

### 3. User Experience

- Provide clear feedback during encryption processes
- Handle loading states for longer FHEVM operations
- Offer fallback options if encryption fails
- Educate users about privacy benefits

### 4. Error Handling

```javascript
async function robustEncryption(value) {
    try {
        // Validate input
        if (!value || isNaN(value)) {
            throw new Error('Invalid input value');
        }

        // Check FHEVM instance
        if (!fhevmInstance) {
            throw new Error('FHEVM not initialized');
        }

        // Encrypt with timeout
        const encrypted = await Promise.race([
            fhevmInstance.encrypt32(value),
            new Promise((_, reject) =>
                setTimeout(() => reject(new Error('Encryption timeout')), 10000)
            )
        ]);

        return encrypted;
    } catch (error) {
        console.error('Encryption failed:', error);
        throw error;
    }
}
```

## Deployment Guide

### Step 1: Deploy to Zama Testnet

```bash
npx hardhat run scripts/deploy.js --network zama
```

### Step 2: Verify Contract

```bash
npx hardhat verify --network zama DEPLOYED_CONTRACT_ADDRESS
```

### Step 3: Frontend Deployment

Update your frontend configuration:

```javascript
const CONFIG = {
    contractAddress: "YOUR_DEPLOYED_CONTRACT_ADDRESS",
    network: {
        chainId: 8009,
        name: "Zama Devnet",
        rpcUrl: "https://devnet.zama.ai/"
    }
};
```

## Next Steps

Congratulations! You've built your first FHEVM application. Here's what you can explore next:

### 1. Advanced FHEVM Features
- Complex encrypted computations
- Multi-party computation scenarios
- Advanced access control patterns
- Encrypted voting systems

### 2. Performance Optimization
- Gas optimization strategies
- Efficient encrypted data structures
- Batch processing techniques
- Client-side computation offloading

### 3. Real-World Applications
- Private voting systems
- Confidential auctions
- Privacy-preserving DeFi
- Encrypted identity management

### 4. Community Resources
- [Zama Documentation](https://docs.zama.ai/)
- [FHEVM Developer Forums](https://community.zama.ai/)
- [Example Projects Repository](https://github.com/zama-ai/fhevm)
- [Regular Developer Workshops](https://zama.ai/events)

## Conclusion

You've successfully built a complete FHEVM application that demonstrates:

- Encrypted data handling on-chain
- Privacy-preserving computations
- User-friendly interfaces for complex cryptography
- Real-world application of confidential computing

FHEVM opens up entirely new possibilities for blockchain applications where privacy is paramount. The patterns you've learned here can be applied to countless other use cases where traditional blockchain transparency conflicts with privacy requirements.

Remember: the key to mastering FHEVM is practice. Start with simple encrypted operations and gradually build up to more complex privacy-preserving systems.

Happy building with FHEVM! 🔐✨

---

*This tutorial is part of the Zama FHEVM developer education initiative. For more advanced tutorials and examples, visit our [GitHub repository](https://github.com/OzellaFarrell/AnonymousMembership).*