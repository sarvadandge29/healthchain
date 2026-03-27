# HealthChain — Secure Healthcare IoT Data Integrity

> A blockchain-based system for securing IoT sensor data and patient medical reports using Polygon, IPFS, and AES-256-GCM encryption.

---

## Overview

HealthChain ensures the integrity and confidentiality of healthcare IoT data by combining:

- **Blockchain** — immutable on-chain storage of data hashes and metadata
- **IPFS** — decentralized off-chain storage of sensor data and encrypted reports
- **AES-256-GCM** — end-to-end encryption of patient reports before upload
- **Role-based access** — patients control who can view their data (doctors, emergency contacts)

---

## Architecture

```
ESP8266 Sensor (BPM)
        ↓  POST every 10s
FastAPI Backend
        ↓
  SHA-256 hash generated
        ↓
  JSON uploaded to IPFS (Pinata)  →  CID returned
        ↓
  CID + hash stored on Polygon Amoy via HealthChain.sol
        ↓
Next.js Frontend  ←→  MetaMask Wallet
```

---

## Tech Stack

| Layer       | Technology                              |
|-------------|------------------------------------------|
| Blockchain  | Solidity 0.8.20, Polygon Amoy (Chain 80002) |
| Development | Hardhat, Hardhat Ignition (TypeScript)  |
| Backend     | FastAPI, web3.py, Python                |
| Storage     | IPFS via Pinata                         |
| Encryption  | AES-256-GCM (cryptography library)      |
| Frontend    | Next.js 15, shadcn/ui, Tailwind CSS     |
| Wallet      | MetaMask, ethers.js                     |
| Hardware    | ESP8266, Pulse Sensor (KY-039)          |

---

## Smart Contract

**Contract:** `HealthChain.sol`  
**Network:** Polygon Amoy Testnet  
**Address:** `0x552Bb26861153A5E5A28038a67353Cb3505A66a1`

### Features

- **IoT Sensor Storage** — stores IPFS CID, SHA-256 hash, data type, uploader, timestamp
- **Tamper Detection** — `verifySensorIntegrity()` compares on-chain hash with recomputed hash
- **Patient Reports** — encrypted reports stored on IPFS, metadata on-chain
- **Doctor Access** — patient grants/revokes doctor wallet access
- **Emergency Contacts** — up to 3 contacts with same access as doctor
- **Owner Bypass** — backend wallet (owner) can always read any patient data

### Key Functions

```
storeSensorData()        — store IoT reading hash + CID
verifySensorIntegrity()  — detect tampering on-chain
uploadReport()           — store encrypted report metadata
grantDoctorAccess()      — patient grants doctor access
addEmergencyContact()    — patient adds emergency contact (max 3)
getCallerRole()          — returns owner/patient/doctor/emergency_contact/none
```

---

## Project Structure

```
healthchain/
├── contracts/
│   └── HealthChain.sol           ← single merged contract
├── ignition/
│   └── modules/
│       └── HealthChain.ts        ← ignition deploy script
├── artifacts/                    ← generated after compile
├── backend/
│   ├── main.py                   ← FastAPI routes
│   ├── blockchain.py             ← web3.py contract interaction
│   ├── ipfs.py                   ← Pinata upload/fetch
│   ├── encryption.py             ← AES-256-GCM encrypt/decrypt
│   ├── hash_utils.py             ← SHA-256 hashing
│   ├── HealthChain.json          ← contract ABI
│   ├── requirements.txt
│   └── .env
├── frontend/
│   └── src/
│       ├── app/
│       │   ├── dashboard/
│       │   ├── sensor/
│       │   ├── reports/
│       │   ├── verify/
│       │   ├── emergency-contacts/
│       │   ├── doctor-access/
│       │   ├── doctor/           ← doctor portal
│       │   └── emergency-portal/ ← emergency contact portal
│       ├── components/layout/
│       │   └── Sidebar.tsx
│       ├── lib/
│       │   ├── api.ts
│       │   └── wallet.tsx
│       └── types/
│           └── index.ts
├── hardhat.config.ts
├── package.json
└── .env                          ← hardhat .env
```

---

## Setup Guide

### Prerequisites

- Node.js v22 LTS
- Python 3.10+
- MetaMask browser extension
- Alchemy account (for Polygon Amoy RPC)
- Pinata account (for IPFS)

---

### 1. Clone and install Hardhat dependencies

```bash
git clone <repo>
cd healthchain
npm install
npm install dotenv
```

### 2. Configure Hardhat `.env`

```env
ALCHEMY_RPC=https://polygon-amoy.g.alchemy.com/v2/YOUR_KEY
PRIVATE_KEY=your_metamask_private_key
```

### 3. Compile and deploy contract

```bash
npx hardhat compile
npx hardhat ignition deploy ignition/modules/HealthChain.ts --network polygonAmoy
```

Copy the deployed address into `backend/.env`.

### 4. Copy ABI to backend

```bash
cp artifacts/contracts/HealthChain.sol/HealthChain.json backend/HealthChain.json
```

---

### 5. Backend setup

```bash
cd backend
pip install -r requirements.txt --break-system-packages
```

#### `backend/.env`

```env
ALCHEMY_RPC=https://polygon-amoy.g.alchemy.com/v2/YOUR_KEY
PRIVATE_KEY=your_metamask_private_key
HEALTHCHAIN_ADDRESS=0x552Bb26861153A5E5A28038a67353Cb3505A66a1
PINATA_API_KEY=your_pinata_api_key
PINATA_SECRET_KEY=your_pinata_secret_key
ENCRYPTION_KEY=your_32_byte_hex_key
```

Generate encryption key:
```bash
python3 -c "import os; print(os.urandom(32).hex())"
```

#### Start backend

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

#### Verify connection

```bash
curl http://localhost:8000/status
```

---

### 6. Frontend setup

```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir
npm install ethers axios
npx shadcn@latest init        # select Base → Nova
npx shadcn@latest add button card badge input label select sonner separator skeleton
npm run dev
```

#### `frontend/.env.local`

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_HEALTHCHAIN_ADDRESS=0x552Bb26861153A5E5A28038a67353Cb3505A66a1
NEXT_PUBLIC_RPC_URL=https://rpc-amoy.polygon.technology
```

---

### 7. ESP8266 setup

Install libraries in Arduino IDE:
- `ESP8266WiFi` (built-in)
- `ESP8266HTTPClient` (built-in)

Find your PC local IP:
```bash
ipconfig   # Windows
```

Update in `esp8266_pulse.ino`:
```cpp
const char* serverUrl = "http://YOUR_PC_IP:8000/esp/data";
```

Flash to ESP8266. Serial monitor will show BPM and transaction hash every 10 seconds.

---

## API Routes

### Sensor

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/sensor/upload` | Upload sensor reading |
| POST | `/sensor/verify` | Verify integrity on-chain |
| GET  | `/sensor/{id}/latest` | Get latest record |
| GET  | `/sensor/{id}/history` | Get all records |
| GET  | `/sensor/{id}/count` | Get record count |
| POST | `/esp/data` | Receive ESP8266 BPM data |
| GET  | `/esp/latest` | Get latest ESP reading |

### Patient Reports

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/patient/upload-report` | Upload encrypted report |
| GET  | `/patient/{id}/reports` | Get all reports |
| GET  | `/patient/get-report/{cid}` | Decrypt and download report |

### Access Control

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/patient/grant-doctor` | Grant doctor access |
| POST | `/patient/revoke-doctor` | Revoke doctor access |
| GET  | `/patient/{id}/check-doctor/{addr}` | Check doctor access |
| POST | `/patient/emergency-contact/add` | Add emergency contact |
| POST | `/patient/emergency-contact/remove` | Remove emergency contact |
| GET  | `/patient/{id}/emergency-contacts` | List emergency contacts |
| POST | `/patient/role` | Get caller role on-chain |

### Utility

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/health` | Health check |
| GET | `/status` | Chain + wallet status |
| GET | `/abis/healthchain` | Contract ABI |

---

## Frontend Pages

| Page | Route | Description |
|------|-------|-------------|
| Dashboard | `/dashboard` | Live status, contract info |
| Sensor Data | `/sensor` | Upload readings, view history, verify |
| Patient Reports | `/reports` | Upload + decrypt reports |
| Verify Integrity | `/verify` | Tamper detection + role check |
| Emergency Contacts | `/emergency-contacts` | Add/remove contacts |
| Doctor Access | `/doctor-access` | Grant/revoke doctor access |
| Doctor Portal | `/doctor` | Doctor views patient data |
| Emergency Portal | `/emergency-portal` | Emergency contact views data |

---

## Data Flow

### Sensor Data

```
ESP8266 → POST /esp/data
  → FastAPI generates SHA-256 hash
  → JSON uploaded to Pinata IPFS → CID returned
  → storeSensorData(sensorId, CID, hash, dataType) on Polygon
  → Receipt + tx hash returned
```

### Patient Report

```
Patient selects PDF/image → POST /patient/upload-report
  → FastAPI reads file bytes
  → SHA-256 hash of original file
  → AES-256-GCM encryption → encrypted bytes + nonce
  → Encrypted file uploaded to IPFS → CID returned
  → uploadReport(patientId, CID, hash, type, nonce) on Polygon
  → Receipt + tx hash returned
```

### Tamper Detection

```
GET sensor CID from on-chain record
  → Fetch JSON from IPFS
  → Recompute SHA-256 hash
  → verifySensorIntegrity(sensorId, index, computedHash) on Polygon
  → Contract compares hashes → emits DataVerified or TamperDetected
```

---

## Access Control

| Role | Can Read Reports | Can View Sensor Data |
|------|-----------------|----------------------|
| Owner (backend) | ✅ All patients | ✅ All |
| Patient | ✅ Own data | ✅ Own sensor |
| Doctor | ✅ Granted patients | ✅ Yes |
| Emergency Contact | ✅ Granted patients | ✅ Yes |
| None | ❌ | ❌ |

---

## Known Issues Fixed

| Issue | Fix |
|-------|-----|
| `status: 0` revert on upload | Changed `onlyPatient` to `onlyPatientOrOwner` — backend wallet (owner) can always write |
| CORS error from frontend | Added `CORSMiddleware` to FastAPI |
| Reports loading 0 | Added `{"from": account.address}` to contract `.call()` |
| Out of gas | Increased gas limit to `800000` |
| ABI mismatch after redeploy | Added `_load_abi()` helper that reads from `HealthChain.json` |

---

## License

MIT