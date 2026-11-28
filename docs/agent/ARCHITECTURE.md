# Architecture log: BlackboxFX

This file has two parts. "Current map" describes the system as it is now; edit it in place when the system changes. "Decision log" records each architectural decision; it is append-only. Rules: `CLAUDE.md`, section "Agent harness".

## Current map

Last checked: 2026-11-27, against `claude/blackboxfx-engine` at `0651988`.

**Purpose.** An "everything" effects processor that will run as custom firmware on the M-VAVE ANN BlackBox. Today it runs on a computer. Also BlackboxFX Control, a browser app that drives the stock pedal over USB or Bluetooth.

**State.** `main` has only `.gitignore`. All code is on branch `claude/blackboxfx-engine` (2026-10-21). This map describes that branch.

**Stack.** C engine (CMake), C host CLI with WAV I/O, JavaScript control app (Node tests and e2e), Python probe.

| Path (on `claude/blackboxfx-engine`) | What it is |
|---|---|
| `include/bfx.h`, `src/` | Engine: `engine.c` and modules `character.c`, `movement.c`, `cloud.c` (granular), `tape.c`, `space.c` (FDN reverb), `looper.c`. |
| `host/` | `bfx` CLI: render presets on WAV files (`bfx_cli.c`, `wav.c`). |
| `tests/test_engine.c` | Engine tests. |
| `control/` | BlackboxFX Control web app (`engine.js`, `protocol.js`, `transport.js`) and tests (`engine.test.mjs`, `protocol.test.mjs`, `ui.e2e.mjs`). |
| `tools/probe/blackbox_probe.py` | Read-only probe of the pedal. |
| `docs/HARDWARE.md` | Why the engine is not on the device yet. |

**Signal chain.** in -> LOOPER (pre, optional) -> CHARACTER -> MOVEMENT -> CLOUD -> TAPE -> SPACE -> LOOPER (post, optional) -> MIX -> out.

**Boundaries.** The control app makes live changes only. It never touches firmware. The probe is read-only.

## Decision log

Add a decision with `scripts/agent/log.sh decision "<title>"`. To change a decision, add a new ADR and set the old status to `Superseded by ADR-NNN`. ADRs dated before 2026-11-27 were recorded on 2026-11-27 from the commit history.

### ADR-001 — 2026-10-21 — Run the engine on a computer before the pedal
- Status: Accepted
- Context: The BlackBox firmware layout is not fully known (see `docs/HARDWARE.md`).
- Decision: Write the engine in portable C with a desktop renderer and tests. Probe the pedal read-only.
- Consequences: No firmware is flashed. The port to the device is later work.
- Recorded: 2026-11-27, from the commit history and the README.

### ADR-002 — 2026-10-21 — Control the stock pedal live from the browser
- Status: Accepted
- Context: Users want new behaviour now, without custom firmware.
- Decision: BlackboxFX Control drives the stock effects over USB or Bluetooth: tempo-synced modulation, morphs, scenes, chain order.
- Consequences: Live changes only. Firmware is never touched.
- Recorded: 2026-11-27, from the commit history and the README.

### ADR-003 — 2026-11-27 — Adopt the LucidSoup agent harness v1
- Status: Accepted
- Context: Agent sessions started cold. Each session read the repo again and lost what earlier sessions learned.
- Decision: Add `docs/agent/MEMORY.md`, `docs/agent/ARCHITECTURE.md`, a SessionStart hook that loads them, a Stop hook that makes the agent log changed work, and `scripts/agent/log.sh`.
- Consequences: Each session that changes files adds a memory entry. Structural changes update the current map and add an ADR. `.claude/state/` is local and ignored by git.
