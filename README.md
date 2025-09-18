# 📋 Blockchain API Documentation

This documentation provides comprehensive information about integrating with the QNMAX blockchain using Geth RPC. This API allows you to interact with both the QNMAX Mainnet and Testnet networks.

## 🌐 Network Configuration

### QNMAX Mainnet
The primary production network for the QNMAX blockchain.

```typescript
export const qnmaxMainnet = defineChain({
  id: 265,
  name: "QNMAX",
  nativeCurrency: {
    decimals: 18,
    name: "QNM",
    symbol: "QNM",
  },
  rpcUrls: {
    default: {
      http: ["https://mainnet.qnmax.com"],
    },
  },
  blockExplorers: {
    default: {
      name: "QNMAX Explorer",
      url: "https://scan.qnmax.com",
    },
  },
})
```

**Network Details:**
- **Chain ID**: 265
- **Currency**: QNM (Qnmax)
- **Decimals**: 18
- **RPC Endpoint**: https://mainnet.qnmax.com
- **Block Explorer**: https://scan.qnmax.com

### QNMAX Testnet
The testing network for development and deployment testing.

```typescript
export const qnmaxTestnet = defineChain({
  id: 2666,
  name: "QNMAX TESTNET",
  nativeCurrency: {
    decimals: 18,
    name: "tQNM",
    symbol: "tQNM",
  },
  rpcUrls: {
    default: {
      http: ["https://testnet.qnmax.com"],
    },
  },
  blockExplorers: {
    default: {
      name: "QNMAX Testnet Explorer",
      url: "https://testnet-explorer.qnmax.com",
    },
  },
})
```

**Network Details:**
- **Chain ID**: 2666
- **Currency**: tQNM (Test Qnmax)
- **Decimals**: 18
- **RPC Endpoint**: https://testnet.qnmax.com
- **Block Explorer**: https://testnet-explorer.qnmax.com

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ 
- npm or yarn
- Ethereum wallet (MetaMask, etc.)
- Basic knowledge of blockchain concepts

### Installation

```bash
# Clone the repository
git clone <your-repository-url>
cd <your-project-name>

# Install dependencies
npm install

# Start development server
npm run dev
```

### Setting Up Your Wallet

1. **Install MetaMask** or compatible wallet
2. **Add QNMAX Networks** to your wallet:

**For Mainnet:**
- Network Name: QNMAX
- RPC URL: https://mainnet.qnmax.com
- Chain ID: 265
- Currency Symbol: QNM
- Block Explorer: https://scan.qnmax.com

**For Testnet:**
- Network Name: QNMAX TESTNET
- RPC URL: https://testnet.qnmax.com
- Chain ID: 2666
- Currency Symbol: tQNM
- Block Explorer: https://testnet-explorer.qnmax.com

## 🔧 Configuration

### Environment Variables

Create a `.env.local` file in your project root:

```env
# Blockchain Configuration
NEXT_PUBLIC_QNMAX_MAINNET_RPC=https://mainnet.qnmax.com
NEXT_PUBLIC_QNMAX_TESTNET_RPC=https://testnet.qnmax.com

# Optional: Private key for server-side operations (keep secure!)
# PRIVATE_KEY=your-private-key-here
```

### Network Configuration File

Create a file at `src/lib/chains.ts`:

```typescript
import { defineChain } from 'viem'

// QNMAX Mainnet Configuration
export const qnmaxMainnet = defineChain({
  id: 265,
  name: "QNMAX",
  nativeCurrency: {
    decimals: 18,
    name: "QNM",
    symbol: "QNM",
  },
  rpcUrls: {
    default: {
      http: [process.env.NEXT_PUBLIC_QNMAX_MAINNET_RPC || "https://mainnet.qnmax.com"],
    },
  },
  blockExplorers: {
    default: {
      name: "QNMAX Explorer",
      url: "https://scan.qnmax.com",
    },
  },
})

// QNMAX Testnet Configuration
export const qnmaxTestnet = defineChain({
  id: 2666,
  name: "QNMAX TESTNET",
  nativeCurrency: {
    decimals: 18,
    name: "tQNM",
    symbol: "tQNM",
  },
  rpcUrls: {
    default: {
      http: [process.env.NEXT_PUBLIC_QNMAX_TESTNET_RPC || "https://testnet.qnmax.com"],
    },
  },
  blockExplorers: {
    default: {
      name: "QNMAX Testnet Explorer",
      url: "https://testnet-explorer.qnmax.com",
    },
  },
})
```

## 📡 API Usage Examples

### Basic Connection Setup

```typescript
import { createPublicClient, http } from 'viem'
import { qnmaxMainnet, qnmaxTestnet } from '@/lib/chains'

// Create clients for both networks
const mainnetClient = createPublicClient({
  chain: qnmaxMainnet,
  transport: http()
})

const testnetClient = createPublicClient({
  chain: qnmaxTestnet,
  transport: http()
})
```

### Getting Account Balance

```typescript
async function getBalance(address: string, network: 'mainnet' | 'testnet' = 'mainnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  
  try {
    const balance = await client.getBalance({
      address: address as `0x${string}`
    })
    
    // Convert from Wei to Ether (or QNM)
    const balanceInQNM = Number(balance) / 1e18
    
    return {
      success: true,
      balance: balanceInQNM,
      network
    }
  } catch (error) {
    console.error('Error fetching balance:', error)
    return {
      success: false,
      error: error.message,
      network
    }
  }
}
```

### Sending Transactions

```typescript
import { createWalletClient, custom } from 'viem'

async function sendTransaction(to: string, amount: number, network: 'mainnet' | 'testnet' = 'mainnet') {
  const chain = network === 'mainnet' ? qnmaxMainnet : qnmaxTestnet
  
  // Create wallet client connected to user's wallet
  const walletClient = createWalletClient({
    chain,
    transport: custom(window.ethereum!)
  })
  
  try {
    // Convert amount to Wei
    const amountInWei = BigInt(amount * 1e18)
    
    const hash = await walletClient.sendTransaction({
      to: to as `0x${string}`,
      value: amountInWei
    })
    
    return {
      success: true,
      transactionHash: hash,
      network
    }
  } catch (error) {
    console.error('Error sending transaction:', error)
    return {
      success: false,
      error: error.message,
      network
    }
  }
}
```

### Smart Contract Interaction

```typescript
import { getContract, parseAbi } from 'viem'

// Example ERC-20 token interaction
async function getTokenBalance(tokenAddress: string, walletAddress: string, network: 'mainnet' | 'testnet' = 'mainnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  
  const erc20Abi = parseAbi([
    'function balanceOf(address owner) view returns (uint256)',
    'function decimals() view returns (uint8)'
  ])
  
  const contract = getContract({
    address: tokenAddress as `0x${string}`,
    abi: erc20Abi,
    client
  })
  
  try {
    const [balance, decimals] = await Promise.all([
      contract.read.balanceOf([walletAddress as `0x${string}`]),
      contract.read.decimals()
    ])
    
    const formattedBalance = Number(balance) / Math.pow(10, Number(decimals))
    
    return {
      success: true,
      balance: formattedBalance,
      decimals: Number(decimals),
      network
    }
  } catch (error) {
    console.error('Error fetching token balance:', error)
    return {
      success: false,
      error: error.message,
      network
    }
  }
}
```

## 🔍 Common RPC Methods

### Block Information

```typescript
// Get latest block number
async function getLatestBlockNumber(network: 'mainnet' | 'testnet' = 'mainnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  return await client.getBlockNumber()
}

// Get block details
async function getBlock(blockNumber: bigint, network: 'mainnet' | 'testnet' = 'mainnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  return await client.getBlock({ blockNumber })
}
```

### Transaction Information

```typescript
// Get transaction receipt
async function getTransactionReceipt(txHash: string, network: 'mainnet' | 'testnet' = 'mainnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  return await client.getTransactionReceipt({
    hash: txHash as `0x${string}`
  })
}

// Get transaction details
async function getTransaction(txHash: string, network: 'mainnet' | 'testnet' = 'mainnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  return await client.getTransaction({
    hash: txHash as `0x${string}`
  })
}
```

## 🛠️ Development Tools

### Network Switching Component

```typescript
'use client'

import { useState } from 'react'
import { useSwitchChain } from 'wagmi'
import { qnmaxMainnet, qnmaxTestnet } from '@/lib/chains'

export function NetworkSwitcher() {
  const { switchChain } = useSwitchChain()
  const [currentNetwork, setCurrentNetwork] = useState<'mainnet' | 'testnet'>('mainnet')

  const handleNetworkChange = (network: 'mainnet' | 'testnet') => {
    setCurrentNetwork(network)
    switchChain({ chainId: network === 'mainnet' ? qnmaxMainnet.id : qnmaxTestnet.id })
  }

  return (
    <div className="flex gap-2">
      <button
        onClick={() => handleNetworkChange('mainnet')}
        className={`px-4 py-2 rounded ${
          currentNetwork === 'mainnet' 
            ? 'bg-blue-500 text-white' 
            : 'bg-gray-200 text-gray-700'
        }`}
      >
        QNMAX Mainnet
      </button>
      <button
        onClick={() => handleNetworkChange('testnet')}
        className={`px-4 py-2 rounded ${
          currentNetwork === 'testnet' 
            ? 'bg-blue-500 text-white' 
            : 'bg-gray-200 text-gray-700'
        }`}
      >
        QNMAX Testnet
      </button>
    </div>
  )
}
```

### Balance Display Component

```typescript
'use client'

import { useEffect, useState } from 'react'
import { useAccount } from 'wagmi'
import { getBalance } from '@/lib/blockchain'

export function BalanceDisplay() {
  const { address } = useAccount()
  const [balance, setBalance] = useState<{ mainnet: number; testnet: number } | null>(null)
  const [loading, setLoading] = useState(false)

  useEffect(() => {
    if (address) {
      fetchBalances()
    }
  }, [address])

  const fetchBalances = async () => {
    if (!address) return
    
    setLoading(true)
    try {
      const [mainnetBalance, testnetBalance] = await Promise.all([
        getBalance(address, 'mainnet'),
        getBalance(address, 'testnet')
      ])

      if (mainnetBalance.success && testnetBalance.success) {
        setBalance({
          mainnet: mainnetBalance.balance,
          testnet: testnetBalance.balance
        })
      }
    } catch (error) {
      console.error('Error fetching balances:', error)
    } finally {
      setLoading(false)
    }
  }

  if (!address) {
    return <div>Please connect your wallet</div>
  }

  if (loading) {
    return <div>Loading balances...</div>
  }

  return (
    <div className="space-y-2">
      <div>
        <strong>Mainnet Balance:</strong> {balance?.mainnet?.toFixed(4) || '0'} QNM
      </div>
      <div>
        <strong>Testnet Balance:</strong> {balance?.testnet?.toFixed(4) || '0'} tQNM
      </div>
    </div>
  )
}
```

## 🚨 Error Handling

### Common Errors and Solutions

#### 1. Network Not Added to Wallet
```typescript
// Add network to wallet programmatically
async function addNetworkToWallet(network: 'mainnet' | 'testnet') {
  const chain = network === 'mainnet' ? qnmaxMainnet : qnmaxTestnet
  
  try {
    await window.ethereum.request({
      method: 'wallet_addEthereumChain',
      params: [{
        chainId: `0x${chain.id.toString(16)}`,
        chainName: chain.name,
        nativeCurrency: chain.nativeCurrency,
        rpcUrls: [chain.rpcUrls.default.http[0]],
        blockExplorerUrls: [chain.blockExplorers.default.url]
      }]
    })
  } catch (error) {
    console.error('Error adding network:', error)
  }
}
```

#### 2. Insufficient Funds
```typescript
async function checkSufficientBalance(address: string, amount: number, network: 'mainnet' | 'testnet') {
  const balanceResult = await getBalance(address, network)
  
  if (!balanceResult.success) {
    return { sufficient: false, error: balanceResult.error }
  }
  
  const sufficient = balanceResult.balance >= amount
  
  return {
    sufficient,
    balance: balanceResult.balance,
    required: amount,
    network
  }
}
```

#### 3. RPC Connection Issues
```typescript
async function testRpcConnection(network: 'mainnet' | 'testnet') {
  const client = network === 'mainnet' ? mainnetClient : testnetClient
  
  try {
    const blockNumber = await client.getBlockNumber()
    return {
      connected: true,
      blockNumber,
      network
    }
  } catch (error) {
    return {
      connected: false,
      error: error.message,
      network
    }
  }
}
```

## 📊 Monitoring and Analytics

### Transaction Monitoring

```typescript
interface TransactionMonitor {
  pendingTransactions: Map<string, Transaction>
  confirmedTransactions: Map<string, Transaction>
  failedTransactions: Map<string, Transaction>
}

class TransactionMonitor {
  private static instance: TransactionMonitor
  private pendingTransactions: Map<string, any> = new Map()
  private confirmedTransactions: Map<string, any> = new Map()
  private failedTransactions: Map<string, any> = new Map()

  static getInstance(): TransactionMonitor {
    if (!TransactionMonitor.instance) {
      TransactionMonitor.instance = new TransactionMonitor()
    }
    return TransactionMonitor.instance
  }

  async addTransaction(txHash: string, network: 'mainnet' | 'testnet') {
    this.pendingTransactions.set(txHash, { hash: txHash, network, timestamp: Date.now() })
    await this.monitorTransaction(txHash, network)
  }

  private async monitorTransaction(txHash: string, network: 'mainnet' | 'testnet') {
    const client = network === 'mainnet' ? mainnetClient : testnetClient
    
    const checkStatus = async () => {
      try {
        const receipt = await client.getTransactionReceipt({
          hash: txHash as `0x${string}`
        })

        if (receipt) {
          if (receipt.status === 'success') {
            this.pendingTransactions.delete(txHash)
            this.confirmedTransactions.set(txHash, { ...receipt, network })
          } else {
            this.pendingTransactions.delete(txHash)
            this.failedTransactions.set(txHash, { ...receipt, network })
          }
        } else {
          // Continue monitoring
          setTimeout(checkStatus, 5000)
        }
      } catch (error) {
        console.error('Error monitoring transaction:', error)
        this.pendingTransactions.delete(txHash)
        this.failedTransactions.set(txHash, { error: error.message, network })
      }
    }

    checkStatus()
  }

  getTransactionStatus(txHash: string) {
    if (this.confirmedTransactions.has(txHash)) {
      return { status: 'confirmed', data: this.confirmedTransactions.get(txHash) }
    }
    if (this.failedTransactions.has(txHash)) {
      return { status: 'failed', data: this.failedTransactions.get(txHash) }
    }
    if (this.pendingTransactions.has(txHash)) {
      return { status: 'pending', data: this.pendingTransactions.get(txHash) }
    }
    return { status: 'not_found' }
  }
}
```

## 🔒 Security Best Practices

### 1. Private Key Management
- Never store private keys in client-side code
- Use environment variables for server-side operations
- Implement proper encryption for sensitive data

### 2. Input Validation
```typescript
function validateAddress(address: string): boolean {
  return /^0x[a-fA-F0-9]{40}$/.test(address)
}

function validateAmount(amount: number): boolean {
  return amount > 0 && Number.isFinite(amount)
}
```

### 3. Rate Limiting
```typescript
class RateLimiter {
  private requests: Map<string, number[]> = new Map()
  private windowMs: number = 60000 // 1 minute
  private maxRequests: number = 100

  canMakeRequest(identifier: string): boolean {
    const now = Date.now()
    const userRequests = this.requests.get(identifier) || []
    
    // Remove old requests
    const validRequests = userRequests.filter(time => now - time < this.windowMs)
    
    if (validRequests.length >= this.maxRequests) {
      return false
    }
    
    validRequests.push(now)
    this.requests.set(identifier, validRequests)
    return true
  }
}
```

## 📦 Smart Contract Development

### Prerequisites for Contract Development

- **Solidity**: Smart contract programming language
- **Hardhat/Foundry**: Development frameworks
- **Node.js & npm**: Package management
- **MetaMask**: Wallet for deployment
- **Test QNM**: For testnet deployment

### Setting Up Development Environment

#### Option 1: Using Hardhat

```bash
# Initialize Hardhat project
npm init -y
npm install --save-dev hardhat
npm install --save-dev @nomicfoundation/hardhat-toolbox
npm install --save-dev @openzeppelin/contracts

# Create Hardhat config
npx hardhat init
```

**Hardhat Configuration (`hardhat.config.js`):**
```javascript
require("@nomicfoundation/hardhat-toolbox");

/** @type import('hardhat/config').HardhatConfig */
module.exports = {
  solidity: "0.8.20",
  networks: {
    qnmaxTestnet: {
      url: "https://testnet.qnmax.com",
      accounts: [process.env.PRIVATE_KEY],
      chainId: 2666,
    },
    qnmaxMainnet: {
      url: "https://mainnet.qnmax.com",
      accounts: [process.env.PRIVATE_KEY],
      chainId: 265,
    },
  },
  etherscan: {
    apiKey: {
      qnmaxTestnet: "YOUR_TESTNET_API_KEY",
      qnmaxMainnet: "YOUR_MAINNET_API_KEY",
    },
    customChains: [
      {
        network: "qnmaxTestnet",
        chainId: 2666,
        urls: {
          apiURL: "https://testnet-explorer.qnmax.com/api",
          browserURL: "https://testnet-explorer.qnmax.com",
        },
      },
      {
        network: "qnmaxMainnet",
        chainId: 265,
        urls: {
          apiURL: "https://scan.qnmax.com/api",
          browserURL: "https://scan.qnmax.com",
        },
      },
    ],
  },
};
```

#### Option 2: Using Foundry

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Initialize new project
forge init my-project
cd my-project

# Install OpenZeppelin contracts
forge install OpenZeppelin/openzeppelin-contracts
```

**Foundry Configuration (`foundry.toml`):**
```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]

[rpc_endpoints]
qnmaxTestnet = "https://testnet.qnmax.com"
qnmaxMainnet = "https://mainnet.qnmax.com"

[etherscan]
qnmaxTestnet = { key = "YOUR_TESTNET_API_KEY", url = "https://testnet-explorer.qnmax.com/api" }
qnmaxMainnet = { key = "YOUR_MAINNET_API_KEY", url = "https://scan.qnmax.com/api" }
```

### Sample Smart Contracts

#### 1. ERC-20 Token Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract QNToken is ERC20, Ownable {
    constructor(string memory name, string memory symbol, uint256 initialSupply) 
        ERC20(name, symbol) 
        Ownable(msg.sender)
    {
        _mint(msg.sender, initialSupply * 10**decimals());
    }

    function mint(address to, uint256 amount) public onlyOwner {
        _mint(to, amount * 10**decimals());
    }

    function burn(uint256 amount) public {
        _burn(msg.sender, amount * 10**decimals());
    }
}
```

#### 2. Simple Storage Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleStorage {
    uint256 private storedData;
    address public owner;
    
    event ValueChanged(address indexed who, uint256 oldValue, uint256 newValue);
    
    constructor() {
        owner = msg.sender;
    }
    
    modifier onlyOwner() {
        require(msg.sender == owner, "Only owner can call this function");
        _;
    }
    
    function set(uint256 x) public {
        uint256 oldValue = storedData;
        storedData = x;
        emit ValueChanged(msg.sender, oldValue, x);
    }
    
    function get() public view returns (uint256) {
        return storedData;
    }
    
    function increment() public {
        storedData++;
        emit ValueChanged(msg.sender, storedData - 1, storedData);
    }
}
```

#### 3. NFT Contract (ERC-721)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/Counters.sol";

contract QNFT is ERC721, ERC721URIStorage, Ownable {
    using Counters for Counters.Counter;
    Counters.Counter private _tokenIdCounter;
    
    uint256 public mintPrice = 0.01 ether;
    bool public mintingEnabled = true;
    
    constructor() ERC721("QNFT", "QNFT") Ownable(msg.sender) {}
    
    function safeMint(address to, string memory uri) public payable {
        require(mintingEnabled, "Minting is not enabled");
        require(msg.value >= mintPrice, "Insufficient payment");
        
        uint256 tokenId = _tokenIdCounter.current();
        _tokenIdCounter.increment();
        
        _safeMint(to, tokenId);
        _setTokenURI(tokenId, uri);
    }
    
    function ownerMint(address to, string memory uri) public onlyOwner {
        uint256 tokenId = _tokenIdCounter.current();
        _tokenIdCounter.increment();
        
        _safeMint(to, tokenId);
        _setTokenURI(tokenId, uri);
    }
    
    function setMintPrice(uint256 newPrice) public onlyOwner {
        mintPrice = newPrice;
    }
    
    function toggleMinting() public onlyOwner {
        mintingEnabled = !mintingEnabled;
    }
    
    function withdraw() public onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }
    
    // The following functions are overrides required by Solidity.
    function tokenURI(uint256 tokenId)
        public
        view
        override(ERC721, ERC721URIStorage)
        returns (string memory)
    {
        return super.tokenURI(tokenId);
    }
    
    function supportsInterface(bytes4 interfaceId)
        public
        view
        override(ERC721, ERC721URIStorage)
        returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }
}
```

## 🚀 Deploying Contracts

### Environment Setup

Create a `.env` file for deployment:

```env
# Private key for deployment (never commit to git!)
PRIVATE_KEY=your-private-key-without-0x

# QNMAX RPC URLs
TESTNET_RPC=https://testnet.qnmax.com
MAINNET_RPC=https://mainnet.qnmax.com

# Explorer API keys for verification
TESTNET_EXPLORER_API_KEY=your-testnet-api-key
MAINNET_EXPLORER_API_KEY=your-mainnet-api-key
```

### Deployment Scripts

#### Hardhat Deployment Scripts

Create `scripts/deploy.js`:

```javascript
async function main() {
  // Get the contract factory
  const SimpleStorage = await ethers.getContractFactory("SimpleStorage");
  
  console.log("Deploying SimpleStorage...");
  
  // Deploy contract
  const simpleStorage = await SimpleStorage.deploy();
  
  await simpleStorage.waitForDeployment();
  
  const address = await simpleStorage.getAddress();
  console.log("SimpleStorage deployed to:", address);
  
  // Initial interaction
  const tx = await simpleStorage.set(42);
  await tx.wait();
  
  console.log("Value set to 42");
  console.log("Current value:", await simpleStorage.get());
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

Create `scripts/deploy-token.js`:

```javascript
async function main() {
  const [deployer] = await ethers.getSigners();
  
  console.log("Deploying contracts with the account:", deployer.address);
  console.log("Account balance:", (await ethers.provider.getBalance(deployer.address)).toString());
  
  // Deploy ERC-20 Token
  const QNToken = await ethers.getContractFactory("QNToken");
  const initialSupply = ethers.parseEther("1000000"); // 1 million tokens
  
  const token = await QNToken.deploy("QNMAX Token", "QNT", initialSupply);
  await token.waitForDeployment();
  
  const tokenAddress = await token.getAddress();
  console.log("QNToken deployed to:", tokenAddress);
  console.log("Token name:", await token.name());
  console.log("Token symbol:", await token.symbol());
  console.log("Total supply:", await token.totalSupply());
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

#### Foundry Deployment Scripts

Create `script/Deploy.s.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Script.sol";
import "../src/SimpleStorage.sol";

contract DeploySimpleStorage is Script {
    function run() external {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        vm.startBroadcast(deployerPrivateKey);
        
        SimpleStorage simpleStorage = new SimpleStorage();
        console.log("SimpleStorage deployed at:", address(simpleStorage));
        
        simpleStorage.set(42);
        console.log("Value set to 42");
        
        vm.stopBroadcast();
    }
}
```

### Deploying to Testnet

#### Using Hardhat

```bash
# Deploy to testnet
npx hardhat run scripts/deploy.js --network qnmaxTestnet

# Deploy token to testnet
npx hardhat run scripts/deploy-token.js --network qnmaxTestnet
```

#### Using Foundry

```bash
# Deploy to testnet
forge script script/Deploy.s.sol --broadcast --rpc-url https://testnet.qnmax.com
```

### Deploying to Mainnet

#### Using Hardhat

```bash
# Deploy to mainnet
npx hardhat run scripts/deploy.js --network qnmaxMainnet

# Deploy token to mainnet
npx hardhat run scripts/deploy-token.js --network qnmaxMainnet
```

#### Using Foundry

```bash
# Deploy to mainnet
forge script script/Deploy.s.sol --broadcast --rpc-url https://mainnet.qnmax.com
```

## ✅ Contract Verification

### Verifying with Hardhat

#### Automatic Verification during Deployment

Create `scripts/deploy-and-verify.js`:

```javascript
async function main() {
  const [deployer] = await ethers.getSigners();
  
  console.log("Deploying contracts with the account:", deployer.address);
  
  // Deploy contract
  const SimpleStorage = await ethers.getContractFactory("SimpleStorage");
  const simpleStorage = await SimpleStorage.deploy();
  await simpleStorage.waitForDeployment();
  
  const address = await simpleStorage.getAddress();
  console.log("SimpleStorage deployed to:", address);
  
  // Wait for a few block confirmations
  console.log("Waiting for block confirmations...");
  await simpleStorage.deploymentTransaction().wait(5);
  
  // Verify the contract
  console.log("Verifying contract...");
  
  try {
    await hre.run("verify:verify", {
      address: address,
      constructorArguments: [],
      contract: "contracts/SimpleStorage.sol:SimpleStorage"
    });
    console.log("Contract verified successfully!");
  } catch (error) {
    console.log("Verification failed:", error.message);
  }
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

#### Manual Verification

```bash
# Verify contract on testnet
npx hardhat verify --network qnmaxTestnet DEPLOYED_CONTRACT_ADDRESS

# Verify contract with constructor arguments
npx hardhat verify --network qnmaxTestnet DEPLOYED_CONTRACT_ADDRESS "Constructor Arg 1" "Constructor Arg 2"

# Verify token contract
npx hardhat verify --network qnmaxTestnet TOKEN_ADDRESS "QNMAX Token" "QNT" 1000000000000000000000000
```

### Verifying with Foundry

#### Automatic Verification

```bash
# Deploy and verify on testnet
forge script script/Deploy.s.sol --broadcast --verify --rpc-url https://testnet.qnmax.com -e TESTNET_EXPLORER_API_KEY

# Deploy and verify on mainnet
forge script script/Deploy.s.sol --broadcast --verify --rpc-url https://mainnet.qnmax.com -e MAINNET_EXPLORER_API_KEY
```

#### Manual Verification

```bash
# Verify contract
forge verify-contract DEPLOYED_ADDRESS src/SimpleStorage.sol:SimpleStorage --chain-id 2666 --watch

# Verify with constructor arguments
forge verify-contract DEPLOYED_ADDRESS src/SimpleStorage.sol:SimpleStorage --chain-id 2666 --constructor-args $(cast abi-encode "constructor()" "") --watch
```

### Verification with Constructor Arguments

#### For ERC-20 Token

```javascript
// deploy-token-verify.js
async function main() {
  const [deployer] = await ethers.getSigners();
  
  console.log("Deploying contracts with the account:", deployer.address);
  
  const initialSupply = ethers.parseEther("1000000");
  const tokenArgs = ["QNMAX Token", "QNT", initialSupply];
  
  const QNToken = await ethers.getContractFactory("QNToken");
  const token = await QNToken.deploy(...tokenArgs);
  await token.waitForDeployment();
  
  const tokenAddress = await token.getAddress();
  console.log("QNToken deployed to:", tokenAddress);
  
  // Wait for confirmations
  await token.deploymentTransaction().wait(5);
  
  // Verify with constructor arguments
  try {
    await hre.run("verify:verify", {
      address: tokenAddress,
      constructorArguments: tokenArgs,
      contract: "contracts/QNToken.sol:QNToken"
    });
    console.log("Token contract verified successfully!");
  } catch (error) {
    console.log("Verification failed:", error.message);
  }
}

main()
  .then(() => process.exit(0))
  .catch((error) => {
    console.error(error);
    process.exit(1);
  });
```

### Troubleshooting Verification Issues

#### Common Issues and Solutions

1. **Contract Already Verified**
   ```bash
   # Force re-verification
   npx hardhat verify --network qnmaxTestnet ADDRESS --force
   ```

2. **Mismatched Constructor Arguments**
   ```javascript
   // Make sure arguments match exactly what was used during deployment
   const args = [
     "Token Name",
     "SYMBOL",
     ethers.parseEther("1000000")
   ];
   
   await hre.run("verify:verify", {
     address: deployedAddress,
     constructorArguments: args
   });
   ```

3. **API Key Issues**
   ```bash
   # Check if API key is set correctly
   echo $TESTNET_EXPLORER_API_KEY
   
   # Set API key temporarily
   export TESTNET_EXPLORER_API_KEY=your-api-key
   ```

4. **Network Issues**
   ```javascript
   // Ensure you're using the correct network
   const network = await ethers.provider.getNetwork();
   console.log("Current network:", network);
   
   // Wait for more confirmations if needed
   await deploymentTransaction.wait(10); // Wait for 10 confirmations
   ```

### Post-Deployment Checklist

#### 1. Verify Contract on Explorer
- Check the block explorer for verified source code
- Ensure all functions are visible
- Verify contract name matches

#### 2. Test Contract Functionality
```javascript
async function testContract(contractAddress, network = 'testnet') {
  const provider = new ethers.JsonRpcProvider(
    network === 'testnet' ? 'https://testnet.qnmax.com' : 'https://mainnet.qnmax.com'
  );
  
  const contract = new ethers.Contract(
    contractAddress,
    ['function get() view returns (uint256)', 'function set(uint256)'],
    provider
  );
  
  // Test read function
  const value = await contract.get();
  console.log('Current value:', value.toString());
  
  // Test write function (if you have a signer)
  const signer = new ethers.Wallet(process.env.PRIVATE_KEY, provider);
  const contractWithSigner = contract.connect(signer);
  
  const tx = await contractWithSigner.set(100);
  await tx.wait();
  
  const newValue = await contract.get();
  console.log('New value:', newValue.toString());
}
```

#### 3. Document Contract Addresses
Create a `deployed-contracts.json` file:

```json
{
  "testnet": {
    "SimpleStorage": "0x1234567890123456789012345678901234567890",
    "QNToken": "0x0987654321098765432109876543210987654321",
    "QNFT": "0x1111111111111111111111111111111111111111",
    "deploymentDate": "2024-01-15T10:30:00Z",
    "deploymentBlock": 1234567
  },
  "mainnet": {
    "SimpleStorage": "0x2222222222222222222222222222222222222222",
    "QNToken": "0x3333333333333333333333333333333333333333",
    "deploymentDate": "2024-01-20T14:45:00Z",
    "deploymentBlock": 2345678
  }
}
```

#### 4. Monitor Contract Activity
```javascript
// Contract monitoring script
async function monitorContract(contractAddress, network = 'testnet') {
  const provider = new ethers.JsonRpcProvider(
    network === 'testnet' ? 'https://testnet.qnmax.com' : 'https://mainnet.qnmax.com'
  );
  
  // Listen for events
  const contract = new ethers.Contract(
    contractAddress,
    ['event ValueChanged(address indexed who, uint256 oldValue, uint256 newValue)'],
    provider
  );
  
  contract.on('ValueChanged', (who, oldValue, newValue) => {
    console.log(`Value changed by ${who}: ${oldValue} -> ${newValue}`);
  });
  
  console.log(`Monitoring contract ${contractAddress} for events...`);
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow TypeScript best practices
- Include proper error handling
- Add comprehensive comments
- Write tests for new functionality
- Update documentation as needed
- Test contracts on testnet before mainnet deployment

## 📞 Support

For support and questions:

- **Documentation**: Check this README and inline code comments
- **Issues**: Create an issue on GitHub with detailed description
- **Discussions**: Join our GitHub Discussions for community help
- **Explorer**: Use the block explorers for transaction verification
  - Mainnet: https://scan.qnmax.com
  - Testnet: https://testnet-explorer.qnmax.com

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🔗 Useful Links

- [QNMAX Mainnet Explorer](https://scan.qnmax.com)
- [QNMAX Testnet Explorer](https://testnet-explorer.qnmax.com)
- [Viem Documentation](https://viem.sh/)
- [Wagmi Documentation](https://wagmi.sh/)
- [MetaMask Documentation](https://docs.metamask.io/)
- [Hardhat Documentation](https://hardhat.org/)
- [Foundry Documentation](https://book.getfoundry.sh/)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts)

---

**Note**: Always test on the testnet before deploying to mainnet. The QNMAX team provides both networks for development and production use cases. Remember to never commit private keys to version control and always verify your contracts after deployment.
