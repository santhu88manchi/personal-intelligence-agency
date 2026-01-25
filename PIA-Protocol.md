# PIA Protocol Specification (RFC v1.0) 📡

**Status**: DRAFT
**Context**: Interoperability standard for the Personal Intelligence Agency suite.

## 1. Core Principles
1.  **Local-First**: Default to LAN/Bluetooth/NFC. Internet is a fallback.
2.  **Zero-Knowledge**: Nodes do not trust peers by default.
3.  **Ephemeral**: Data at rest is encrypted; data in transit is ephemeral.

## 2. Identity (PIA-ID)
A user is identified by a Decentralized Identifier (DID) derived from a master keypair (ECC Secp256k1).
*   **Format**: `did:pia:<public_key_hash>`
*   **Example**: `did:pia:8f7a...3b21`
*   **Storage**: Managed by *CipherVault*.

## 3. Transport Layer (PIA-UDP)
For local mesh tools (*Totem*, *Campus Grid*, *Vortex Mesh*).
*   **Port**: 4444 (Default)
*   **Packet Structure**:
    ```json
    {
      "v": 1,                     // Version
      "id": "uuid-v4",            // Message ID
      "type": "BEACON|MSG|FILE",  // Payload Type
      "sender": "did:pia:...",    // Sender ID
      "ts": 1715000000,           // Timestamp
      "sig": "base64...",         // EdDSA Signature
      "payload": { ... }          // Application Data
    }
    ```

## 4. Discovery (The Handshake)
When two PIA nodes meet:
1.  **Beacon**: Node A broadcasts `BEACON` with `sender` ID.
2.  **Challenge**: Node B sends random nonce.
3.  **Response**: Node A signs nonce.
4.  **Trust**: Connection established.

## 5. File Exchange (PIA-Drop)
For *NeutronShare* and *StealthShare*.
*   **Manifest**: Sender broadcasts file metadata (Name, Size, Hash).
*   **Chunking**: File split into 512KB chunks.
*   **Transfer**: UDP Stream or HTTP Local Server.

---
*Standardizing the Shadow Network.*
