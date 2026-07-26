# securefs-e2ee

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus)](cpp_core/)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](backend/)
[![OpenSSL](https://img.shields.io/badge/OpenSSL-AES%20GCM%20%2B%20RSA%20OAEP-721412?logo=openssl&logoColor=white)](cpp_core/)

**End-to-end encrypted file sharing** with a real crypto core in C++ (OpenSSL) and a thin FastAPI + SQLite shell. The server stores ciphertext and public keys — not your private keys.

Built by [Pawish](https://github.com/PawishrajhenAR).

---

## Why this exists

Most “encrypt files on a server” demos put crypto in the web layer. This project puts **encryption, key wrapping, bundle I/O, and access rules** in a C++17 CLI (`secure_core`), then calls it from Python. You get a working UI/API and a core you can reason about, test, and swap.

## Features

- **Hybrid encryption** — AES-256-GCM for file bytes; RSA-OAEP (SHA-256) wraps the per-file AES key
- **Custom bundle format** — magic `SFE1` + wrapped key + IV + ciphertext + GCM tag
- **E2EE-minded registration** — private key returned once; server keeps the public key only
- **Web UI + REST API** — register, upload, list, download/decrypt; OpenAPI at `/docs`
- **Signed download tokens** — time-limited links via `itsdangerous` (`E2EE_APP_SECRET`)
- **Optional expiry** — uploads can expire after N hours
- **OOP C++ core** — inheritance, polymorphism (`IEncryptionService`), encapsulation, access control

## Architecture

```text
┌─────────────┐     HTTP      ┌──────────────────┐  subprocess   ┌─────────────────┐
│  Web UI /   │ ────────────► │  FastAPI + SQLite │ ────────────► │  secure_core    │
│  API client │ ◄──────────── │  (metadata, I/O)  │ ◄──────────── │  C++17+OpenSSL  │
└─────────────┘               └──────────────────┘               └─────────────────┘
                                      │                                    │
                                      ▼                                    ▼
                               storage/app.db                    AES-GCM + RSA-OAEP
                               storage/files/*.bin               SFE1 bundles
                               storage/keys/*_public.pem
```

| Layer | Role |
|--------|------|
| `cpp_core/` | Crypto, keys, bundles, access rules (`secure_core` CLI) |
| `backend/` | HTTP, SQLite, subprocess bridge |
| `frontend/` | Static HTML/JS demo UI |
| `storage/` | Runtime DB, ciphertext, public keys (gitignored) |

## Quick start

### Requirements

- CMake 3.16+, a C++17 compiler, OpenSSL **development** headers/libs
- Python 3.10+

### 1. Clone & Python deps

```bash
git clone https://github.com/PawishrajhenAR/securefs-e2ee.git
cd securefs-e2ee

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
```

### 2. Build the C++ core

```bash
cmake -S cpp_core -B cpp_core/build
cmake --build cpp_core/build -j
export SECURE_CORE_BIN="$PWD/cpp_core/build/secure_core"
```

### 3. Run the server

From the **project root**:

```bash
export PYTHONPATH="$PWD"
export SECURE_CORE_BIN="$PWD/cpp_core/build/secure_core"
# Recommended outside local demos:
# export E2EE_APP_SECRET="$(openssl rand -hex 32)"

uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

| URL | What |
|-----|------|
| http://127.0.0.1:8000/ | Web UI |
| http://127.0.0.1:8000/docs | Swagger / OpenAPI |

Windows setup: see [docs/RUN_ON_WINDOWS.md](docs/RUN_ON_WINDOWS.md).  
Share a local demo over HTTPS: [docs/NGROK_DEPLOY_LOCAL.md](docs/NGROK_DEPLOY_LOCAL.md).

## How encryption works

1. Generate a random **AES-256** key and IV (`RAND_bytes`).
2. Encrypt the file with **AES-256-GCM**.
3. Wrap the AES key with the recipient’s **RSA public key** (**RSA-OAEP**, SHA-256 for OAEP and MGF1).
4. Write an on-disk **SFE1** bundle: wrapped key + IV + ciphertext + authentication tag.

Decrypt needs the recipient’s **private key**. The demo UI may send PEM in the request body for convenience; for a stronger posture, run `secure_core decrypt` only on the client.

### CLI (`secure_core`)

```bash
secure_core keygen --pub out.pub --priv out.priv --bits 2048
secure_core encrypt --in plain.bin --out bundle.bin --recipient-pub recipient.pub
secure_core decrypt --in bundle.bin --out plain.bin --private-key recipient.priv
secure_core check-access ...
secure_core version
```

## C++ OOP (core)

| Pillar | Where |
|--------|--------|
| Inheritance | `Principal` → `User`; `Resource` → `FileRecord` |
| Polymorphism / abstraction | `IEncryptionService` ← `AesGcmRsaEncryptionService` |
| Encapsulation | `KeyManager`, `FileHandler`, `Session` |
| Rules | `AccessControl` for upload/download checks |

Deep dive with diagrams: [docs/CPP_OOP_IN_THIS_PROJECT.md](docs/CPP_OOP_IN_THIS_PROJECT.md).

## Testing

```bash
ctest --test-dir cpp_core/build --output-on-failure
chmod +x scripts/smoke_test.sh
./scripts/smoke_test.sh
```

## Project layout

```text
├── cpp_core/       # C++17 + OpenSSL (namespace securefs)
├── backend/        # FastAPI + SQLite + crypto CLI wrapper
├── frontend/       # Static HTML + JS
├── storage/        # Runtime: files/, keys/, logs/, app.db
├── scripts/        # smoke_test.sh
├── docs/           # OOP, Windows, ngrok guides
└── LICENSE         # MIT
```

## Security notes

- Server stores **encrypted bundles** and **public keys** only.
- **Private keys** are returned once at registration and are not retained.
- Set a strong **`E2EE_APP_SECRET`** in any non-dev environment (legacy alias: `SARAVANA_SECRET`).
- This is an educational / demo-grade system — review threat model and key handling before any real deployment.
- Do not commit `storage/`, `.env`, PEM private keys, or local archives.

## License

MIT © Pawish — see [LICENSE](LICENSE).
