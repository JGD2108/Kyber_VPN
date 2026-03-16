# Kyber VPN — Project Overview for Resume

This document answers the key questions needed to craft strong resume bullets for this project.

---

## 1. Project Type

**Personal / self-directed project**, developed and deployed on a single Azure VM owned by the project maintainer.
It is not a client engagement or formal university course deliverable, though it demonstrates graduate-level applied cryptography.

---

## 2. Team & Role

**Solo project.** All design decisions, backend implementation, frontend wiring, cryptographic integration, and deployment were carried out by one developer.

---

## 3. Duration

Developed over **several weeks**, from initial liboqs research and proof-of-concept scripts through to a running full-stack deployment on Azure.

---

## 4. Scope — Modules, Pages & Components

| Layer | Items |
|-------|-------|
| **Backend modules** | `app/main.py` (FastAPI entry point), `app/routers/` (chat router, key-management router), `oqs_wrapper.py` (liboqs helper), `test_kyber.py`, `test_kyber_fixed.py` — **5 major Python modules** |
| **Frontend services** | `services/api.js` (REST client), `services/secureChat.js` (WebSocket + encryption) — plus dedicated React components for connection status, chat UI, and key-exchange feedback — **~5–6 components / services** |
| **Deployment artefacts** | `deployment/kybervpn.service` (systemd unit) |

---

## 5. Endpoints Built

Approximate count based on router organisation:

| Router | Endpoints |
|--------|-----------|
| Key management | `POST /keys/generate` — generate Kyber keypair; `POST /keys/encapsulate` — produce ciphertext + shared secret; `POST /keys/decapsulate` — recover shared secret |
| Chat (REST) | `POST /chat/message` — send message; `GET /chat/messages` — retrieve history |
| Chat (WebSocket) | `WS /ws/chat/{room}` — real-time bidirectional channel |

**Total: ~6 HTTP endpoints + 1 WebSocket endpoint.**

---

## 6. Main User Flows

1. **Kyber Key Exchange**
   - Client A calls `/keys/generate` → receives Kyber public key from server.
   - Client A encapsulates a shared secret against the public key (`/keys/encapsulate`) and sends the ciphertext to the server.
   - Server decapsulates (`/keys/decapsulate`) and both sides hold the same shared secret without it ever crossing the wire.

2. **Encrypted Chat Session**
   - User opens the React frontend and connects to the WebSocket endpoint.
   - Kyber key exchange (above) is completed first; the resulting shared secret is used as a symmetric key.
   - Messages are encrypted client-side with the shared secret before being sent; decrypted after receipt.

3. **REST Message History**
   - Authenticated REST calls allow users to retrieve past messages stored on the server.

---

## 7. Communication Protocols

**Both REST and WebSockets** are used:
- REST for key generation, encapsulation / decapsulation, and message-history queries.
- WebSockets (`/ws/chat/`) for real-time bidirectional chat delivery.

---

## 8. What Kyber / liboqs Handles

Kyber (ML-KEM, NIST-standardised) is used exclusively for the **key exchange / key encapsulation mechanism (KEM)**:

- `oqs.KeyEncapsulation("Kyber512")` — generates a public/private keypair.
- `encap_secret(public_key)` — encapsulates a random shared secret into a ciphertext; only the holder of the private key can recover it.
- `decap_secret(ciphertext)` — decapsulates to recover the identical shared secret.

The shared secret produced by this exchange is then used as a symmetric key for message encryption. Kyber replaces classical ECDH/RSA key exchange with a scheme that is secure against quantum computers (Grover's / Shor's algorithms).

---

## 9. Working State — End-to-End vs Proof of Concept

**Proof of concept with a fully functional happy path.**

- The key-exchange, WebSocket chat, and REST endpoints all run end-to-end locally and on the Azure VM.
- The project is *not* production-hardened: no TLS termination, no formal authentication layer, no secrets-management pipeline, and no horizontal scaling.
- The README explicitly advises against production use without a formal security review.

---

## 10. Real-User Testing

Tested by the **developer and a small number of peers** in a controlled local / Azure environment. No public user group or formal QA cycle.

---

## 11. Hardest Technical Challenge

**Integrating liboqs (native C library) into the Python / FastAPI environment.**

The `oqs` Python package is a thin binding over a native C shared library. On the Azure VM this required:
- Compiling or obtaining a compatible liboqs `.so` build.
- Ensuring the correct library is on `LD_LIBRARY_PATH` and importable from the venv.
- Debugging subtle mismatches between the liboqs C ABI version and the Python binding version.

This is reflected in the dedicated `oqs_wrapper.py` helper, the two `test_kyber*.py` experiment scripts, and the prominent troubleshooting note in the README (`ImportError: oqs not found`).

---

## 12. Most Personally Owned & Proudest Piece

**The end-to-end post-quantum key exchange pipeline** — from the raw `liboqs` C library, through the `oqs_wrapper.py` abstraction, into the FastAPI router, and consumed by the React frontend's `secureChat.js` service.

This required simultaneously understanding post-quantum cryptography primitives, native-extension packaging, asynchronous Python (FastAPI / Uvicorn), and React service architecture — and producing a system where two browser clients can establish a Kyber-derived shared secret and exchange end-to-end-encrypted messages in real time.

---

## Resume Bullet Drafts

```
• Architected and deployed a full-stack post-quantum secure-chat application (FastAPI + React)
  integrating the NIST-standardised Kyber ML-KEM algorithm via liboqs, replacing classical
  ECDH key exchange with a quantum-resistant KEM across ~7 REST/WebSocket endpoints.

• Engineered native liboqs C-library bindings into a Python/FastAPI service on Azure,
  resolving ABI-version mismatches and packaging a reusable oqs_wrapper abstraction that
  drives Kyber keypair generation, encapsulation, and decapsulation at runtime.

• Built an encrypted real-time chat system where shared secrets are derived entirely through
  Kyber key encapsulation (zero plaintext key material on the wire) and consumed by a React
  WebSocket client for end-to-end encrypted message delivery.
```
