# Confidential Client Filter — Zama FHEVM dApp

> Privacy-preserving client screening: **isCorporate AND turnover ≥ threshold**, computed fully on encrypted data.
>
> Users submit an encrypted client profile, the contract evaluates the filter homomorphically, and only an encrypted 0/1 result is stored on-chain.

![Built with FHEVM](https://img.shields.io/badge/Built%20with-Zama%20FHEVM-34ffe4?logo=ethereum\&logoColor=white)
![Network](https://img.shields.io/badge/Network-Sepolia-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

**Confidential Client Filter** is a reference dApp on **Zama FHEVM** that demonstrates how to:

* accept a **fully encrypted client profile** on-chain;
* compute a **business rule** of the form `isCorporate AND turnover ≥ threshold` **without ever seeing plaintext**;
* store only an **encrypted euint8 flag** (`1` = passes filter, `0` = rejected);
* optionally make the filter result **publicly decryptable** if the client chooses.

Typical use cases:

* confidential B2B lead qualification;
* private on-chain KYC-like filters (without storing raw data);
* onboarding flows where only the fact of passing a threshold is visible on-chain.

This repo contains:

* `ConfidentialClientFilter.sol` — FHEVM smart contract (Solidity);
* a single-page web app — simple, glassmorphism-style UI that drives the Relayer SDK + ethers v6.

---

## How It Works

### Encrypted client profile

Each client profile is stored as:

```solidity
struct EncClient {
    address owner;      // who submitted this profile
    ebool   isCorporate; // encrypted boolean
    euint64 turnover;    // encrypted turnover (arbitrary units)
    bool    exists;
}

uint256 public nextClientId;
mapping(uint256 => EncClient) private clients;
```

* `owner` — the EOA that submitted the encrypted profile.
* `isCorporate` — encrypted boolean (`true` for corporate clients).
* `turnover` — encrypted `uint64` representing turnover in agreed-on units.
* `nextClientId` is auto-incremented; the contract uses 1-based client IDs.

### Filter result

The result of the filter is stored as an **encrypted uint8** (`euint8`):

```solidity
mapping(uint256 => euint8) private clientFilterResult; // 0/1 encrypted
mapping(uint256 => bool) private clientFilterExists;
```

* `clientFilterResult[clientId]` is `1` if the client passes the filter, `0` otherwise (both encrypted).
* `clientFilterExists[clientId]` indicates that a result has been computed.

### Submitting a client profile

The user encrypts their profile fields in the browser using the **Relayer SDK**:

* `isCorporate : bool` → encrypted as `ebool` (via `addBool`).
* `turnover : uint64` → encrypted as `euint64` (via `add64`).

Contract entry point:

```solidity
function submitClient(
    externalEbool encIsCorporate,
    externalEuint64 encTurnover,
    bytes calldata attestation
) external returns (uint256 clientId) {
    ebool isCorp = FHE.fromExternal(encIsCorporate, attestation);
    euint64 to   = FHE.fromExternal(encTurnover, attestation);

    clientId = nextClientId++;
    EncClient storage C = clients[clientId];
    C.owner       = msg.sender;
    C.isCorporate = isCorp;
    C.turnover    = to;
    C.exists      = true;

    // Give ACL to client & contract
    FHE.allow(C.isCorporate, msg.sender);
    FHE.allow(C.turnover, msg.sender);

    FHE.allowThis(C.isCorporate);
    FHE.allowThis(C.turnover);

    emit ClientSubmitted(clientId, msg.sender);
}
```

Key points:

* `FHE.fromExternal(...)` imports the ciphertext from the Relayer/Gateway, verifying the **attestation**.
* The contract never sees plaintext — it only manipulates `ebool`/`euint64` values.
* Access control is set so that:

  * the **client** (`msg.sender`) can later decrypt their own values via the Relayer;
  * the **contract** can reuse the encrypted fields for subsequent computations.

### Computing the confidential filter

The core business rule is:

> pass if (isCorporate == true) AND (turnover ≥ threshold)

The threshold itself is provided as an **encrypted `euint64`**. This means the contract does not even know the absolute threshold value.

Entry point:

```solidity
function computeFilter(
    uint256 clientId,
    externalEuint64 encryptedThreshold,
    bytes calldata attestation
) external returns (bytes32) {
    require(clients[clientId].exists, "no client");

    EncClient storage C = clients[clientId];

    // Import encrypted threshold
    euint64 threshold = FHE.fromExternal(encryptedThreshold, attestation);

    // Check turnover >= threshold
    ebool turnoverOk = FHE.ge(C.turnover, threshold);

    // Combine with corporate flag
    ebool finalOk = FHE.and(C.isCorporate, turnoverOk);

    // Convert to euint8 0/1
    euint8 one  = FHE.asEuint8(1);
    euint8 zero = FHE.asEuint8(0);
    euint8 resultVal = FHE.select(finalOk, one, zero);

    clientFilterResult[clientId] = resultVal;
    clientFilterExists[clientId] = true;

    // ACL: owner + contract
    FHE.allow(clientFilterResult[clientId], clients[clientId].owner);
    FHE.allowThis(clientFilterResult[clientId]);

    bytes32 handle = FHE.toBytes32(clientFilterResult[clientId]);

    emit FilterComputed(clientId, handle);
    return handle;
}
```

The contract then emits a `FilterComputed` event with the `bytes32` handle, so the frontend can store or display it.

### Making the filter result public

By default, the result is only decryptable by:

* the client (who owns the profile);
* the contract (for further FHE computations).

If the client wants the result to be **publicly decryptable**, they can call:

```solidity
function makeFilterPublic(uint256 clientId) external {
    require(clientFilterExists[clientId], "no filter");
    require(clients[clientId].exists, "no client");
    require(msg.sender == clients[clientId].owner, "not authorized");

    FHE.makePubliclyDecryptable(clientFilterResult[clientId]);
    bytes32 handle = FHE.toBytes32(clientFilterResult[clientId]);
    emit FilterMadePublic(clientId, handle);
}
```

After that, **anyone** can use `publicDecrypt` with the handle to retrieve the clear 0/1 flag.

### View helpers

```solidity
function clientOwner(uint256 clientId) external view returns (address) {
    return clients[clientId].owner;
}

function clientExists(uint256 clientId) external view returns (bool) {
    return clients[clientId].exists;
}

function filterHandle(uint256 clientId) external view returns (bytes32) {
    require(clientFilterExists[clientId], "no filter");
    return FHE.toBytes32(clientFilterResult[clientId]);
}
```

> Note: **no FHE operations** happen in view functions besides `FHE.toBytes32(...)`, following Zama best practices.

---

## Frontend

The frontend is a single HTML file with:

* a clean, neon-glass UI;
* **no build step** (just static hosting);
* `ethers@6` via CDN for wallet + contract interactions;
* `relayer-sdk-js` (0.3.x) via CDN for encryption/decryption.

### Stack

* **Relayer SDK**: `initSDK`, `createInstance`, `SepoliaConfig`
* **Ethers v6**: `BrowserProvider`, `Contract`, `getAddress`
* **Network**: Sepolia FHEVM testnet

Configuration snippet:

```js
const CONTRACT_ADDRESS = "0xF71aB6dCfC694F5620420BeFA837e182C202dD12";
const RELAYER_URL  = "https://relayer.testnet.zama.org";
const GATEWAY_URL  = "https://gateway.testnet.zama.org";

const ABI = [
  "event ClientSubmitted(uint256 indexed clientId, address indexed owner)",
  "function submitClient(bytes32,bytes32,bytes) external returns (uint256)",
  "function computeFilter(uint256,bytes32,bytes) external returns (bytes32)",
  "function makeFilterPublic(uint256) external",
  "function filterHandle(uint256) external view returns (bytes32)",
  "function clientExists(uint256) external view returns (bool)",
  "function clientOwner(uint256) external view returns (address)"
];
```

Relayer initialization:

```js
await initSDK();
relayer = await createInstance({
  ...SepoliaConfig,
  relayerUrl: RELAYER_URL,
  gatewayUrl: GATEWAY_URL,
  network: window.ethereum,
  debug: true,
});
```

---

## Interface & Usage Guide

The page is split into three main cards:

1. **Submit your encrypted client profile**
2. **Compute confidential filter**
3. **Make public & decrypt**

All flows are **single-user**: whoever connects the wallet is the owner of the submitted profile.

### 1. Submit your encrypted client profile

Fields:

* **Is corporate?** (`select`)

  * `Yes (corporate)` → `true`
  * `No (individual)` → `false`
* **Turnover (units)** (`number`)

  * Any non-negative integer that fits in `uint64`.

Buttons:

* **Submit Encrypted Profile**

  1. Connects the wallet and initializes the Relayer if needed.

  2. Creates an encrypted input:

     ```js
     const enc = relayer.createEncryptedInput(CONTRACT_ADDRESS, address);
     enc.addBool(isCorp);
     enc.add64(turnover);
     const { handles, inputProof } = await enc.encrypt();
     ```

  3. Normalizes `handles` + `inputProof` into `bytes32`/`bytes` (as required by the contract ABI).

  4. Calls `submitClient(...)` and reads the `ClientSubmitted` event to get the new `clientId`.

  5. Displays:

     * client ID,
     * owner address,
     * raw handles for internal debugging.

* **Clear**

  * Resets the form to defaults.

The status panel under the card shows live feedback (connected, encrypted, submitted, errors, etc.).

### 2. Compute confidential filter

Fields:

* **Client ID**

  * ID returned by the previous step.
* **Threshold (units)**

  * Turnover threshold to compare against (still stays private).

Buttons:

* **Compute Filter**

  1. Verifies that the client exists via `clientExists(clientId)`.

  2. Encrypts the threshold:

     ```js
     const enc = relayer.createEncryptedInput(CONTRACT_ADDRESS, address);
     enc.add64(threshold);
     const { handles, inputProof } = await enc.encrypt();
     ```

  3. Calls `computeFilter(clientId, thresholdHandle, proof)`.

  4. After the tx is mined, calls `filterHandle(clientId)` to get the `bytes32` handle of the `euint8` result.

  5. Prints the handle in the **handleOutput** panel.

* **Get Handle**

  * Calls `filterHandle(clientId)` for an already computed filter and fills both:

    * the handle output block;
    * the `Handle (bytes32)` input in the next card.

### 3. Make public & decrypt

Fields:

* **Client ID** — same as above.
* **Handle (bytes32)** — either pasted manually or auto-filled via **Get Handle**.

Buttons:

* **Make Filter Public (owner only)**

  * Calls `makeFilterPublic(clientId)`.
  * Requires `msg.sender == client.owner`.
  * After success, anyone can decrypt the handle via `publicDecrypt`.

* **Decrypt Public Handle**

  1. Normalizes the `handle` as a `bytes32` string (`0x…`, length 66).

  2. Calls **Relayer**:

     ```js
     const out = await relayer.publicDecrypt([handle]);
     const value = out.clearValues[handle.toLowerCase()] ?? out.clearValues[handle];
     ```

  3. Interprets `value`:

     * `1` → client passes the filter (`MATCH`).
     * `0` → client does not pass the filter (`NO MATCH`).

  4. Displays the decrypted value and a human-readable label.

---

## Project Structure

```text
.
├── contracts/
│   └── ConfidentialClientFilter.sol    # FHEVM smart contract
├── frontend/
│   └── index.html                      # single-page app (UI + logic)
├── README.md                           # this file
└── ...                                 # deployment scripts, config, etc.
```

---

## Running Locally

1. Clone the repo:

   ```bash
   git clone https://github.com/<your-name>/<your-repo>.git
   cd <your-repo>/frontend
   ```

2. Start any static HTTP server, for example:

   **Option 1: `serve`**

   ```bash
   npm install -g serve
   serve .
   ```

   **Option 2: `http-server`**

   ```bash
   npm install -g http-server
   http-server .
   ```

3. Open the printed URL in your browser.

4. Connect a Web3 wallet (MetaMask, etc.) and switch to **Sepolia** (or any network where you deployed the contract).

5. Ensure `CONTRACT_ADDRESS` in the script matches your deployed `ConfidentialClientFilter` address.

---

## Privacy Model & Guarantees

* **Encrypted client profile**:

  * `isCorporate` and `turnover` are **never stored in plaintext**.
  * Encryption happens client-side through the Zama Relayer SDK.

* **Homomorphic filter**:

  * The rule `isCorporate AND turnover ≥ threshold` is computed over ciphertexts via FHE:

    * `FHE.ge` for comparisons,
    * `FHE.and` for boolean logic,
    * `FHE.select` for 0/1 conversion.

* **Encrypted result**:

  * Filter output is stored as `euint8` with value 0 or 1.
  * Only an encrypted `bytes32` handle is exposed on-chain.

* **Access control**:

  * The profile owner can decrypt their own fields and filter results via `userDecrypt`.
  * The contract can chain further FHE computations.
  * Public decryption is only enabled if the owner calls `makeFilterPublic`.

* **No raw KYC data on-chain**:

  * Only encrypted numeric data + boolean flags are persisted.
  * Off-chain systems can still make decisions based on decrypted 0/1 results.

> This is a **demo / reference** implementation. Production deployments should be audited, with more granular ACLs and robust UX around key management and off-chain policy.

---

## Future Work

Some ideas to extend this proof-of-concept:

* **Multi-criteria filters**:

  * add more encrypted fields (industry, region, risk score) and compose them using FHE boolean logic;
  * support weighted scoring across multiple encrypted KPIs.

* **Batch processing**:

  * compute filters for entire client sets via batched FHE operations;
  * export only aggregated statistics (e.g., number of clients passing the filter).

* **Encrypted scoring instead of binary flag**:

  * output an encrypted score (e.g., 0–100) and derive thresholds later;
  * use that score as input into other FHE contracts.

* **Integration with DID / KYC providers**:

  * have off-chain providers attest to encrypted attributes on FHEVM;
  * keep raw KYC documents completely off-chain while using FHE for on-chain policy checks.

---

## License

This project is licensed under the **MIT License**. See `LICENSE` for details.
