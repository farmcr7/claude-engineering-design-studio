---
name: rust-tauri-engineering
description: Builds secure, maintainable Rust and Tauri desktop applications, including command boundaries, frontend integration, packaging, permissions, and platform behavior.
---
# Rust & Tauri Engineering

Keep core business logic independent of Tauri commands where practical. Treat commands as a narrow IPC boundary with validated inputs and structured outputs. Keep frontend and backend state ownership explicit; use typed errors and safe user-facing messages.

Respect Rust ownership and borrowing, avoid unnecessary cloning, use Result for recoverable failures, and do not block async runtimes. Bound concurrency and validate filesystem paths. Apply least privilege to Tauri capabilities, expose only required commands, and review CSP, shell permissions, asset scopes, and external URL handling.

Never execute arbitrary shell commands from untrusted input. Test target platforms and document packaging, signing, update, and rollback assumptions.
