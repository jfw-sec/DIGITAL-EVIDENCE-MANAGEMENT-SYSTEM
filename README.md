# Digital Evidence Management System (DEMS)
# Primary FUll-Stack Developer | University Group Project

A Digital Evidence Management System designed to support the secure collection, registration, storage, examination, management and presentation of digital evidence in law enforcement and corporate investigations.

The system combines a Python-based backend, Streamlit user interface, SQLite database, cryptographic hashing and blockchain technology to improve evidence integrity, accountability and chain-of-custody traceability.

---

## Table of Contents

1. [Overview](#overview)
2. [Key Features](#key-features)
3. [System Architecture](#system-architecture)
4. [Technology Stack](#technology-stack)
5. [User Roles](#user-roles)
6. [Evidence Management Workflow](#evidence-management-workflow)
7. [Blockchain Integration](#blockchain-integration)
8. [Security and Integrity](#security-and-integrity)
9. [Project Structure](#project-structure)
10. [Installation and Setup](#installation-and-setup)
11. [Running the Application](#running-the-application)
12. [Testing and Demonstration](#testing-and-demonstration)
13. [Current Limitations](#current-limitations)
14. [Future Improvements](#future-improvements)

---

## Overview

The Digital Evidence Management System (DEMS) provides a centralized platform for managing digital evidence throughout an investigation lifecycle.

Digital evidence requires careful handling because unauthorized modification, loss of files or inadequate documentation can compromise its reliability and admissibility.

DEMS addresses these challenges through:

- Centralized evidence registration and storage.
- SHA-256 cryptographic hashing for evidence integrity.
- Hash-linked chain-of-custody records.
- Role-based access control.
- Forensic examination and findings management.
- Audit logging of important system activities.
- Blockchain-backed evidence registration and selected custody events.
- Report generation and management.
- Prosecutor review and Section 106B certificate support.

The system uses SQLite for operational data storage while blockchain provides an additional layer of integrity verification and transaction traceability.

## Key Features

### 1. Evidence Management

- Register digital evidence against investigation cases.
- Assign unique evidence numbers.
- Store evidence files within the system.
- Calculate SHA-256 hashes during registration.
- Retrieve and manage registered evidence records.
- Maintain evidence metadata.

### 2. Chain of Custody

- Record evidence collection, registration, access, transfer, analysis, integrity verification and archival activities.
- Associate custody events with authenticated system users.
- Maintain chronological custody records.
- Link custody events using cryptographic hashes.
- Maintain audit records of custody-related activities.

### 3. Forensic Examination

- Support forensic examination workflows.
- Record examination activities and findings.
- Associate examination results with registered evidence.
- Maintain records for subsequent reporting and review.

### 4. Integrity Verification

- Recalculate the SHA-256 hash of stored evidence.
- Compare the calculated hash against the original registration hash.
- Verify the evidence hash against its blockchain registration.
- Identify potential evidence modification.
- Produce a verification report showing local and blockchain verification results.

### 5. Audit Logging

- Record important user activities.
- Associate audit events with users and relevant resources.
- Record action descriptions and outcomes.
- Support accountability and investigation traceability.

### 6. Report Management

- Generate forensic examination reports.
- Maintain report versions.
- Support prosecutor review.
- Generate and verify Section 106B electronic evidence certificates.

---

## System Architecture

DEMS follows a modular architecture in which the user interface, application logic, database and blockchain services have separate responsibilities.

```text
                 DEMS USER
                     |
                     v
             STREAMLIT FRONTEND
                     |
                     v
              PYTHON BACKEND
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
  Evidence       Chain of       Forensic
  Management     Custody        Examination
       |             |             |
       +-------------+-------------+
                     |
                     v
                SQLITE DATABASE
                     |
          +----------+----------+
          |                     |
          v                     v
    Audit Logging       Evidence Storage
          |
          |
          v
    BLOCKCHAIN SERVICE
          |
          v
    WEB3.PY CONNECTION
          |
          v
    SMART CONTRACT
          |
          v
    LOCAL HARDHAT NETWORK
```

The blockchain service is maintained separately in `backend/blockchain_service.py`. Other backend modules interact with blockchain functionality through this service rather than implementing Web3 operations independently.

SQLite remains the primary operational database. Blockchain is used as a complementary verification and traceability layer.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | Streamlit |
| Backend | Python |
| Database | SQLite |
| Cryptographic hashing | SHA-256 |
| Blockchain development | Solidity |
| Smart contract environment | Hardhat |
| Blockchain communication | Web3.py |
| Contract interaction | Ethereum-compatible JSON-RPC |
| Version control | Git and GitHub |

---

## User Roles

The system implements role-based access control to restrict operations according to user responsibilities.

| Role | General responsibilities |
|---|---|
| Administrator | User management and system administration |
| Investigator | Case and evidence management |
| Forensic Examiner | Evidence examination and analysis |
| Prosecutor | Review of forensic reports and supporting evidence |
| Auditor | Audit and accountability activities |

Access to individual operations is controlled through the system's permission checks.

---

## Evidence Management Workflow

The system supports the following general evidence lifecycle:

1. **Evidence collection:** Digital evidence is obtained and prepared for registration.
2. **Evidence registration:** Evidence is assigned a unique identifier and associated with an investigation case.
3. **Hash generation:** A SHA-256 hash is calculated for the registered file.
4. **Blockchain registration:** The evidence identifier and hash are submitted to the smart contract.
5. **Chain-of-custody recording:** Evidence handling and access activities are documented.
6. **Forensic examination:** Authorized examiners perform analysis and document findings.
7. **Integrity verification:** The stored file is checked against its original hash and blockchain record.
8. **Report generation:** Examination results are documented in forensic reports.
9. **Prosecutor review:** Reports and supporting records can be reviewed for court preparation.
10. **Court presentation:** Relevant reports and electronic evidence documentation can be prepared for presentation.

---

## Blockchain Integration

The system includes an Ethereum-compatible smart contract implemented in Solidity.

The integration is designed to provide an additional layer of integrity protection by recording selected evidence-related events on a blockchain.

### Smart Contract Responsibilities

The `EvidenceManagement.sol` contract supports:

- Evidence registration.
- Evidence hash verification.
- Custody transfers.
- Evidence access records.
- Forensic analysis records.
- Authorized-user management.
- Retrieval of evidence registration information and custody history.

### Blockchain Service

The Python integration is centralized in:

`backend/blockchain_service.py`

This module provides functions for:

- Establishing a connection to the blockchain network.
- Loading the deployed contract and ABI.
- Calculating evidence identifiers.
- Converting SHA-256 hashes into `bytes32`.
- Validating wallet addresses.
- Registering evidence.
- Verifying evidence hashes.
- Recording access and forensic analysis events.
- Transferring evidence custody.
- Retrieving blockchain custody history.

### Current Integration Status

| Functionality | Status |
|---|---|
| Evidence registration | Integrated and tested |
| Evidence access recording | Integrated and tested |
| Forensic analysis recording | Integrated and tested |
| Blockchain integrity verification | Integrated and tested |
| Blockchain custody transfer | Service implemented; DEMS workflow integration pending |
| User-to-wallet identity mapping | Pending |
| On-chain verification event recording | Future enhancement |
| Report hash registration | Future enhancement |

### Important Design Consideration

The system does not store evidence files directly on the blockchain.

Instead, it stores evidence identifiers, cryptographic hashes and selected transaction records. The actual evidence files remain in the application's storage system.

This avoids unnecessary blockchain storage while allowing evidence integrity to be checked against independently recorded hash values.

---

## Security and Integrity

Several mechanisms are used to improve the security and reliability of evidence records.

**SHA-256 hashing**

Each registered evidence file receives a cryptographic hash. Subsequent verification can identify changes to the file.

**Hash-linked custody records**

Each custody event contains a reference to the previous event's hash. This creates a linked record structure that makes unauthorized changes detectable through hash verification.

**Role-based access control**

Users are restricted to operations permitted by their assigned roles.

**Audit logging**

Important operations are recorded to support accountability and traceability.

**Blockchain verification**

Evidence hashes are registered on-chain and can be checked against the hashes calculated from stored files.

---

## Project Structure

The main application is organized into the following directories:

```text
D-E-M-S_prototype/
│
├── app.py
│
├── backend/
│   ├── auth.py
│   ├── database.py
│   ├── evidence.py
│   ├── custody.py
│   ├── integrity.py
│   ├── audit.py
│   └── blockchain_service.py
│
├── database/
│   ├── schema.sql
│   └── evidence.db
│
├── blockchain/
│   ├── contracts/
│   │   └── EvidenceManagement.sol
│   ├── scripts/
│   │   └── deploy.js
│   ├── artifacts/
│   └── deployment.json
│
├── storage/
│   └── [stored evidence files]
│
├── reports/
│
├── tests/
│
├── package.json
├── package-lock.json
└── hardhat.config.js
```

*Note: This represents the principal project components. Additional files and directories may exist in the repository.*

---

## Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or later.
- Node.js and npm.
- Git.
- A compatible Linux, Windows or macOS environment.

### 1. Clone the repository

```bash
git clone <YOUR_FORK_URL>
cd D-E-M-S_prototype
```

### 2. Create a Python virtual environment

```bash
python -m venv venv
```

Activate it on Linux:

```bash
source venv/bin/activate
```

### 3. Install Python dependencies

If a `requirements.txt` file is present:

```bash
pip install -r requirements.txt
```

### 4. Install blockchain dependencies

```bash
npm install
```

### 5. Start the local blockchain

In a separate terminal:

```bash
npx hardhat node
```

The local Hardhat network normally runs at:

```text
http://127.0.0.1:8545
```

### 6. Compile the smart contract

```bash
npx hardhat compile
```

### 7. Deploy the smart contract

```bash
npx hardhat run scripts/deploy.js --network localhost
```

The deployment script saves the contract address and deployment information in `blockchain/deployment.json`.

**Important:** Starting a fresh Hardhat node resets its blockchain state. The contract must be redeployed, and previously registered blockchain records will no longer exist on that new local chain.

### 8. Initialize the database

With the Python virtual environment activated:

```bash
python -c "from backend.database import initialize_database; initialize_database()"
```

---

## Running the Application

With the virtual environment activated and the Hardhat node running:

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit, normally:

```text
http://localhost:8501
```

Keep the Hardhat node running while testing blockchain-dependent functionality.

---

## Testing and Demonstration

The system supports demonstrations of evidence integrity and blockchain-backed record keeping.

Suggested demonstration sequence:

1. Log in using an authorized DEMS account.
2. Register a test evidence file.
3. Confirm successful evidence registration.
4. Check that the blockchain registration status is `CONFIRMED`.
5. Record an evidence access event.
6. Record a forensic analysis event.
7. Open the integrity verification module and verify the evidence.
8. Use the administrator-only Demo / Testing Tools page to simulate file tampering.
9. Run integrity verification again and observe the compromised result.
10. Restore the original test evidence.
11. Verify the evidence again and confirm that integrity is restored.

The Demo / Testing Tools page is intended for controlled demonstrations using designated test evidence. It should not be used to modify actual investigation evidence.

---

## Current Limitations

- The current blockchain development environment uses a local Hardhat network rather than a public or production blockchain.
- The current development transaction flow uses unlocked Hardhat development accounts.
- Blockchain transactions are not yet securely mapped to individual authenticated DEMS users.
- Custody transfer functionality exists in the blockchain service but still requires integration with the application's custody workflow.
- Some custody actions are recorded in SQLite but are not yet represented by the smart contract.
- Blockchain state is lost when the local Hardhat node is restarted without persistent state.
- Production deployment requires secure wallet management, transaction signing, access-control review and appropriate network configuration.

The current blockchain implementation is a development and demonstration integration, not a production-ready deployment.

---

## Future Improvements

Potential improvements include:

- Secure mapping of DEMS user identities to blockchain wallets.
- Integration of blockchain custody transfers into the application.
- On-chain recording of integrity verification events.
- Registration of finalized forensic report hashes.
- Deployment to a persistent blockchain network.
- Automated integration and security testing.
- Improved transaction monitoring and failure recovery.
- Stronger key management and transaction authorization.

---

## Project Purpose

DEMS demonstrates how digital evidence management, forensic workflows, cryptographic integrity verification and blockchain technology can be combined to support more accountable and traceable digital investigations.

The system is intended as an academic and technical demonstration of the application of software engineering, digital forensics, database management and blockchain technology to evidence management.
