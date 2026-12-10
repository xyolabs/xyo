# XYO Network

## Decentralized AI Data Infrastructure, Blockchain, and Web3

> **XYO Network** is building decentralized data infrastructure that connects the physical and digital worlds through cryptographic verification, blockchain technology, and real-world data networks. By combining XYO Layer One, decentralized physical infrastructure (DePIN), Proof of Location, Proof of Origin, and Bound Witness technology, XYO enables applications to establish where data comes from, when events occur, and whether information can be trusted. Its infrastructure supports Web3 applications, AI systems, autonomous agents, logistics, real-world assets, and other data-driven services that require reliable and verifiable real-world information.

---

## Core Infrastructure

- **XYO Layer One**: A purpose-built Layer 1 blockchain designed for data validation, permanent data records, smart contracts, and scalable decentralized applications.
- **Bound Witness Protocol**: A cryptographic interaction mechanism that enables devices to record and verify exchanges, supporting evidence of proximity, data origin, and integrity.
- **Proof of Location**: Technology for validating location-related information through cryptographically signed and corroborated observations.
- **Proof of Origin**: Infrastructure for establishing data provenance, including its source, sequence, and integrity.
- **XYO DePIN Network**: A decentralized physical infrastructure network connecting participants, devices, and real-world data contributors.
- **COIN App**: A consumer-facing application that allows participants to contribute real-world data and participate in the XYO ecosystem.
- **XYO Wallet and Token Infrastructure**: Blockchain-based infrastructure supporting network participation, token utility, and interactions with XYO Layer One.
- **Dual-Token Architecture**: XYO and XL1 serve different roles in the ecosystem, with XYO supporting the broader contributor economy and XL1 supporting Layer One transactions and network operations.

---

## Ecosystem and Development Directions

- **AI Data Infrastructure**: Providing verifiable real-world data and provenance that AI systems can use as trusted inputs.
- **AI Agent Integration**: Enabling AI agents and developer tools to access and work with XYO's data and verification capabilities.
- **Real-World Data Verification**: Establishing cryptographic evidence for the origin, integrity, and history of physical-world information.
- **Decentralized AI Applications**: Supporting AI applications that require reliable real-world observations, traceable data sources, and verifiable information.
- **Autonomous Systems and Machine Intelligence**: Providing data-verification infrastructure for applications involving connected devices, autonomous machines, and intelligent systems.
- **Web3 Data Infrastructure**: Enabling decentralized applications and smart contracts to reference verifiable real-world data.
- **Real-World Asset (RWA) Applications**: Providing data verification and provenance capabilities for applications connected to physical assets.
- **DePIN Ecosystem Expansion**: Supporting distributed participation, device contributions, and real-world data collection.
- **Scalable Data Infrastructure**: Developing blockchain and data-processing capabilities for applications that require large volumes of verifiable information.


[![React](https://img.shields.io/badge/React-16.13.1-61dafb?logo=react)](#)
[![Node.js](https://img.shields.io/badge/Node.js-Express-43853d?logo=node.js)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9-blue?logo=typescript)](#)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb)](#)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8.1-black?logo=socket.io)](#)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.1.3-purple?logo=bootstrap)](#)
[![Styled Components](https://img.shields.io/badge/Styled_Components-5.1.1-DB7093?logo=styled-components)](#)
[![Axios](https://img.shields.io/badge/Axios-1.4.0-5A29E4?logo=axios)](#)


## Quick Start

```bash
git clone <git-repository-url>
cd <project directory name>

# Install and start backend dependencies
npm install
npm start

# Install frontend dependencies 
cd frontend
npm install

# Run both with one command from the root:
npm start
```

---

## Config

- **JWT issuance** – `POST /api/auth` in `controllers/auth.js` signs a JWT with `config.JWT_SECRET_KEY` (see `SESSION_EXPIRES_IN`). The payload only contains `user.id` so you can safely extend it.
- **Client storage** – Tokens are pushed into Axios’ default headers via `client/src/helpers/setAuthToken.js`. Persist them in `localStorage`/`sessionStorage` from your auth screen and call `setAuthToken(token)` on boot.
- **Protected routes** – `middleware/auth.js` expects the token in the `x-auth-token` header and injects `req.user`. Use the middleware on any route that needs authenticated identity.

## Contributing Guidelines

### Pre-PR Checklist

- [ ] Branch is updated with `main`  
- [ ] No linting errors
- [ ] No stray console logs or unused variables  
- [ ] UI changes tested on desktop and mobile  
- [ ] Added documentation or comments where needed  
- [ ] Any new `.env` variables are documented  

### Pull Request Rules
- Use clear PR titles:
  - `feat: add tournament lobby UI`
- PR description must include:
  - What changed  
  - Why it changed  
  - How to test  
  - Screenshots for UI updates  
- Tag related issues/tasks.

## Confidentiality
This repository is proprietary to **XYO Network**.

