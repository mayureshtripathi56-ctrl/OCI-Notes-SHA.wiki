# Homogeneous vs. Heterogeneous Key Pairs in OCI

In Oracle Cloud Infrastructure (OCI), cryptographic keys work together to lock, unlock, and verify data. Depending on whether those keys use the **same method** or **different methods**, they are called **homogeneous** or **heterogeneous** key pairs.

---

## Key Concepts & Diagrams

### 1. Homogeneous Key Pair (Same Method)
A **homogeneous key pair** uses the **exact same security algorithm** for both the public key and the private key. Because both keys speak the same mathematical language, they are simple to create, verify, and manage.

```mermaid
flowchart LR
    KP[OCI Homogeneous Key Pair<br/>Same Algorithm: RSA or Ed25519]
    PUB[Public Key<br/>Uploaded to OCI]
    PRIV[Private Key<br/>Kept Secret on Your Machine]
    SAME[Same Security Method]

    KP --> PUB --> SAME
    KP --> PRIV --> SAME
```

* **OCI API Signing Keys:** When you use the OCI CLI or SDK, you create an **RSA key pair**. You upload the public RSA key to OCI IAM and keep the private RSA key on your computer. Both sides use RSA.
* **OCI Compute SSH Keys:** When logging into a Linux server on OCI, both the server's public key and your laptop's private key use the same format (such as **RSA** or **Ed25519**).
* **OCI Vault Signing Keys:** Master keys inside OCI Vault that sign or verify files use a single algorithm (like **RSA** or **ECDSA**) from start to finish.

```bash
# Create a simple homogeneous RSA key pair for OCI API access
openssl genrsa -out ~/.oci/oci_api_key.pem 2048
openssl rsa -pubout -in ~/.oci/oci_api_key.pem -out ~/.oci/oci_api_key_public.pem
```

---

### 2. Heterogeneous Key Pair (Mixed Methods)
A **heterogeneous key pair** combines **two different security algorithms** in one workflow. You use one type of key to protect or deliver another type of key—much like putting a small safe inside a larger armored box.

```mermaid
flowchart LR
    HP[OCI Heterogeneous Pairing<br/>Mixed Algorithms]
    L1[Outer Key: Transport / Wrapper<br/>e.g., RSA-4096 Public Key]
    L2[Inner Key: Actual Data Key<br/>e.g., AES-256 or ECDSA Key]
    M1[Method A: Asymmetric]
    M2[Method B: Symmetric / Elliptic Curve]

    HP --> L1 --> M1
    HP --> L2 --> M2
```

* **Bring Your Own Key (BYOK) in OCI Vault:** If you want to upload your own **AES-256** encryption key into OCI Vault, OCI gives you an **RSA-4096** wrapping key to lock it during transit. Here, an RSA key wraps an AES key—two different algorithms working together.
* **Fast Data Encryption (Envelope Encryption):** Services like OCI Object Storage use an **AES** key to quickly encrypt large files, while an **RSA** or **ECDSA** key protects that AES key.
* **Future-Proof Web Traffic (Hybrid TLS):** Modern load balancers can pair a standard key (**ECDSA**) with a quantum-resistant key (**ML-KEM**) so data stays safe even against future supercomputers.

```bash
# Get OCI's RSA wrapping key to safely import a different type of key into OCI Vault
oci kms management wrapping-key get \
  --endpoint https://<vault-management-endpoint>
```

---

## Quick Comparison

| Feature | Homogeneous Key Pair | Heterogeneous Key Pair |
| :--- | :--- | :--- |
| **How It Works** | Both keys use the **same** algorithm | Keys use **different** algorithms together |
| **Ease of Setup** | Very easy; standard one-step setup | Moderate; requires wrapping or two-step checks |
| **Speed** | Fast; only one algorithm runs | Slightly slower; two algorithms are involved |
| **Common OCI Uses** | Server SSH login, API keys, digital signatures | Importing keys (BYOK), encrypting large files |
