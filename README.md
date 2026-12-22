# Unified Digital Identity on Blockchain

A blockchain-based unified digital identity system with biometric security, built for Sri Lanka.

BICT (Hons) research project, University of Sri Jayewardenepura (2026).

> Research prototype. It is built to show the idea works, not for production use.

## The problem

Identity in Sri Lanka is spread across separate systems: the National Identity Card, healthcare records, banking credentials and education records. That makes administration slow, raises the risk of fraud, and leaves citizens with little control over who sees their data.

This project gives each citizen one decentralized identity (DID) on a permissioned blockchain. The citizen decides which organizations can see which fields, and every access is recorded on-chain.

## Features

- **One identity per citizen**, stored on Hyperledger Fabric, so records can't be changed silently.
- **Citizen-controlled consent.** Organizations see only the fields a citizen grants. Every grant and decline is recorded on-chain.
- **Audit log.** Each access to a citizen's identity is written to the ledger, and the citizen can see the history.
- **Biometric enrollment and verification** for face and fingerprint, with liveness checks, in a Python service.
- **Device biometric login** in the mobile app through the phone's FIDO2 platform authenticator.
- **Offline verification** with signed QR tokens, so an identity can be checked without a network connection.
- **Three web portals:** citizen, admin (registrations and biometric enrollment) and organization (verify identity, add records, view the audit log).
- **Desktop client** built with .NET and WPF (to be added to this repository).
- **Encrypted biometric templates on IPFS**, with a hash-only fallback for development.
- **Performance benchmarks** with Hyperledger Caliper at 50, 100 and 200 concurrent workers.

## Architecture

```
  Citizen app (Flutter)   Web portals (React)   Desktop client (.NET WPF)
              \                  |                  /
                    Nginx (TLS reverse proxy)
                   /                         \
  API server (Node.js, Express)       Biometric service (Python, Flask)
     |         |         |        |
  Fabric    SQL Server  MongoDB  Redis      IPFS
 (4 chaincodes, Go)
```

### Smart contracts (chaincode)

| Chaincode | What it does |
|---|---|
| identity | Create, read and revoke a citizen's identity |
| consent | Grant or decline an organization's access to specific fields |
| audit | Log every access and return a citizen's audit history |
| orgpermission | Register organizations, set the fields they may request, suspend them |

## Tech stack

| Layer | Technology |
|---|---|
| Blockchain | Hyperledger Fabric 2.5, chaincode in Go, Fabric Gateway SDK |
| Backend API | Node.js, Express, JWT, Joi, Helmet, rate limiting |
| Biometrics | Python, Flask, OpenCV, NumPy |
| Data | SQL Server, MongoDB, Redis, IPFS |
| Web | React 19, React Router |
| Mobile | Flutter, local_auth (FIDO2), flutter_secure_storage, qr_flutter |
| Desktop | .NET, WPF (to be added to this repository) |
| Infrastructure | Docker Compose, Nginx |
| Testing | Jest, Hyperledger Caliper |

## Repository structure

```
backend/      Node.js API, Fabric and IPFS services, database scripts
biometric/    Flask service for face, fingerprint, liveness and offline tokens
blockchain/   Chaincode (identity, consent, audit, orgpermission) and fabric-samples
web/          Citizen, admin and organization portals (React)
mobile/       Citizen app (Flutter)
nginx/        Reverse proxy configuration
tests/        Consent and offline-token tests, Caliper benchmarks
```

## Desktop client (.NET WPF)

A Windows desktop client for the system was built with .NET and WPF. It isn't in this repository yet and will be added soon.

## Getting started

### Prerequisites

- Docker and Docker Compose
- Node.js 18 or later
- Go (for chaincode)
- Python 3.10 or later
- Flutter 3
- Hyperledger Fabric 2.5 binaries

### 1. Clone

```bash
git clone --recurse-submodules https://github.com/MaxDoom57/digital-identity-system.git
cd digital-identity-system
```

### 2. Start the databases

```bash
cd backend
docker compose up -d
```

### 3. Start the Fabric network and deploy the chaincode

TODO: add the exact commands. Create a channel named `identitychannel` and deploy the four chaincodes in `blockchain/chaincode`.

### 4. Run the API server

Create `backend/.env` with these values:

```
PORT=3001
JWT_SECRET=
JWT_EXPIRES_IN=
MSSQL_HOST=
MSSQL_PORT=
MSSQL_DATABASE=
MSSQL_USER=
MSSQL_PASSWORD=
FABRIC_CHANNEL=identitychannel
FABRIC_MSP_ID=
FABRIC_PEER_ENDPOINT=
FABRIC_PEER_HOST_ALIAS=
FABRIC_CRYPTO_PATH=
CORS_ORIGINS=
```

Then:

```bash
npm install
node src/scripts/migrate.js
npm run dev
```

The API runs on port 3001.

### 5. Run the biometric service

```bash
cd biometric
pip install flask flask-cors opencv-python numpy
python app.py
```

The service runs on port 5001.

### 6. Run a web portal

```bash
cd web/citizen-portal   # or admin-portal, org-portal
npm install
npm start
```

### 7. Run the mobile app

```bash
cd mobile
flutter pub get
flutter run
```

## Tests

```bash
cd tests/consent && npm install && npm test
cd tests/offline-token && npm install && npm test
```

For the Caliper benchmarks, see [tests/caliper/README.md](tests/caliper/README.md).

## Screenshots

TODO: add screenshots of the citizen app, the organization portal and the admin portal.

## Research

This repository is the prototype for the honours thesis *A Blockchain-Based Unified Digital Identity System with Biometric Security: In the Sri Lankan Context*, BICT (Hons) in Computer Software Engineering, University of Sri Jayewardenepura, 2026.

Future work includes testing with real users, stronger privacy mechanisms, and integration with national identity platforms such as MOSIP.

## Author

Sandaruwan Rathnayaka

- Website: https://www.sandaruwanrathnayaka.com
- LinkedIn: https://www.linkedin.com/in/sandaruwan-rathnayaka
- GitHub: https://github.com/MaxDoom57
