# Jarvis

An ambient personal AI agent that runs as one brain across Mac, iPhone, Apple Watch, and AirPods — one shared conversation thread that follows you between devices. Built solo in an intense ~30-day sprint, and still being extended.

> **Status:** Built and working locally; preparing for launch. This repo is a public overview — the source is private.

## What it is

Most assistants are stateless chat windows. Jarvis is an OS-level layer that remembers you, takes real actions on your behalf, and can extend itself with new capabilities over time.

- **One brain, many surfaces.** A single backend serves every device. Start a request on your Mac, continue it on AirPods, confirm it on your Watch — same thread, same context.
- **Self-building.** A Coder Agent reads the existing codebase, writes a new agent plus tests, runs them, and hot-reloads it into the running server. It has built several of its own features autonomously.
- **Encrypted agent-to-agent collaboration.** Two users' instances pair over end-to-end encryption through a zero-knowledge relay to coordinate calendars, gate interruptions, and co-sign each other's code commits — without either side exposing private data.
- **Privacy-first.** Local-first encrypted memory, on-device data, one-time granular permission grants.

## Architecture

**Backend (the brain)**
- Python + FastAPI server exposing a single HTTP surface for every client
- ~24 specialized agents under an orchestrator that routes each request to the right one
- Model routing across fast / smart / orchestration tiers depending on the task
- Encrypted local key-value store for memory and permissions

**Agents (selected)**
- **Orchestrator** — routes every request to the right agent
- **Memory** — encrypted local store of what Jarvis knows about you
- **Coder** — writes, tests, and deploys new agents into the running system
- **Vision** — reads the screen and live camera; gesture intent inference
- **Voice** — local speech-to-text (Whisper on Apple Silicon) + text-to-speech, ~⌥+Space round trip
- **Universal** — opens and controls Mac apps via the Accessibility API
- **Communication** — iMessage, Mail, Calendar, and Notes
- **Collaborate** — encrypted pairing and shared project memory between two instances

**Presence layer**
- Device registry, a unified cross-device conversation thread, and permission grants that propagate across devices once granted

**Surfaces**
- Mac (primary), iPhone (companion over a private tunnel), Apple Watch, AirPods, and a browser UI

## Stack

Python · FastAPI · Claude Agent SDK · local Whisper (Apple Silicon / Metal) · Next.js + Electron (overlay UI) · end-to-end encryption (Curve25519 + ChaCha20-Poly1305)

## Notes

Built and maintained solo. This overview is intentionally high-level; implementation details and source are private while the project is prepared for launch.
