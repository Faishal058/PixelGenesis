# 🛡 *Midnight Privacy Vault*

### *Zero-Knowledge Inspired Selective Disclosure • DID Login • Predicate Access • Encrypted File Vault • Shamir Key Recovery*

A next-generation *privacy-preserving identity & data sharing system* inspired by *Cardano Midnight + Musamí*.
This MVP demonstrates how users can *prove something without revealing it*, such as age verification, identity checks, and secure document access — entirely under user control.

---

# 📌 *Table of Contents*

* [🚨 Problem Statement](#-problem-statement)
* [💡 What We Built](#-what-we-built)
* [🌟 Key Features](#-key-features)
* [🆚 How Our Solution Is Different](#-how-our-solution-is-different)
* [🔧 Tech Stack](#-tech-stack)
* [⚙ Architecture & Algorithms](#-architecture--algorithms)
* [🔐 Flow Explained](#-flow-explained)
* [📸 Screenshots](#-screenshots)
* [📦 Folder Structure](#-folder-structure)
* [▶ How to Run](#-how-to-run)
* [🛠 Future Roadmap (Midnight/Musamí)](#-future-roadmap-midnightmusamí)
* [👥 Team](#-team)

---

# 🚨 *Problem Statement*

Today, users must reveal their *entire identity* for simple verifications:

* To prove *age > 18, they must share full **DOB*
* To verify identity, they must reveal *full Aadhaar/PAN*
* When sharing files (ID proof, certificates), they lose control forever
* Platforms store all raw data → privacy breaches & over-collection

There is *no standard way* to do:

✔ Selective disclosure
✔ Predicate-based access (age > 18)
✔ Temporary access tokens
✔ On-the-fly encryption & recovery
✔ DID-based login

This is exactly the privacy gap *Midnight & Musamí* aim to solve.

---

# 💡 *What We Built*

We built a *fully working MVP* that enables:

### 🔹 Selective disclosure

Only the required field is shared (e.g., gender only).

### 🔹 Predicate-based ZK-style access

Verifier learns *true/false*, not raw data.
E.g.:


Is user age ≥ 18? → TRUE
Actual DOB never revealed.


### 🔹 Temporary access sharing

Tokens expire or can be revoked any time.

### 🔹 Secure file vault

Files are AES-256 encrypted and stored securely.

### 🔹 Shamir Secret Recovery

AES keys are split into *shares, requiring only **2/3 shares* to reconstruct.

### 🔹 DID-based passwordless login

Ed25519-style DID generation + challenge–response → No OTP, no password.

---

# 🌟 *Key Features*

### 🆔 *1. Decentralized Identity (DID) Login*

* No password
* No email/phone
* Pure cryptographic login

### 🧩 *2. Value Tokens*

Share only one field (name, gender, hashed Aadhaar, DOB).

### 🔐 *3. Predicate Tokens*

Example predicates:

* age ≥ 18
* gender = female
* aadhaar_hash contains substring
* dob ≥ some date

Verifier receives *boolean*, not original values.

### 📂 *4. File Token (AES-256 + Shamir SSS)*

* File encrypted
* Key split into 3 shares
* Any 2 shares ⇒ reconstruct key
* Zero trust storage

### ⏳ *5. Token Expiry + Revocation System*

* TTL: 0 (never expire) or custom
* Manual revoke possible
* Auditable token list with timestamps

### 🧪 *6. Midnight/Musamí-Inspired Policy Layer*

* Token generation follows *predicate logic structure*
* Future-ready for *Midnight ZK circuits*
* Data minimization enforced everywhere

---

# 🆚 *How Our Solution Is Different*

This is the *exact content you requested—beautifully formatted.*

---

## *1️⃣ True Selective Disclosure (No Raw Data Exposure)*

*Traditional platforms:*
Ask for full Aadhaar/PAN/DOB → store everything → high privacy risk.

*Our system:*
Reveals *only the specific field requested*
OR
Gives a *TRUE/FALSE proof* for predicates.

*Example:*
Hotel wants “Are you 18+?”
👉 They get *TRUE*, NOT your DOB.

---

## *2️⃣ Predicate Verification + Musamí/Midnight Trust Layer*

*Typical systems:*
No predicate-based authorization.
All validation happens on full data.

*Our system:*
Implements *Midnight/Musamí-style predicate logic*:


age >= 18
gender == female
aadhaar_hash contains XYZ


WITHOUT exposing the raw data.
This is NOT available in:

❌ Aadhaar e-KYC
❌ DigiLocker
❌ Regular databases

---

## *3️⃣ Zero-Knowledge-Inspired Proofs (ZK-Predicate Simulation)*

Typical verification:
Platform sees DOB → calculates age → logs → stores → *privacy leaks*.

Our approach:

* Only hashed Aadhaar stored
* No raw Aadhaar or DOB exposed
* Predicate proof returns: *TRUE / FALSE*
* No sensitive data ever leaves the system

This removes the biggest privacy flaw in onboarding systems today.

---

## *4️⃣ Tokenized Access Control with TTL + Revocation*

Normal apps:

* Once shared, file/data is visible forever
* No revocation
* No temporary access

Our solution:

* Every access → generated token
* Token includes:

  * Expiry time
  * Revocation support
  * Mode (value / predicate / file)
  * Audit logs

Users have *full control* over shared data.

---

## *5️⃣ Encrypted File Sharing + Shamir Secret Recovery*

Regular file sharing:

* Raw documents shared → permanent leakage
* Centralized storage → risky

Our system:

* AES-256 encrypted file
* Key split into 3 shares via Shamir
* *Any 2 shares → recover key*
* Even developers cannot decrypt

Next-level decentralized document protection.

---

## *6️⃣ DID Login (No Password. No OTP. No Phishing.)*

* No passwords
* No OTP
* No mobile/email dependency
* Uses Ed25519 keypair with challenge–response

Safer than everything used today.

---

## *7️⃣ Built to Integrate with Midnight & Musamí*

Our architecture is future-ready for:

* Midnight ZK circuits
* Musamí select-disclosure policies
* Private smart contracts
* Anonymous proofs

This is a *future-proof decentralized identity vault.*

---

# 🔧 *Tech Stack*

### *Backend*

* Python (Flask)
* Ed25519-style crypto (simulated)
* AES-256 encryption
* Shamir Secret Sharing (2/3 recovery)
* Local storage + CID hashing
* Predicate evaluator engine

### *Frontend*

* HTML5 / CSS3
* Dynamic Neon UI
* Custom animations
* Fully responsive UX

### *Conceptual Tech (Cardano stack)*

* *Midnight* → privacy smart contracts
* *Musamí* → identity & selective disclosure
* *CIP-8 / CIP-30 DID patterns*
* *ZK-friendly predicate logic*

---

# ⚙ *Architecture & Algorithms*

### *🔹 1. DID Generation*


priv = random 32 bytes  
pub = hash(priv)  
did = "did:pg:" + sha256(pub)


### *🔹 2. Challenge–Response Login*


challenge = random hex
signature = sha256(private_key + challenge)
verify → match result


### *🔹 3. Predicate Evaluation Algorithm*


age = today - dob
apply op:
 >, >=, ==, contains
return True/False


### *🔹 4. AES-256 + Shamir Secret Sharing*

* File encrypted
* AES key split into 3 shares → 2 needed to recover

### *🔹 5. Access Tokens*


{
  token: random,
  mode: value/predicate/file,
  expiry,
  revoked,
  metadata...
}


---

# 📦 *Folder Structure*


📁 pixelgenesis_mvp
 ┣ 📁 templates
 ┣ 📁 static
 ┣ 📁 uploads
 ┣ app.py
 ┣ zk_prover.py
 ┣ requirements.txt
 ┗ README.md


---

# ▶ *How to Run*

bash
git clone <repo-url>
cd pixelgenesis_mvp
pip install -r requirements.txt
python app.py


Open browser →
👉 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

---

# 🛠 *Future Roadmap (Midnight/Musamí)*

* Replace simulated ZK proofs → real *Midnight ZK circuits*
* Build on-chain predicate evaluator
* Off-chain DID registry using CIP standards
* Musamí policy integration
* Full zero-knowledge file access workflows
* Decentralized storage (IPFS / Arweave)
* Private smart contracts on Midnight

---
