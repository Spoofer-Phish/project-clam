# Clam - High-level architecture

## 1. Application structure

Clam's architecture consists of one shared Rust engine and two independent user interfaces. Neither interface implements its own encryption or file parsing. Both use the same native vault files and core functionality.

```mermaid
flowchart TD
    CLI[CLI - Rust and Clap] --- CORE[Shared Rust core]
    GUI[Desktop - Tauri and TypeScript] --- CORE
    CORE --- CRYPTO[Encryption and authentication]
    CORE --- STORAGE[File format, storage and recovery]
    CORE --- SERVICES[Import, export and password utilities]
```

The CLI is a subcommand-based executable, usable without a GUI or desktop dependencies. The GUI uses Tauri's native Rust commands rather than a local HTTP server. The unlocked vault and encryption keys remain in Rust; the GUI receives only information it needs for the current operation.

## 2. Technology stack

| Area    | Technology                       | Why                                                       |
| ------- | -------------------------------- | --------------------------------------------------------- |
| Core    | Rust                             | Memory safety, native performance and reusable libraries  |
| Desktop | Tauri v2                         | Reuses the Rust core, supports native desktop integration |
| GUI     | React with TypeScript            | Type safety and reusable UI components                    |
| CLI     | Clap, rpassword                  | Subcommands, help text and hidden password prompts        |
| Testing | Rust tests, proptest, cargo-fuzz | Correctness, edge cases and malformed file testing        |

Clam targets Windows, Linux and macOS, with platform support subject to hardware-key testing and development capacity. The frontend framework and exact dependency versions remain open implementation details.

## 3. Vault concept

A `.clmv` file is a portable encrypted container. Its design includes a versioned header, public cryptographic parameters, an encrypted vault key, separately authenticated encrypted records and integrity metadata. Record contents such as titles, usernames, URLs, passwords and notes are encrypted.

Individual records make it possible to salvage intact data even when another portion of a file is damaged. An authenticated manifest detects missing or rearranged records during ordinary opening. Redundant critical metadata, safe file replacement and encrypted backups reduce the chance of permanent loss.

## 4. Team responsibilities

| Team  | Main responsibilities                                                                                                                                                         |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GUI   | User interface design, reusable components, Tauri integration, vault creation and unlocking, credential management, password utilities, authentication and recovery workflows |
| CLI   | Command structure, argument parsing, terminal output, error handling, shared engine integration, CLI testing and project coordination                                         |
| Logic | Shared Rust engine, cryptography, authentication, `.clmv` file format, credential management, storage, backups, import/export, password generation and corruption recovery    |

The three teams work in parallel using shared interfaces. The GUI and CLI teams develop against mock implementations while the logic team builds the core engine. Both interfaces integrate new functionality as it becomes available, without duplicating core logic.

Security-sensitive changes to cryptography, authentication, storage and recovery receive cross-review within the logic team. Shared interface decisions and integration testing involve all three teams.
