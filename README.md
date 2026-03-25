# WL-GAMBIT
A Lawful Red-Team DevSecOps Lab built for high-throughput, containerized security research.
# 🐺 WL-GAMBIT: Lawful Red-Team & DevSecOps Lab
**Architected by Webba Lake | Detroit, MI**

> *"I dictate the high-level OPSEC architecture; AI lays the bricks."*

WL-GAMBIT is a legal-first, high-throughput security research scaffold. Built via "vibe coding" with Gemini, this architecture replaces brittle ad-hoc scripts with a programmatic, containerized DevSecOps environment designed for safety, speed, and strict compliance.

## 🛡️ Core Architecture

Unlike traditional security labs that rely on vulnerable plaintext files and manual scope checking, WL-GAMBIT enforces security at the foundational level:

* **Ephemeral OS Keychains:** Zero plaintext `.env` files. All API keys and secrets are routed directly to the host OS native keychain (Windows Credential Manager / Linux Secret Service) via `credstore.py`.
* **Fail-Closed Authorization Gates:** The framework inherently refuses to execute. Scanners (like our async Nmap wrappers) cannot fire unless the target is explicitly validated against a strict, programmatic allowlist (`authz.py`). 
* **Headless-First Design:** Heavyweight desktop GUIs are replaced with a lightweight, asynchronous FastAPI backend, allowing for remote execution from mobile or isolated terminals.
* **Dynamic Concurrency:** Bounded ThreadPool heuristics automatically scale to `$CPU * 4` (capped at 64 workers) to maximize network-bound throughput without crashing the host.

## 🧪 Next Phase: Project 'Crystal Lake'
Currently architecting **Crystal Lake**—an offline, Adamantium-grade quarantine pipeline. Suspicious payloads will be routed into a completely air-gapped Docker container (`--network none`) for zero-trust text extraction and hashing before being permanently purged. 

## ⚙️ Tech Stack Foundation
* **Core:** Python 3.11+, FastAPI, Pydantic
* **Security:** Keyring, Cryptography
* **Environment:** Docker, One-Shot Python `venv` Bootstrapping

---
*Built in Detroit. Vibe coded for the future.* 👑💎
