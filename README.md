<div align="center">

# KeeperRunNet

### The Automation Engine Powering Financial Applications on Stellar

*Reliable. Observable. Scalable. Built for Soroban.*

<p>

[![TypeScript](https://img.shields.io/badge/TypeScript-Scheduler-blue?logo=typescript&style=flat-square)]()
[![Rust](https://img.shields.io/badge/Rust-Indexer-orange?logo=rust&style=flat-square)]()
[![Stellar](https://img.shields.io/badge/Stellar-Soroban-blue?logo=stellar&style=flat-square)]()
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&style=flat-square)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)]()
[![GitHub Org](https://img.shields.io/badge/GitHub-KeeperRunNet-black?logo=github&style=flat-square)](https://github.com/KeeperRunNet)

</p>

</div>

---

## 🎯 Mission

**Build the automation infrastructure that enables developers to create self-operating financial applications on Stellar.**

KeeperRunNet solves a fundamental problem in blockchain development: smart contracts cannot execute themselves. We provide production-grade automation infrastructure so developers can focus on building innovative applications instead of rebuilding blockchain monitoring, scheduling, and execution engines.

---

## 🚀 What We Do

KeeperRunNet Backend is the execution engine behind the KeeperRunNet protocol. It:

- **Continuously monitors** the Stellar network for events and ledger changes
- **Evaluates automation workflows** to determine execution conditions
- **Safely executes transactions** with simulation, retry handling, and failure recovery
- **Exposes APIs** for applications to register and manage automation workflows
- **Provides observability** with metrics, execution history, and health monitoring

### What You Can Build With KeeperRunNet

Developers using KeeperRunNet can create:

- 💱 **Automated Trading** - Trigger trades based on price conditions
- 🏛️ **DAO Operations** - Autonomous governance and fund management
- 💰 **Treasury Management** - Smart rebalancing and asset allocation
- 📊 **Yield Farming** - Automated liquidity provisioning and reward claiming
- 🎯 **Liquidation Engines** - Automatic position liquidation
- 💼 **Payroll** - Scheduled salary distributions
- 🎁 **Subscription Payments** - Recurring payment automation
- 🔐 **Escrow Automation** - Conditional fund releases
- 📈 **Staking Rewards** - Automatic reward distribution
- ⏰ **Scheduled Execution** - Time-based contract invocations

---

## 🏗️ Architecture

KeeperRunNet consists of two specialized services working in harmony:

### Rust Indexer
- **Watches the Stellar network** in real-time
- **Parses Soroban events** and extracts relevant data
- **Stores blockchain state** in PostgreSQL for quick evaluation
- **Handles concurrent processing** efficiently
- **Indexes ledger history** for historical queries

### TypeScript Scheduler
- **Evaluates registered workflows** against indexed blockchain data
- **Simulates transactions** before execution to prevent failures
- **Manages transaction relaying** to Stellar with fee bumping and retries
- **Exposes REST APIs** for workflow management
- **Tracks execution history** and provides comprehensive metrics

```
                     Applications
       (Wallets - DeFi - DAOs - Treasury)

                      REST API
                          |
                          v
             +------------------------+
             |  Scheduler (Express)   |
             |    TypeScript          |
             +-----------+------------+
                         |
             Evaluate Workflows
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
  Simulation      Transaction       PostgreSQL
                    Relayer

                         ^
                         |
              Blockchain Events
                         |
                         v
             +----------------------+
             |    Rust Indexer      |
             +----------+-----------+
                        |
                 Soroban RPC
                        |
                        v
                  Stellar Network
```

---

## 🎨 Why Rust and TypeScript?

Different parts of a blockchain automation engine have different requirements. Rather than forcing one language to handle everything, we use each where it excels:

| Component | Language | Why |
|-----------|----------|-----|
| **Indexer** | Rust | High-throughput, memory-safe, predictable performance for blockchain ingestion |
| **Scheduler** | TypeScript | Rapid development, strong Stellar SDK support, excellent maintainability |

The result is a system that's both **high-performance** and **developer-friendly**.

---

## ✨ Key Features

**🔍 High-Performance Indexing**
- Real-time Soroban RPC polling
- Efficient event parsing and XDR decoding
- Concurrent ledger processing
- PostgreSQL-backed data persistence

**⚙️ Flexible Workflow Engine**
- Multiple trigger types: time-based, ledger height, contract events
- Condition evaluation with blockchain awareness
- Extensible for custom trigger types

**🚀 Reliable Transaction Execution**
- Transaction simulation before submission
- Automatic sequence number management
- Fee bumping strategies
- Persistent retry queues
- Graceful failure recovery

**📊 Production Observability**
- RPC latency metrics
- Active workflow tracking
- Execution success rates
- Queue depth monitoring
- Complete execution history

**🔐 Secure Infrastructure**
- Environment variable secret injection
- Integration with production secret managers
- Docker containerization
- Kubernetes-ready deployment

**📦 Production-Ready Stack**
- Docker & Docker Compose
- PostgreSQL database
- Nginx reverse proxy
- GitHub Actions CI/CD
- MIT Licensed

---

## 📚 Our Repositories

The KeeperRunNet organization maintains several specialized repositories:

### [KeeperRunNet-Backend](https://github.com/KeeperRunNet/KeeperRunNet-Backend)
**The Core Automation Engine**
- TypeScript Scheduler Service (Express.js)
- Rust Indexer Service
- PostgreSQL Database
- Production-ready with Docker & Docker Compose
- Language Composition: 82.3% TypeScript, 16% Dockerfile, 1.7% Rust

### [KeeperRunNet-sdk](https://github.com/KeeperRunNet/KeeperRunNet-sdk)
**Official Client Libraries**
- JavaScript/TypeScript SDK for integrating with KeeperRunNet
- Type-safe interfaces for workflow management
- Easy-to-use API client

### [KeeperRunNet-contracts](https://github.com/KeeperRunNet/KeeperRunNet-contracts)
**Soroban Smart Contracts**
- On-chain contracts for the KeeperRunNet protocol
- Written in Rust
- Handles automation logic at the blockchain level

### [keeperRunNet-Frontend](https://github.com/KeeperRunNet/keeperRunNet-Frontend)
**Web Interface**
- User-friendly dashboard for managing workflows
- Real-time monitoring and metrics visualization
- Workflow creation and management UI

---

## 🤔 Why Not Just Use Cron Jobs?

This is a common question. Traditional scheduling doesn't work for blockchain automation:

| Feature | Cron Jobs | KeeperRunNet |
|---------|-----------|--------------|
| **Triggers** | Time-based only | Time, ledger, events, workflows |
| **Blockchain Awareness** | ❌ None | ✅ Native Soroban integration |
| **Transaction Simulation** | ❌ No | ✅ Yes, before execution |
| **Sequence Management** | ❌ No | ✅ Stellar-aware |
| **Fee Optimization** | ❌ Limited | ✅ Fee bumping & policies |
| **Retry Handling** | ❌ Basic | ✅ Persistent queues |
| **Shared Infrastructure** | ❌ App-specific | ✅ Multi-tenant |
| **Execution History** | ❌ No | ✅ Complete logs & metrics |

**KeeperRunNet understands Stellar. Cron only understands time.**

---

## 🔄 Execution Pipeline

Every automation follows this robust pipeline:

```
1. User registers workflow
   ↓
2. Workflow stored in database
   ↓
3. Indexer watches Stellar
   ↓
4. New ledger or event detected
   ↓
5. Scheduler evaluates workflows
   ↓
6. Is condition satisfied? → If yes, continue
   ↓
7. Simulate transaction execution
   ↓
8. Does simulation succeed? → If yes, continue
   ↓
9. Build and sign transaction
   ↓
10. Submit to Stellar network
   ↓
11. Record execution result
   ↓
12. Update metrics
```

Every step is **observable**, **recoverable**, and designed to **fail safely** rather than silently.

---

## 🛠️ Technology Stack

### Backend Services
- **Runtime:** Node.js, Rust
- **Web Framework:** Express.js
- **Languages:** TypeScript, Rust
- **Database:** PostgreSQL
- **Blockchain:** Stellar SDK, Soroban

### Infrastructure
- **Containerization:** Docker, Docker Compose
- **Reverse Proxy:** Nginx
- **CI/CD:** GitHub Actions
- **Deployment:** Docker, Kubernetes-ready

### Development
- **Build Tools:** Cargo (Rust), npm/yarn (TypeScript)
- **Testing:** Jest, Rust test framework
- **Monitoring:** Built-in metrics, observability

---

## 🚀 Getting Started

### For Backend Developers
1. Visit [KeeperRunNet-Backend](https://github.com/KeeperRunNet/KeeperRunNet-Backend)
2. Clone the repository
3. Follow the setup guide in the README
4. Run with Docker Compose for local development

### For Integration
1. Check out the [KeeperRunNet-sdk](https://github.com/KeeperRunNet/KeeperRunNet-sdk)
2. Install the SDK in your project
3. Reference the documentation and examples
4. Start building automated workflows

### For Smart Contract Development
1. Explore [KeeperRunNet-contracts](https://github.com/KeeperRunNet/KeeperRunNet-contracts)
2. Understand the Soroban contract patterns
3. Integrate with your application contracts

---

## 📄 License

All KeeperRunNet projects are licensed under the **MIT License**. This allows for both open-source and commercial use with proper attribution.

---

## 🤝 Contributing

We welcome contributions from developers interested in blockchain automation infrastructure:

- **Report issues** - Found a bug? Open an issue
- **Submit pull requests** - Have a fix or feature? Submit a PR
- **Improve documentation** - Help us document better
- **Share feedback** - Tell us how KeeperRunNet works for you

Each repository includes contribution guidelines and coding standards.

---

## 📞 Connect With Us

- **GitHub Organization:** [github.com/KeeperRunNet](https://github.com/KeeperRunNet)
- **Main Repository:** [KeeperRunNet-Backend](https://github.com/KeeperRunNet/KeeperRunNet-Backend)

---

<!-- ## 🌟 Key Stats

- **Language Composition:** 82.3% TypeScript, 16% Dockerfile, 1.7% Rust
- **License:** MIT
- **Network:** Active development across multiple services
- **Built for:** Stellar Network & Soroban Smart Contracts

---

<div align="center">

**Built with ❤️ for the Stellar Community**

*Making smart contracts truly autonomous, one automation at a time.*

**[Explore the Backend](https://github.com/KeeperRunNet/KeeperRunNet-Backend)** • **[View SDK](https://github.com/KeeperRunNet/KeeperRunNet-sdk)** • **[Smart Contracts](https://github.com/KeeperRunNet/KeeperRunNet-contracts)**

</div>
