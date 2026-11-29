# Industrial CyberArena

A monorepo housing an **OT/ICS alert-triage agent** and a **simulated industrial target platform**, organized into two strictly isolated subfolders so the agent can be evaluated in a black-box setting without access to the target's internals or ground truth.

## Repository Structure

```text
Industrial-CyberArena/
├── agent/             # Read-only OT/ICS alert-triage assistant (Blue, Critic, Forensics) & benchmark suite
└── target-platform/   # ArenaPlant (Kaveri Process Industries) — simulated L4→L0 plant, breach points & scenarios
```

### Why Two Isolated Folders?

- **`agent/`** only consumes exported telemetry (`CSV` / `JSON` / `JSONL` / `syslog`), change tickets, or the target's read-only `/evidence/*` API.
- **`target-platform/`** runs the simulated plant (`L4` ERP → `L0` tank physics, Modbus/TCP `:5020`, 11 switchable breach points, and 8 scenarios) with hidden ground truth on a separate Developer Mode port (`:8100`).
- Keeping them in separate root folders with independent dependencies prevents cross-imports and ground-truth leakage during evaluation.

## Quick Start

### 1. Target Platform (`target-platform/`)

See [`target-platform/README.md`](target-platform/README.md) for full setup, accounts, breach points, and scenarios.

```bash
# Docker
cd target-platform
docker compose up --build

# Or local dev
cd target-platform/backend && python run.py
cd target-platform/frontend && npm run dev
```

- Plant UI: `http://localhost:8080` (Docker) or `http://localhost:5173` (local dev)
- Developer Mode: `/dev` (token: `arena-dev-token`)

### 2. Alert-Triage Agent (`agent/`)

See [`agent/README.md`](agent/README.md) for full documentation, adapters, and benchmark commands.

```bash
cd agent
python -m venv .venv
# Windows: .venv\Scripts\activate  |  Linux/macOS: source .venv/bin/activate
pip install -e ".[all]"
pytest
```
