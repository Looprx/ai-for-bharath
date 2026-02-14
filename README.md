# 🛡️ SecureShield

[![Hackathon](https://img.shields.io/badge/Hackathon-AI_for_Bharat-orange.svg)](#)
[![AWS](https://img.shields.io/badge/Powered_by-AWS-232F3E.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

> A decentralized, privacy-first security ecosystem preventing credit card fraud, spam, and information theft through Hybrid AI and Blockchain consensus.

---

## 📖 Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Hackathon Context](#hackathon-context)
- [Team](#team)

---

## 🎯 About the Project

Traditional rule-based fraud detection systems are struggling to keep pace with AI-generated phishing and synthetic identity fraud. Furthermore, centralized databases storing Personally Identifiable Information (PII) create massive honeypots for information theft. 

**SecureShield** solves this by shifting the paradigm to a **Hybrid Decentralized Architecture**. By running lightweight Natural Language Processing (NLP) models directly on the user's Edge device, we filter spam and phishing locally without exposing raw data to the cloud. Complex financial transactions are evaluated by a Cloud-based swarm intelligence model, and malicious actors are permanently logged on a permissioned Blockchain ledger via automated Smart Contracts.

---

## ✨ Key Features

* **Real-Time Edge Inference:** Local detection of phishing SMS/emails in `< 50ms` using quantized models, ensuring zero PII leakage.
* **Deep Cloud Anomaly Detection:** Graph Neural Networks (GNN) analyze transaction metadata to uncover organized fraud rings and Sybil attacks.
* **Immutable Threat Ledger:** A permissioned blockchain logs fraudulent Decentralized Identifiers (DIDs) and flagged transactions.
* **Automated Smart Contracts:** Triggers immediate, cross-network account freezes when aggregate risk scores exceed the 85% threshold.
* **Zero-Knowledge Identity:** Verifies user authenticity without exposing underlying personal data.

---

## 🏗️ Architecture

SecureShield operates across three distinct layers:
1. **Layer 1 (Edge):** Mobile devices running TensorFlow Lite models for immediate, privacy-preserving threat detection.
2. **Layer 2 (Cloud):** AWS-hosted Deep Learning APIs for global risk aggregation and historical pattern matching.
3. **Layer 3 (Consensus):** A permissioned Blockchain network maintaining the decentralized blacklist and executing Solidity smart contracts.

*(Please refer to `design.md` for complete architectural diagrams and data flow specifications.)*

---

## 💻 Tech Stack

* **AI/Machine Learning:** PyTorch, TensorFlow Lite, Scikit-Learn
* **Blockchain:** Solidity, Hyperledger Fabric / Ethereum (Ganache for local simulation)
* **Backend:** Python (FastAPI), Node.js
* **Cloud Infrastructure:** AWS Lambda, Amazon EC2, Amazon Managed Blockchain
* **Data Storage:** IPFS (Decentralized storage), Amazon DynamoDB

---

## 🚀 Getting Started

### Prerequisites
* Python 3.9+
* Node.js v16+
* Truffle & Ganache (for local blockchain simulation)
* AWS CLI configured

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/SecureShield.git](https://github.com/your-username/SecureShield.git)
   cd SecureShield
Install backend dependencies:

Bash

cd backend
pip install -r requirements.txt
Deploy Smart Contracts (Local Testnet):

Bash

cd blockchain
truffle migrate --network development
Run the FastAPI Server:

Bash

cd backend
uvicorn main:app --reload
🏆 Hackathon Context
This project was developed for the AI for Bharat Hackathon. SecureShield directly addresses the hackathon's core themes by providing robust, scalable, and low-latency security infrastructure applicable to:

Retail: Securing Point-of-Sale (POS) transactions and e-commerce payments.

Healthcare: Protecting sensitive patient records from information theft.

Rural Development: Shielding vulnerable, newly-digital populations from sophisticated SMS phishing and financial scams.

👥 Team
[Your Name] - Lead Architect & Developer - APJ Abdul Kalam Technological University (KTU)

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.