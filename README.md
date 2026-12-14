# Clam

Clam is a desktop password manager for storing and managing credentials in an encrypted local vault. Its architecture keeps authentication, encryption, decryption, search and data management on the user's machine, without relying on an account, internet connection, remote server or cloud service.

Clam consists of a graphical desktop application built with Tauri and a traditional Rust command-line application. Both interfaces use the same Rust engine and vault format. The CLI executes individual commands and exits without requiring a graphical environment or an interactive terminal interface.

## Main goals

- **Local independence:** no mandatory network access, telemetry or external authentication service at runtime.
- **Secure storage:** a custom, documented encrypted file format built using established cryptographic algorithms rather than custom cryptography.
- **Flexible authentication:** support for a master password, login key files and compatible physical security keys.
- **Data ownership:** users retain control over their vaults, backups and imported or exported credentials.
- **Resilience:** recovery of as many authentic records as possible from a damaged vault without modifying the original file.
- **Usability:** a convenient graphical interface and a lightweight, script-friendly CLI.

## Initial functionality goals

- Create, open and lock encrypted vaults.
- Add, edit, delete and search credential entries.
- Encrypt and decrypt vault contents.
- Generate secure random passwords.
- Create and restore encrypted backups.
- Verify vault integrity and recover authenticated records from damaged files.
- Unlock vaults using master passwords, key files and compatible physical security keys.

## Additional feature ideas

- Password strength and reuse auditing.
- Local TOTP authentication code generation.
- Password history and a trash bin for deleted entries.
- Encrypted file attachments.
- Secure passphrase generation.
- Multiple vaults and custom entry types.
- Encrypted activity history.
- Optional emergency recovery keys.

## File naming

| Extension | Purpose                                 | Example         |
| --------- | --------------------------------------- | --------------- |
| `.clmv`   | Native encrypted Clam vault             | `personal.clmv` |
| `.clmk`   | Secret key file used for authentication | `personal.clmk` |

Clam identifies its file types using internal format signatures and validation, rather than relying solely on file extensions.

## Scope and limitations

Clam is not a cloud service, browser extension or online identity provider. Its security model focuses on protecting stored credentials, including vault files stolen while locked. It does not guarantee protection against malware, keyloggers or an attacker controlling an unlocked computer. File recovery cannot reconstruct information that has been completely destroyed without surviving redundancy or backups.

## Project documentation

- [Architecture](docs/architecture.md) - describes the structure of the application, the relationship between the shared Rust engine and the two user interfaces, the technology stack and the general organization of the `.clmv` vault format. It also defines the responsibilities of the GUI, CLI and logic teams and how their work fits together.
- [Algorithms and technical choices](docs/algorithms.md) - explains the cryptographic algorithms and supporting technologies behind Clam, including password-based key derivation, authenticated encryption, key management, secure randomness, key-file and hardware-key authentication, serialization and damaged-file recovery. It outlines why these technologies suit an offline password manager and identifies relevant Rust libraries.

These documents describe Clam's design baseline. The project is in early development; implementation details and security properties remain subject to testing and review.
