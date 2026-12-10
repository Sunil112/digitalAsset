<!-- ===================== HEADER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366F1,50:0EA5E9,100:10B981&height=220&section=header&text=Digital%20Asset&fontSize=64&fontColor=ffffff&fontAlignY=38&desc=Tokenized%20Deposits%20Platform&descAlignY=60&descSize=22&animation=fadeIn" alt="Digital Asset banner" />
</p>

<p align="center">
  <a href="#-overview">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=0EA5E9&center=true&vCenter=true&width=720&lines=%F0%9F%AA%99+Mint+%E2%80%A2+%F0%9F%94%A5+Burn+%E2%80%A2+%F0%9F%94%84+Swap;Ledger-enforced+controls+with+DAML;Built+on+NestJS+11+%2B+TypeScript" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/NestJS_11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/DAML_SDK_2.10.4-1E3A8A?style=for-the-badge&logo=blockchaindotcom&logoColor=white" />
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Prototype-F59E0B?style=for-the-badge" />
</p>

<p align="center">
  <a href="#-overview"><img src="https://img.shields.io/badge/📖_Overview-6366F1?style=flat-square" /></a>
  <a href="#-capabilities"><img src="https://img.shields.io/badge/✨_Capabilities-8B5CF6?style=flat-square" /></a>
  <a href="#%EF%B8%8F-high-level-design"><img src="https://img.shields.io/badge/🏗️_Architecture-0EA5E9?style=flat-square" /></a>
  <a href="#-end-to-end-flow"><img src="https://img.shields.io/badge/🔁_Flow-14B8A6?style=flat-square" /></a>
  <a href="#-requirements-and-setup"><img src="https://img.shields.io/badge/🚀_Setup-10B981?style=flat-square" /></a>
  <a href="#%EF%B8%8F-configuration"><img src="https://img.shields.io/badge/⚙️_Config-F59E0B?style=flat-square" /></a>
  <a href="#-rest-api"><img src="https://img.shields.io/badge/🌐_REST_API-EF4444?style=flat-square" /></a>
  <a href="#-daml-model"><img src="https://img.shields.io/badge/📜_DAML_Model-1E3A8A?style=flat-square" /></a>
  <a href="#-tests"><img src="https://img.shields.io/badge/🧪_Tests-EC4899?style=flat-square" /></a>
</p>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 📖 Overview

This project is a prototype foundation for managing **tokenized deposits**: digital tokens intended to represent deposit value issued and administered by a financial institution. It models the on-ledger asset and the operational controls around it, including participant registration, issuer and holder permissions, mint requests for issuance, burn requests for redemption, and controlled asset swaps. **DAML contracts** provide ledger-side authorization and state checks, while the **REST API** exposes these workflows to client applications.

> [!WARNING]
> The current codebase implements token and workflow management, **not** a complete banking or payment system. It does not connect to deposit accounts or payment rails, verify that tokens are backed by off-ledger funds, or perform bank-ledger reconciliation. Those integrations and controls would need to be added before using the system for real deposits or production financial operations.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🧰 Technology

<table align="center">
  <tr>
    <td align="center" width="200">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="56" /><br/>
      <b>Node.js</b>
    </td>
    <td align="center" width="200">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="56" /><br/>
      <b>TypeScript</b>
    </td>
    <td align="center" width="200">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nestjs/nestjs-original.svg" width="56" /><br/>
      <b>NestJS 11</b>
    </td>
    <td align="center" width="200">
      <img src="https://img.shields.io/badge/DAML-1E3A8A?style=for-the-badge" height="56" /><br/>
      <b>DAML SDK 2.10.4</b>
    </td>
    <td align="center" width="200">
      <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jest/jest-plain.svg" width="56" /><br/>
      <b>Jest</b>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>Runtime</sub></td>
    <td align="center"><sub>Language</sub></td>
    <td align="center"><sub>REST framework</sub></td>
    <td align="center"><sub>Ledger contracts</sub></td>
    <td align="center"><sub>Unit &amp; e2e tests</sub></td>
  </tr>
</table>

<p align="center">🗂️ JSON files in <code>data/</code> are used for local application state.</p>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## ✨ Capabilities

<table>
  <tr>
    <td width="50%">
      <img src="https://img.shields.io/badge/👥_Parties-6366F1?style=for-the-badge" /><br/>
      Register and activate/deactivate participant parties
    </td>
    <td width="50%">
      <img src="https://img.shields.io/badge/🤝_Relationships-8B5CF6?style=for-the-badge" /><br/>
      Maintain party relationships and asset issuer/holder whitelists
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://img.shields.io/badge/🪙_Assets-0EA5E9?style=for-the-badge" /><br/>
      Create and enable/disable assets
    </td>
    <td>
      <img src="https://img.shields.io/badge/🟢_Mint_&_🔥_Burn-10B981?style=for-the-badge" /><br/>
      Submit, approve, and cancel mint and burn requests
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://img.shields.io/badge/🔄_Swaps-F59E0B?style=for-the-badge" /><br/>
      Propose, accept, lock, settle, cancel, or abort swaps
    </td>
    <td>
      <img src="https://img.shields.io/badge/🧾_Customers-EC4899?style=for-the-badge" /><br/>
      Create in-memory customer records
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="https://img.shields.io/badge/🔗_DAML_Sync_Tracking-1E3A8A?style=for-the-badge" /><br/>
      Track DAML sync status and contract IDs alongside locally persisted domain records where applicable
    </td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🏗️ High-Level Design

```mermaid
flowchart LR
    Client([🧑‍💻 API Client]) --> API[🚀 NestJS REST API]

    subgraph App[🏦 Digital Asset Service]
        API --> Parties[👥 Parties]
        API --> Relationships[🤝 Relationships]
        API --> Assets[🪙 Assets]
        API --> Mint[🟢 Mint]
        API --> Burn[🔥 Burn]
        API --> Swap[🔄 Swap]
        API --> Customers[🧾 Customers]

        Parties --> DamlService[🔗 Daml Ledger Service]
        Relationships --> DamlService
        Assets --> DamlService
        Mint --> DamlService
        Burn --> DamlService
        Swap --> DamlService

        Parties --> JsonData[(🗂️ Local JSON data)]
        Relationships --> JsonData
        Assets --> JsonData
        Mint --> JsonData
        Burn --> JsonData
        Swap --> JsonData
        Customers --> Memory[(🧠 Process memory)]
    end

    DamlService --> JsonAPI[🌐 DAML JSON API]
    JsonAPI --> Ledger[(📒 DAML Ledger)]

    classDef client fill:#6366F1,stroke:#312E81,color:#fff,stroke-width:2px
    classDef api fill:#E0234E,stroke:#7F1D1D,color:#fff,stroke-width:2px
    classDef parties fill:#6366F1,stroke:#312E81,color:#fff
    classDef rel fill:#8B5CF6,stroke:#4C1D95,color:#fff
    classDef assets fill:#0EA5E9,stroke:#075985,color:#fff
    classDef mint fill:#10B981,stroke:#064E3B,color:#fff
    classDef burn fill:#EF4444,stroke:#7F1D1D,color:#fff
    classDef swap fill:#F59E0B,stroke:#78350F,color:#fff
    classDef cust fill:#EC4899,stroke:#831843,color:#fff
    classDef daml fill:#1E3A8A,stroke:#0F172A,color:#fff,stroke-width:2px
    classDef store fill:#FDE68A,stroke:#B45309,color:#78350F
    classDef ledger fill:#059669,stroke:#064E3B,color:#fff,stroke-width:3px

    class Client client
    class API api
    class Parties parties
    class Relationships rel
    class Assets assets
    class Mint mint
    class Burn burn
    class Swap swap
    class Customers cust
    class DamlService,JsonAPI daml
    class JsonData,Memory store
    class Ledger ledger
    style App fill:#F8FAFC,stroke:#6366F1,stroke-width:2px,stroke-dasharray:6 4
```

### 🔁 Request and data flow

| | Step |
| :---: | --- |
| ![1](https://img.shields.io/badge/1-6366F1?style=for-the-badge) | A client sends an HTTP request to a NestJS controller. |
| ![2](https://img.shields.io/badge/2-0EA5E9?style=for-the-badge) | The feature module's service applies the domain operation, then stores supported records in a JSON file under `data/`. DTOs carry `class-validator` decorators, but no `ValidationPipe` is registered, so request bodies are not validated at runtime. |
| ![3](https://img.shields.io/badge/3-10B981?style=for-the-badge) | When DAML integration is enabled, the service calls `DamlService`, which communicates with the configured DAML JSON API and records relevant contract IDs or sync status. |
| ![4](https://img.shields.io/badge/4-F59E0B?style=for-the-badge) | DAML contracts enforce ledger-side rules such as asset enablement, permissions, pause state, and swap lock/settlement conditions. |

> [!NOTE]
> The JSON files are application-side persistence and are not a substitute for ledger state. Customers currently exist only in process memory. This storage model is intended for a development/prototype environment, not concurrent or horizontally scaled production deployments.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🔁 End-to-End Flow

The example below uses `BankAdmin` (asset admin, also `DAML_ADMIN_PARTY`), `IssuerBank` (issuer), `Sachin` and `Virat` (holders), and `Dhoni` (swap escrow).

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {
  'actorBkg': '#6366F1', 'actorBorder': '#312E81', 'actorTextColor': '#FFFFFF', 'actorLineColor': '#94A3B8',
  'signalColor': '#0F172A', 'signalTextColor': '#0F172A',
  'noteBkgColor': '#FDE68A', 'noteBorderColor': '#B45309', 'noteTextColor': '#78350F',
  'labelBoxBkgColor': '#0EA5E9', 'labelTextColor': '#FFFFFF',
  'sequenceNumberColor': '#FFFFFF', 'activationBkgColor': '#A7F3D0'
}}}%%
sequenceDiagram
    autonumber
    box rgb(224, 231, 255) 🏛️ Bank
        actor Admin as 👑 BankAdmin
        actor Issuer as 🏦 IssuerBank
    end
    box rgb(254, 243, 199) 🏏 Participants
        actor Sachin as 🏏 Sachin
        actor Virat as 🏏 Virat
        actor Dhoni as 🧤 Dhoni (Escrow)
    end
    box rgb(209, 250, 229) ⚙️ Platform
        participant API as 🚀 REST API
        participant L as 📒 DAML Ledger
    end

    rect rgb(199, 210, 254)
    Note over Admin,L: 🧱 SETUP — must complete before minting
    Admin->>API: POST /parties/parties (each party)
    API->>L: allocate party, create Participant, add as PauseSwitch viewer
    Admin->>API: POST /assets, POST /assets/enable
    API->>L: create AssetDirectory, EnableAsset
    Admin->>API: POST /relationships (ISSUER / HOLDER)
    API->>L: AllowIssuer / AllowHolder, add as AssetDirectory viewer
    end

    rect rgb(167, 243, 208)
    Note over Issuer,L: 🟢 MINT
    Issuer->>API: POST /mint
    API->>L: create MintRequest, SubmitMint
    Admin->>API: POST /mint/approve
    API-->>L: ApproveMint → Holding (holdingContractId)
    end

    rect rgb(254, 202, 202)
    Note over Sachin,L: 🔥 BURN
    Sachin->>API: POST /burn (holdingContractId)
    API->>L: create BurnRequest, SubmitBurn
    Admin->>API: POST /burn/approve
    API-->>L: ApproveBurn → reduced Holding (resultingHoldingContractId)
    end

    rect rgb(253, 230, 138)
    Note over Sachin,L: 🔄 SWAP
    Sachin->>API: POST /swap (legA/legB holding IDs)
    API->>L: create SwapRequest, Propose
    Virat->>API: POST /swap/accept
    API->>L: Accept → SwapEscrow
    Sachin->>API: POST /swap/lock-leg-a
    API->>L: LockLegA (Holding → Lock)
    Virat->>API: POST /swap/lock-leg-b
    API->>L: LockLegB (Holding → Lock)
    Dhoni->>API: POST /swap/settle
    API-->>L: SettleAtomic → Holdings delivered to counterparties
    end
```

### 🧭 Steps and request bodies

| # | Step | Call | Body |
| :---: | --- | --- | --- |
| 1 | Register parties (including the escrow party) | `POST /parties/parties` | `{ "partyId": "Sachin", "organizationName": "Sachin Org", "partyType": "CUSTOMER" }` |
| 2 | Create and enable each asset | `POST /assets`, `POST /assets/enable` | `{ "adminPartyId": "BankAdmin", "assetId": "USD-TD" }` |
| 3 | Whitelist issuers and holders | `POST /relationships` | `{ "fromPartyId": "BankAdmin", "toPartyId": "Sachin", "relationshipType": "HOLDER", "assetId": "USD-TD" }` |
| 4 | Submit mint (issuer) | `POST /mint` | `{ "adminPartyId": "BankAdmin", "assetId": "USD-TD", "issuerPartyId": "IssuerBank", "targetOwnerPartyId": "Sachin", "qty": 1000 }` |
| 5 | Approve mint (admin) | `POST /mint/approve` | `{ "adminPartyId": "BankAdmin", "issuerPartyId": "IssuerBank", "mintRequestId": "<id>" }` |
| 6 | Submit burn (holder) | `POST /burn` | `{ "adminPartyId": "BankAdmin", "assetId": "USD-TD", "requestedByPartyId": "Sachin", "holdingContractId": "<holding>", "qty": 100 }` |
| 7 | Approve burn (admin) | `POST /burn/approve` | `{ "adminPartyId": "BankAdmin", "burnRequestId": "<id>" }` |
| 8 | Propose swap (party A) | `POST /swap` | `{ "swapId": "SWAP-1", "partyAId": "Sachin", "partyBId": "Virat", "escrowPartyId": "Dhoni", "pauseOwnerPartyId": "BankAdmin", "legAHoldingContractId": "<holding>", "legAQty": 200, "legAAdminPartyId": "BankAdmin", "legBHoldingContractId": "<holding>", "legBQty": 100, "legBAdminPartyId": "BankAdmin" }` |
| 9 | Accept swap (party B + escrow) | `POST /swap/accept` | `{ "swapRequestId": "<id>", "partyBId": "Virat", "escrowPartyId": "Dhoni" }` |
| 10 | Lock leg A / leg B (either order) | `POST /swap/lock-leg-a`, `POST /swap/lock-leg-b` | `{ "swapRequestId": "<id>", "partyAId": "Sachin", "escrowPartyId": "Dhoni", "legAAdminPartyId": "BankAdmin" }` (use `partyBId` / `legBAdminPartyId` for leg B) |
| 11 | Settle (escrow + leg admins) | `POST /swap/settle` | `{ "swapRequestId": "<id>", "escrowPartyId": "Dhoni", "legAAdminPartyId": "BankAdmin", "legBAdminPartyId": "BankAdmin" }` |

Alternative endings: `POST /mint/cancel` (`issuerPartyId`, `mintRequestId`) and `POST /burn/cancel` (`requestedByPartyId`, `burnRequestId`) while `PENDING`; `POST /swap/cancel` (`swapRequestId`, `partyAId`) while `PROPOSED`; `POST /swap/abort` (same body as settle) after acceptance to return any locked holdings to their owners.

### 🔗 Contract ID handoff

| Produced by | Field | Used as |
| --- | --- | --- |
| `POST /mint/approve` | `holdingContractId` | `holdingContractId` in `POST /burn`, or `legA/BHoldingContractId` in `POST /swap` |
| `POST /burn/approve` | `resultingHoldingContractId` | The holder's remaining balance; use it for later burns or swaps |
| `POST /mint`, `POST /burn`, `POST /swap` | `id` | `mintRequestId`, `burnRequestId`, `swapRequestId` in follow-up actions |

Holdings consumed by burn approval or swap locking are archived on the ledger; always use the latest holding contract ID.

### 🚦 Status lifecycles

```mermaid
stateDiagram-v2
    direction LR
    state "Mint / Burn" as MB {
        [*] --> PENDING
        PENDING --> APPROVED: approve
        PENDING --> CANCELLED: cancel
    }
    state "Swap" as SW {
        state "CANCELLED" as CANCELLED_S
        [*] --> PROPOSED
        PROPOSED --> CANCELLED_S: cancel
        PROPOSED --> ACCEPTED: accept
        ACCEPTED --> LEG_A_LOCKED: lock-leg-a
        ACCEPTED --> LEG_B_LOCKED: lock-leg-b
        LEG_A_LOCKED --> READY_TO_SETTLE: lock-leg-b
        LEG_B_LOCKED --> READY_TO_SETTLE: lock-leg-a
        READY_TO_SETTLE --> SETTLED: settle
        ACCEPTED --> ABORTED: abort
        LEG_A_LOCKED --> ABORTED: abort
        LEG_B_LOCKED --> ABORTED: abort
        READY_TO_SETTLE --> ABORTED: abort
    }

    classDef pending fill:#FDE68A,stroke:#B45309,color:#78350F,font-weight:bold
    classDef progress fill:#BAE6FD,stroke:#0369A1,color:#0C4A6E,font-weight:bold
    classDef success fill:#10B981,stroke:#064E3B,color:#FFFFFF,font-weight:bold
    classDef stopped fill:#EF4444,stroke:#7F1D1D,color:#FFFFFF,font-weight:bold

    class PENDING,PROPOSED pending
    class ACCEPTED,LEG_A_LOCKED,LEG_B_LOCKED,READY_TO_SETTLE progress
    class APPROVED,SETTLED success
    class CANCELLED,CANCELLED_S,ABORTED stopped
```

Parties are created `ACTIVE` and toggle between `ACTIVE` and `DEACTIVATED`. Assets are created `DISABLED` and toggle between `DISABLED` and `ENABLED`.

### ⚠️ Flow rules

> [!IMPORTANT]
> **Complete setup before minting.** Registering a party makes it a viewer of the admin's `PauseSwitch`, and whitelisting makes it a viewer of the `AssetDirectory`; without this, the party's own mint, burn, and swap choices fail with `DAML_AUTHORIZATION_ERROR`. These updates replace the directory, permission, and pause-switch contracts, and existing holdings keep referencing the contract IDs they were created with — so registering or whitelisting parties, or enabling/disabling an asset, after holdings exist can make those holdings unusable for burns and swaps.

> [!WARNING]
> **Ledger rejections are returned with a 2xx status.** Create calls return `201` and action calls return `200` even when the ledger rejects the command. Always check `metadata.damlSyncStatus` (or `damlSyncStatus` for whitelist calls): `SYNCED` means the ledger accepted it, `SKIPPED` means DAML integration is disabled, and `LOCAL_ONLY` / `SYNC_FAILED` mean it was rejected — the reason is in `damlSyncError` (for example `NOT_ALLOWED_ISSUER`, `INVALID_BURN_QTY`, `ASSET_DISABLED`). A failed action leaves the record in its previous status.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 📁 Project Layout

```text
📦 digitalAsset
├── 📂 src/
│   ├── 🪙 assets/          Asset registration and enable/disable API
│   ├── 🔥 burn/            Burn request workflow
│   ├── 🧾 customers/       Basic in-memory customer endpoint
│   ├── 🔗 daml/            DAML JSON API integration service
│   ├── 🟢 mint/            Mint request workflow
│   ├── 👥 parties/         Participant party management
│   ├── 🤝 relationships/   Relationships and asset whitelisting
│   └── 🔄 swap/            Swap request and settlement workflow
├── 📜 daml/
│   ├── Asset/              Asset, holding, mint, and burn contracts
│   ├── Common/             Registry and governance contracts
│   └── Flow/               Swap request, escrow, and settlement contracts
├── 🗂️ data/                Local JSON persistence files
└── 🧪 test/                E2E smoke test
```

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🚀 Requirements and Setup

<p>
  <img src="https://img.shields.io/badge/required-Node.js_+_npm-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/optional-DAML_SDK_2.10.4-1E3A8A?style=flat-square" />
  <img src="https://img.shields.io/badge/optional-DAML_JSON_API-0EA5E9?style=flat-square" />
</p>

- 📜 DAML SDK 2.10.4 is needed **only** to build or run the DAML contracts.
- 🌐 A running DAML JSON API is needed **only** for ledger synchronization.

**① Install and run in watch mode**

```bash
npm install
npm run start:dev
```

> 🔌 The API listens on port `3000` by default. Set `PORT` to use another port.

**② Build and run the compiled API**

```bash
npm run build
npm run start:prod
```

**③ Build the DAML package** (from the `daml/` directory)

```bash
cd daml
daml build
```

> [!TIP]
> The DAML ledger and JSON API are separate services; configure and start them using your DAML environment's deployment setup.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## ⚙️ Configuration

DAML integration is disabled unless `DAML_ENABLED=true` **and** `DAML_JSON_API_URL` is set. Without it, the API uses its local persistence paths and DAML sync is skipped where supported.

| Variable | Purpose | Default / requirement |
| --- | --- | --- |
| 🔌 `PORT` | HTTP listen port | ![3000](https://img.shields.io/badge/default-3000-10B981?style=flat-square) |
| 🟢 `DAML_ENABLED` | Enable ledger synchronization | ![true](https://img.shields.io/badge/must_be-true-EF4444?style=flat-square) |
| 🌐 `DAML_JSON_API_URL` | Base URL for DAML JSON API | ![required](https://img.shields.io/badge/required-when_enabled-EF4444?style=flat-square) e.g. `http://localhost:7575` |
| 👑 `DAML_ADMIN_PARTY` | Admin party used for participant synchronization and related operations | ![required](https://img.shields.io/badge/required-for_admin_ops-F59E0B?style=flat-square) |
| 🔑 `DAML_JSON_API_TOKEN` | Static bearer token for DAML JSON API requests that are not party-scoped (party lookup/allocation, package discovery) | ![optional](https://img.shields.io/badge/optional-64748B?style=flat-square) when `DAML_JWT_SECRET` is set; otherwise an admin token is required |
| 🔐 `DAML_JWT_SECRET` | Secret used to generate short-lived party-scoped JWTs, and an admin JWT when `DAML_JSON_API_TOKEN` is unset | ![optional](https://img.shields.io/badge/optional-64748B?style=flat-square) depends on ledger auth setup |
| 🏷️ `DAML_LEDGER_ID` | Ledger ID in generated JWT claims | ![sandbox](https://img.shields.io/badge/default-sandbox-10B981?style=flat-square) |
| 🏷️ `DAML_APPLICATION_ID` | Application ID in generated JWT claims | ![digitalAsset](https://img.shields.io/badge/default-digitalAsset-10B981?style=flat-square) |
| ⏱️ `DAML_REQUEST_TIMEOUT_MS` | DAML request timeout in milliseconds | ![5000](https://img.shields.io/badge/default-5000-10B981?style=flat-square) when unset or not a valid number |
| 📦 `DAML_PACKAGE_ID` | DAML package ID override | ![optional](https://img.shields.io/badge/optional-64748B?style=flat-square) |
| 🧩 `DAML_PARTICIPANT`, `DAML_KYC_APPLICATION`, `DAML_ASSET_DIRECTORY`, `DAML_ASSET_PERMISSION`, `DAML_ADMIN_ROLE`, `DAML_PAUSE_SWITCH`, `DAML_MINT_REQUEST`, `DAML_BURN_REQUEST`, `DAML_SWAP_REQUEST`, `DAML_SWAP_ESCROW` | Override DAML template identifiers | Defaults are defined in `src/daml/daml-ledger.service.ts` |

> [!CAUTION]
> Set these in the process environment or a local `.env` file. **Do not commit secrets or live ledger credentials.**

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🌐 REST API

All routes are relative to the API origin (for example, `http://localhost:3000`). Request and response fields are defined by the DTOs and types in each feature folder.

<p>
  <img src="https://img.shields.io/badge/GET-61AFFE?style=flat-square" /> read &nbsp;
  <img src="https://img.shields.io/badge/POST-49CC90?style=flat-square" /> create / action &nbsp;
  <img src="https://img.shields.io/badge/DELETE-F93E3E?style=flat-square" /> revoke
</p>

<details open>
<summary><img src="https://img.shields.io/badge/👥_Parties-6366F1?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/parties/parties` | Create party |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/parties/parties` | List parties |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/parties/parties/:id` | Get party |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/parties/parties/activate` | Activate party |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/parties/parties/deactivate` | Deactivate party |

> **Route note:** Party controller methods currently include a second `parties` path segment beneath the `/parties` controller prefix, so the routes above intentionally show `/parties/parties...` as implemented.

</details>

<details open>
<summary><img src="https://img.shields.io/badge/🤝_Relationships-8B5CF6?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/relationships` | Create relationship |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/relationships` | List relationships |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/relationships/whitelist` | Add issuer/holder permission |
| ![DELETE](https://img.shields.io/badge/DELETE-F93E3E?style=flat-square) | `/relationships/whitelist` | Revoke issuer/holder permission |

</details>

<details open>
<summary><img src="https://img.shields.io/badge/🪙_Assets-0EA5E9?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/assets` | Create asset |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/assets` | List assets |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/assets/enable` | Enable asset |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/assets/disable` | Disable asset |

</details>

<details open>
<summary><img src="https://img.shields.io/badge/🟢_Mint-10B981?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/mint` | Create mint request |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/mint` | List requests; optional `adminPartyId` and `assetId` query filters |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/mint/approve` | Approve mint request |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/mint/cancel` | Cancel mint request |

</details>

<details open>
<summary><img src="https://img.shields.io/badge/🔥_Burn-EF4444?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/burn` | Create burn request |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/burn` | List requests; optional `adminPartyId` and `assetId` query filters |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/burn/approve` | Approve burn request |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/burn/cancel` | Cancel burn request |

</details>

<details open>
<summary><img src="https://img.shields.io/badge/🔄_Swap-F59E0B?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap` | Create swap request |
| ![GET](https://img.shields.io/badge/GET-61AFFE?style=flat-square) | `/swap` | List swap requests |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap/accept` | Accept swap request |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap/cancel` | Cancel swap request |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap/lock-leg-a` | Lock swap leg A |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap/lock-leg-b` | Lock swap leg B |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap/settle` | Settle both legs atomically |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/swap/abort` | Abort swap and return locks |

</details>

<details open>
<summary><img src="https://img.shields.io/badge/🧾_Customers-EC4899?style=for-the-badge" /></summary>

| Method | Route | Operation |
| --- | --- | --- |
| ![POST](https://img.shields.io/badge/POST-49CC90?style=flat-square) | `/customers` | Create in-memory customer |

</details>

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 📜 DAML Model

<table>
  <tr>
    <td align="center" width="25%">
      <img src="https://img.shields.io/badge/🗃️_Common.Registry-6366F1?style=for-the-badge" /><br/><br/>
      Participant, asset directory, and asset permission contracts
    </td>
    <td align="center" width="25%">
      <img src="https://img.shields.io/badge/🛡️_Common.Governance-8B5CF6?style=for-the-badge" /><br/><br/>
      Admin-role and pause-switch contracts
    </td>
    <td align="center" width="25%">
      <img src="https://img.shields.io/badge/🪙_Asset.Standard-0EA5E9?style=for-the-badge" /><br/><br/>
      Assets, holdings, transfers, mint requests, burn requests, and swap locks
    </td>
    <td align="center" width="25%">
      <img src="https://img.shields.io/badge/🔄_Flow.Swap-F59E0B?style=for-the-badge" /><br/><br/>
      Swap proposals, escrow, leg locking, atomic settlement, and abort flows
    </td>
  </tr>
</table>

The DAML contracts are the ledger-side source of truth for ledger operations and enforce authorization and state invariants. The REST layer provides orchestration and local request tracking.

> [!NOTE]
> Some contract features have no REST endpoint yet: pause/resume (`PauseSwitch.PauseAll` / `ResumeAll`), admin role management (`AdminRole`), holding `Transfer` / `Split` / `Merge`, and swap `Expire`. `DAML_KYC_APPLICATION` is reserved; no KYC template exists in the DAML package.

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" width="100%" />

## 🧪 Tests

<p>
  <img src="https://img.shields.io/badge/🧩_Unit-npm_test-C21325?style=for-the-badge" />
  <img src="https://img.shields.io/badge/🔗_E2E-npm_run_test:e2e-8B5CF6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/📊_Coverage-npm_run_test:cov-10B981?style=for-the-badge" />
</p>

```bash
npm test          # 🧩 unit tests
npm run test:e2e  # 🔗 e2e smoke test (boots the app and checks GET /)
npm run test:cov  # 📊 coverage report
```

> [!NOTE]
> The e2e suite does not exercise the DAML flow. Validating mint, burn, and swap end to end requires a running DAML sandbox and JSON API (see [End-to-End Flow](#-end-to-end-flow)).

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:10B981,50:0EA5E9,100:6366F1&height=120&section=footer&text=Built%20with%20NestJS%20%2B%20DAML&fontSize=22&fontColor=ffffff&fontAlignY=70" alt="Footer" />
</p>
