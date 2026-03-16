# Kyber VPN

A proof-of-concept VPN / secure chat project that experiments with post-quantum key exchange using Kyber (via liboqs) together with a FastAPI backend and a React frontend.

This repository contains both backend and frontend pieces, helper scripts and notes about building/running the project and integrating liboqs. The goal is to demonstrate secure key exchange and messaging using Kyber primitives and to provide a minimal example app that can be extended.

---

## Highlights

- Backend: FastAPI application exposing chat and key management endpoints (see `backend/app`).
- Frontend: React single-page app (in `frontend/kyber-vpn-frontend`) that communicates with the backend.
- Post-quantum crypto: uses liboqs (liboqs-python / oqs) for Kyber-based key exchange and encryption utilities.
- Tests: small test scripts and experiments are included in `backend/`.

See [`PROJECT_OVERVIEW.md`](PROJECT_OVERVIEW.md) for a detailed project summary — including architecture decisions, user flows, and resume-ready bullet points.

---

## Important: Azure / single-instance note

This repository and the included deployment notes were prepared for development and testing on a single Azure VM instance owned by the project maintainer. Do NOT replicate, clone, or redeploy this project to other public-facing or production environments without first performing a security review and adapting configuration for a secure production deployment.

Specific cautions:

- The included `venv_vpn/` folder contains an environment snapshot that may have machine-specific or sensitive configuration — do not reuse it as-is on another host.
- The liboqs native builds and bindings are experimental; running them on public-facing services may expose cryptographic or build-time risks if not hardened.
- The example `deployment/kybervpn.service` is intended for illustrative purposes; review and adapt service user accounts, firewall rules, and secrets management before any production use.
- This project is provided as a proof-of-concept. The author does not recommend using the repository contents as-is for production VPN services or for duplicating a secure infrastructure without a formal security assessment.

If you want help preparing a production-ready deployment (secure secrets handling, automated builds for liboqs, CI/CD, certificate management, and Azure-specific hardening), I can propose concrete changes and scripts.

## Repository layout

- `backend/` — FastAPI server, crypto helpers and notes
  - `app/` — Python package containing the FastAPI application and routers
  - `oqs_wrapper.py` — helper for working with liboqs (experimental)
  - `test_kyber.py`, `test_kyber_fixed.py` — test/experiment scripts
  - `venv_vpn/` — a local virtual environment included in the repo (optional)
  - `deployment/kybervpn.service` — example systemd service for deployment
- `frontend/` — Frontend-related files and the React app
  - `kyber-vpn-frontend/` — React app with `src/` and `package.json`

---

## Quick Contract

- Inputs: network clients (browser, API client) connecting to the backend
- Outputs: REST/WebSocket endpoints that negotiate/maintain keys and exchange encrypted messages
- Success criteria: app runs locally, frontend connects to backend, tests execute demonstrating Kyber operations

Edge cases considered: liboqs not installed / mismatched native lib, missing Python packages (use a venv), frontend dependency mismatch

---

## Prerequisites

- Python 3.10+ (or matching your project's environment)
- Node.js 16+ and npm/yarn to run the frontend
- liboqs native library (for running Kyber/oqs bindings). The project contains notes about building or using prebuilt liboqs in `backend/` and `liboqs/` (see `backend/README.md` and `backend/CHAT_API.md`).

Note: This repo includes a `backend/venv_vpn` virtual environment in the tree which may already contain the required packages for the backend. You can either use that environment or create a fresh one locally (recommended).

---

## Backend — Setup & run (local, PowerShell)

Two options: use the provided venv or create a fresh venv.

Using the included virtual environment (if present):

1. Activate the provided environment (PowerShell):

   & "backend\venv_vpn\bin\Activate.ps1"

2. Start the FastAPI server (from repo root):

   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000 --app-dir backend/app

If you prefer a fresh virtual environment:

1. Create and activate a venv (PowerShell):

   python -m venv .venv
   & ".\.venv\Scripts\Activate.ps1"

2. Install dependencies (adjust if you maintain a `requirements.txt`):

   pip install -U pip
   pip install fastapi uvicorn oqs pytest

3. Start the server (from `backend/`):

   cd backend
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

Notes:
- The backend package root is `backend/app`. If you run `uvicorn` from the repo root you can pass `--app-dir backend/app` or `cd backend` first.
- If `oqs`/`liboqs` can't be imported, ensure the native liboqs library is available on your PATH or installed according to the `liboqs/` instructions.

---

## Frontend — Setup & run

1. Install dependencies and start the React app (from repo root):

   cd frontend/kyber-vpn-frontend
   npm install
   npm start

2. The frontend will run on a development server (typically `http://localhost:3000`) and should connect to the backend API at the configured URL in `src/services/api.js` or `src/services/secureChat.js`.

If the frontend is configured to call `localhost:8000` for the API, ensure the backend is running at that address/port.

---

## Tests

Backend tests / experiments are at the `backend/` root:

1. Activate the backend venv (see backend section).
2. From `backend/`, run:

   pytest -q

The tests are small Kyber/oqs experiments and will fail if liboqs bindings are missing.

---

## Deployment notes

- There's an example systemd service in `backend/deployment/kybervpn.service` for running the backend as a service on Linux.
- Building and installing liboqs (native) is required for any production deployment that uses the Kyber bindings. See the `liboqs/` and `liboqs-python/` folders for build and packaging notes.

---

## Troubleshooting

- ImportError: oqs not found — ensure the native liboqs library is installed and the Python `oqs` package is installed in the active environment.
- Virtual environment mismatch — create a fresh venv and install the packages listed in the Prerequisites section.
- Frontend can't reach backend — check CORS, the backend host/port and `src/services/api.js` settings in the frontend.

---

## Contributing

1. Create a branch for your change: `git checkout -b feat/your-feature`.
2. Keep changes small and focused. Add tests for new behavior.
3. Open a pull request against `main` and include a short description of the change.

If you plan on improving liboqs integration or adding build scripts for native libs, please open an issue first so we can coordinate the change.

---

## License & Contacts

Check project headers for licensing information. If no license file exists, ask the repository owner to add one (e.g., an OSI-approved license).

For questions, reach out to the maintainer or open an issue in the repository.

---

Files changed:
- Added `README.md` (project overview and run instructions)

Completion note: run the backend tests (`pytest`) after ensuring liboqs bindings are installed. If you want, I can:
- add a `requirements.txt`
- add a `Makefile` / npm scripts for easier local start
- improve the README with screenshots or API docs from the OpenAPI spec if you want the extra polish.
