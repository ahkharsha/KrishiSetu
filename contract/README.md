# KrishiSetu Smart Contracts

Solidity `0.8.20` smart contract (`contracts/KrishiSetu.sol`), Hardhat configuration (`hardhat.config.js`), deployment/seeding scripts (`scripts/`), and Mocha/Chai test suite (`test/KrishiSetuTests.js`) for the KrishiSetu agricultural provenance and DAO platform.

## Contract Details

- **Contract:** `KrishiSetu` (`Ownable`)
- **Target Network:** Curtis Testnet (`https://curtis.rpc.caldera.xyz/http`, `chainId: 33111`)
- **Compiler:** Solidity `0.8.20` with optimizer (`runs: 200`) and `viaIR: true`

## Local Setup & Testing

```bash
cd contract
npm install
npx hardhat test
```

> **Note:** Unmodified `contracts/KrishiSetu.sol` currently contains a duplicate `contract KrishiSetu is Ownable {` declaration on line 8 (`ParserError` during `solc 0.8.20` compilation); remove the duplicate line before running `npx hardhat compile` or `npx hardhat test`.
