# TrustChain AI

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Solidity](https://img.shields.io/badge/Solidity-363636?logo=solidity&logoColor=white)](https://soliditylang.org/)

TrustChain AI is a Bank of Baroda hackathon project for intelligent authentication, fraud-aware transaction decisions, and tamper-evident security auditing.

The platform combines:

- A Next.js customer and analyst dashboard
- An Express and TypeScript authentication API
- A FastAPI machine-learning service
- MongoDB session and risk data
- A Solidity audit trail deployed locally with Ganache or publicly on Polygon Amoy

## Features

### Authentication and identity

- Registration and login
- JWT access and refresh tokens
- Refresh-token rotation
- TOTP authentication through Google Authenticator
- Password reset
- Session tracking and revocation
- Role-based permissions
- BCrypt password hashing
- JWT and AES-256-GCM security controls

### Device trust

- Browser and device fingerprint collection
- Continuous device reputation scoring
- Trusted, unknown, suspicious, and blocked device states
- New-device and device-mismatch detection
- Login history and failed-login tracking
- Device registration, blocking, and trust management

### Risk intelligence

- Identity, device, session, policy, and ML-based risk evaluation
- Configurable MongoDB risk policies
- High-risk event tracking
- Risk severities and enforcement decisions
- Analyst dashboards and security cases
- Customer, analyst, and administrator interfaces

### Blockchain audit trail

- Tamper-evident hashes for critical security events
- Sensitive data kept off-chain
- Authorized backend writer accounts
- Hash verification and audit lookup
- Local Hardhat and Ganache deployment
- Polygon Amoy deployment support

## Architecture

```text
apps/frontend/             Next.js dashboard
apps/ml-service/           FastAPI anomaly-detection service

src/
  modules/
    auth/                  Registration, login, JWT, TOTP, password reset
    devices/               Device fingerprints and reputation
    risk-engine/           Policy and ML risk evaluation
    blockchain-audit/      Smart-contract audit integration
    admin/                 Administrative operations
  shared/                  Middleware, security, repositories, errors
  config/                  Environment and MongoDB configuration
  bootstrap/               Demo data and startup seeding

blockchain/
  contracts/             AuditTrail Solidity contract
  scripts/               Deployment scripts
  test/                  Contract tests
  deployments/           Deployment artifacts
```

The request flow is:

```text
Next.js frontend
      │
      ▼
Express authentication and risk API
      │
      ├──── MongoDB — users, sessions, devices, policies, audit data
      ├──── FastAPI ML service — anomaly prediction
      └──── Solidity AuditTrail — security-event hashes
```

## Technology stack

| Area | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Zustand |
| Backend | Node.js, Express, TypeScript |
| Database | MongoDB, Mongoose |
| ML | Python, FastAPI, Scikit-learn |
| Blockchain | Solidity, Ethers.js, Hardhat |
| Local infrastructure | Docker Compose, Ganache |
| Security | JWT, BCrypt, TOTP, AES-256-GCM, Helmet, Zod |

## Quick start

Docker Compose provides the complete local environment:

```bash
git clone https://github.com/RohitLambole/trustchain-ai.git
cd trustchain-ai/outputs/trustchain-ai-auth-backend
docker compose up --build
```

### Running services

| Service | URL |
|---|---|
| Frontend | http://localhost:3000/login |
| Backend health | http://localhost:4000/health |
| ML health | http://localhost:8000/health |
| MongoDB | `mongodb://localhost:27017/trustchain_ai` |
| Ganache | http://localhost:8545 |

Docker automatically starts:

1. MongoDB
2. Ganache
3. The blockchain deployment service
4. The Express API
5. The FastAPI ML service
6. The Next.js frontend

The Docker environment seeds demo roles, users, trust profiles, devices, login history, and risk events automatically.

## Local development

Start the stack:

```bash
npm run dev:stack
```

Stop the stack:

```bash
npm run dev:stack:down
```

To remove persisted MongoDB and ML model data:

```bash
docker compose down -v
```

## Backend development

Run the backend separately:

```bash
cd outputs/trustchain-ai-auth-backend
npm install
cp .env.example .env
npm run dev
```

The backend requires MongoDB and, optionally, the ML and blockchain services. The example environment file includes local URLs for MongoDB, Ganache, and the ML service.

Build and start the production bundle:

```bash
npm run build
npm start
```

## Frontend development

```bash
cd outputs/trustchain-ai-auth-backend/apps/frontend
npm install
cp .env.local.example .env.local
npm run dev
```

## ML service

Run directly with Python:

```bash
cd outputs/trustchain-ai-auth-backend/apps/ml-service
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python -m app.main
```

The service trains its anomaly model at startup and exposes health and prediction endpoints.

## Blockchain development

```bash
cd outputs/trustchain-ai-auth-backend/blockchain
npm install
npm run compile
npm test
npm run deploy:ganache
```

The local contract is intended to be deployed at:

```text
0x5FbDB2315678afecb367f032d93F642f64180aa3
```

Important blockchain files:

- `blockchain/contracts/AuditTrail.sol`
- `blockchain/hardhat.config.ts`
- `blockchain/scripts/deploy.ts`
- `blockchain/README.md`

## Testing

Run backend integration tests:

```bash
cd outputs/trustchain-ai-auth-backend
npm run test:integration
```

Run the Hardhat contract suite:

```bash
cd outputs/trustchain-ai-auth-backend/blockchain
npm test
```

## Environment configuration

The backend uses values such as:

```dotenv
MONGODB_URI=mongodb://127.0.0.1:27017/trustchain_ai
JWT_ACCESS_SECRET=replace-in-production
JWT_REFRESH_SECRET=replace-in-production
ML_SERVICE_URL=http://127.0.0.1:8000
BLOCKCHAIN_RPC_URL=http://127.0.0.1:8545
AUDIT_TRAIL_CONTRACT_ADDRESS=0x5Fb...
BACKEND_WRITER_PRIVATE_KEY=replace-in-production
```

Production secrets must never use the example or Docker-local private keys.

## API overview

### Authentication

```text
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout
POST   /api/auth/totp/enroll
POST   /api/auth/totp/verify
POST   /api/auth/password-reset/request
POST   /api/auth/password-reset/confirm
```

### Risk engine

```text
POST   /api/risk/evaluate
GET    /api/risk/events
GET    /api/risk/high-risk-events
GET    /api/risk/trust-score/:userId
GET    /api/risk/dashboard
```

### Devices

```text
GET    /api/devices
GET    /api/devices/:id
POST   /api/devices/register
POST   /api/devices/trust
POST   /api/devices/block
POST   /api/devices/unblock
```

### Blockchain audit

```text
GET    /api/blockchain-audit
GET    /api/blockchain-audit/:auditId
POST   /api/blockchain-audit/verify
```

## Security notes

- Never commit `.env`, private keys, or production credentials.
- Replace all local JWT secrets before deployment.
- Use a secure backend-writer key for Polygon or another public network.
- The Ganache mnemonic and private key are for local development only.
- Store sensitive banking information off-chain.
- Configure CORS origins and TLS before exposing the application publicly.

## Deployment documentation

- [Backend local development](./outputs/trustchain-ai-auth-backend/LOCAL_DEVELOPMENT.md)
- [Backend deployment](./outputs/trustchain-ai-auth-backend/DEPLOYMENT.md)
- [Database seeding](./outputs/trustchain-ai-auth-backend/SEEDING.md)
- [Blockchain deployment](./outputs/trustchain-ai-auth-backend/blockchain/README.md)

## License

No license has been included in this repository. Add a license before distributing or using the project commercially.
