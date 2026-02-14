# System Design Document (SDD): SecureShield

## 1. Architectural Overview
SecureShield utilizes a **Microservices-based Hybrid Decentralized Architecture**. It delegates time-sensitive, privacy-critical computations to the Edge, while leveraging the Cloud for heavy computing and Blockchain for trustless consensus.

### 1.1. High-Level Data Flow
1. **Ingestion:** User initiates a transaction or receives a message.
2. **Edge Processing (Layer 1):** The Edge AI evaluates the payload. If deemed safe ($Score < 0.3$), the transaction proceeds.
3. **Cloud Processing (Layer 2):** If the Edge model is uncertain, anonymized metadata is routed to the Cloud AI via REST API.
4. **Consensus (Layer 3):** If fraud is detected, a Smart Contract is triggered on the permissioned blockchain.
5. **Action:** The smart contract emits an event, adding the malicious actor's hash to a global decentralized blacklist.

## 2. Component Design

### 2.1. The Hybrid AI Engine
* **Edge Component (TensorFlow Lite):** Runs a quantized MobileNet/DistilBERT model. It computes a localized risk score, $E(x)$.
* **Cloud Component (PyTorch/FastAPI):** Runs a Graph Neural Network (GNN) to detect Sybil attacks and organized fraud rings. It computes a global risk score, $C(x)$.
* **Risk Scoring Engine:** The final threat assessment is an ensemble calculation:
  $$TotalRisk = \alpha \cdot E(x) + \beta \cdot C(x)$$
  *(where $\alpha$ and $\beta$ are dynamic weights based on network availability and transaction type).*

### 2.2. The Blockchain Layer
* **Network:** Private Ethereum (via Ganache for hackathon simulation) or Hyperledger Fabric.
* **Smart Contract Logic (Solidity):**
  * Maintains a mapping of blacklisted wallet addresses/DIDs.
  * Implements role-based cryptographic access so only verified auditor nodes can flag addresses.
* **Decentralized Identity (DID):** Users hold private keys locally. Authentication relies on cryptographic signatures rather than centralized password databases.

## 3. API Specifications (Internal)

### `POST /api/v1/analyze-transaction`
* **Purpose:** Sends Edge-verified metadata to the Cloud AI for deep analysis.
* **Payload:** ```json
  {
    "transaction_id": "tx_98765",
    "amount": 5000,
    "edge_score": 0.65,
    "timestamp": 1707048000
  }