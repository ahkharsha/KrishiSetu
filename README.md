# KrishiSetu - Agricultural Supply-Chain Provenance, IoT Telemetry & DAO Platform

[![Live App](https://img.shields.io/badge/Live%20App-Vercel-black)](https://krishisetu-dao.vercel.app)
[![Smart Contract](https://img.shields.io/badge/Contract-Curtis%20Testnet-blue)](https://curtis.explorer.caldera.xyz/address/0xA79974A617cFD0658bCedD0821A46255d5Df57c9)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636)](./contract/contracts/KrishiSetu.sol)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Decentralized agricultural supply-chain provenance, IoT sensor telemetry bridging, and farmer cooperative governance platform built with Solidity (`0.8.20`, OpenZeppelin), Hardhat, Next.js 15 / Wagmi / ConnectKit, ESP8266 sensor firmware, and Firebase Cloud Functions.

---

## Live App & Deployed Contract

- **Live Web App:** [https://krishisetu-dao.vercel.app](https://krishisetu-dao.vercel.app)
- **Contract Address:** `0xA79974A617cFD0658bCedD0821A46255d5Df57c9`
- **Network:** Curtis Testnet (ApeChain, `chainId: 33111`, RPC `https://curtis.rpc.caldera.xyz/http`)
- **Explorer:** [Curtis Caldera Explorer](https://curtis.explorer.caldera.xyz/address/0xA79974A617cFD0658bCedD0821A46255d5Df57c9)

---

## System Architecture

<div align="center">
  <img src="https://github.com/user-attachments/assets/94fb52b1-8944-45f9-b1c9-3ebec8205804" alt="KrishiSetu System Architecture" width="320"/>
  <br/>
  <sub><b>Figure 1:</b> High-level architecture connecting frontend dApp, smart contract state, and Firebase-backed IoT telemetry.</sub>
</div>

<br/>

<div align="center">
  <img src="https://github.com/user-attachments/assets/5ede7e86-2ee4-4159-bd83-1b55f0c0ed43" alt="KrishiSetu IoT Hardware Setup" width="320"/>
  <br/>
  <sub><b>Figure 2:</b> ESP8266 microcontroller, DHT22 temperature/humidity sensor, and analog soil moisture node (`IoT/SoilData.ino`).</sub>
</div>

---

## Core Modules

### 1. Supply-Chain Provenance & Marketplace (`contract/contracts/KrishiSetu.sol`)
- **Farmer Identity & Scoring:** On-chain farmer profiles tracking `reputationPoints`, `sustainabilityScore`, `knowledgePoints`, and `harvestPoints`, paired with QR verification routes (`/verify/[address]`).
- **6-Stage Crop Lifecycle:** Tracks crop batches deterministically across `SOWN -> GROWING -> HARVESTED -> STORED -> SELLING -> SOLD` across 11 crop enums (`MAIZE`, `RICE`, `WHEAT`, `CASSAVA`, `BEANS`, `SORGHUM`, `MILLET`, `YAM`, `POTATOES`, `COFFEE`, `COTTON`) with stage-specific sustainability scoring and harvest/loss accounting.
- **Direct Marketplace:** Farmers list stored crop inventory (`listCropForSale`) and buyers settle purchases directly on-chain (`purchaseCrop`), routing platform treasury fees to the DAO treasury.
- **Custom Error Guards:** Uses 21 explicit Solidity custom errors (`KrishiSetu__FarmerNotRegistered`, `KrishiSetu__InvalidCropStage`, `KrishiSetu__NotEnoughInSilo`, etc.) and overflow-checked math helpers.

### 2. Cooperative DAO Governance & Education
- **Stake-Backed Proposals (`createProposal`, `voteOnProposal`):** Supports `AdminChange`, `FundAllocation`, and `GeneralProposal` flows with proposal staking and farmer voting.
- **Educational Quests (`addLesson`, `completeLesson`):** On-chain multi-question lessons rewarding farmers with `knowledgePoints` upon completion.

### 3. IoT Telemetry & Scheduled Chain Bridge (`IoT/`)
- **Edge Firmware (`IoT/SoilData.ino`):** ESP8266 node sampling DHT22 temperature/humidity and analog soil moisture (`A0`) every 2 seconds and publishing telemetry to Firebase Realtime Database every 10 seconds.
- **Firebase Cloud Function Bridge (`IoT/Firebase/functions/index.js`):** Scheduled (`every 5 minutes`) Pub/Sub worker reading unpushed `sensorReadings` (`pushedToBlockchain == false`) and submitting transactions to Curtis Testnet via `ethers`.

### 4. Multilingual Web Client (`client/`)
- **Stack:** Next.js 15 (`App Router`), React 18, Wagmi v2, ConnectKit / RainbowKit, Viem, Tailwind CSS, and Recharts.
- **Internationalization:** Localized across 5 languages (`en`, `hi`, `ml`, `ta`, `te` in `client/public/locales/`) covering `/farm`, `/silo`, `/market`, `/dao`, `/learn`, `/climate`, `/admin`, and `/verify/[address]`.

---

## Project Structure

```plaintext
KrishiSetu/
├── contract/
│   ├── contracts/KrishiSetu.sol     # Core Solidity 0.8.20 provenance, marketplace & DAO contract
│   ├── test/KrishiSetuTests.js      # Hardhat/Mocha/Chai test suite (8 describe blocks)
│   ├── scripts/                     # Deployment & educational lesson seeding scripts
│   └── hardhat.config.js            # Curtis Testnet & Hardhat compiler config (viaIR: true)
├── client/                          # Next.js 15 Web3 frontend with 5-language i18n
└── IoT/
    ├── SoilData.ino                 # ESP8266 + DHT22 + soil moisture firmware
    └── Firebase/functions/index.js  # Scheduled Firebase RTDB-to-Curtis bridge
```

---

## Verification & Local Build Status

- **Smart Contract Verification (`contract/`):** Inspected `KrishiSetu.sol` (`1,241` lines) and `test/KrishiSetuTests.js` (`341` lines, covering Deployment, Farmer Management, Treasury, Crop Lifecycle, Marketplace, Governance, Education, and View functions). Running `npx hardhat test` on the unmodified repository currently halts at compile time due to a duplicate `contract KrishiSetu is Ownable {` declaration at `contract/contracts/KrishiSetu.sol:8` (`Solc 0.8.20 ParserError`); removing the duplicate line is required before executing the local Hardhat suite.
- **Frontend & IoT:** `client/` builds with Next.js 15 / TypeScript (`tsconfig.json`); `IoT/Firebase` requires Firebase credentials and Curtis RPC keys via environment configuration.

---

## License

MIT License.
