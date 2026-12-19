# Security Policy

## Supported Versions

| Version | Supported |
| ------- | --------- |
| `0.1.0` (current public release) | Security fixes in upcoming `2.0.0` |
| `2.0.0` (pre-release) | Active |

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Email **security@lunarwerx.com** (or contact LunarWerx LLC through [rbt.lunarwerx.com/business](https://rbt.lunarwerx.com/business)) with:

- The rbittorrent version and operating system (Windows, Linux, or macOS).
- Steps to reproduce or a minimal proof of concept.
- Any relevant logs (with private tracker URLs, passkeys, passwords, and API tokens removed).

We will acknowledge your report within 3 business days and coordinate a fix before public disclosure.

## Verifying Official Downloads

Every official Windows installer is Authenticode-signed by **LUNARWERX LLC** (Azure Artifact Signing). Linux and macOS update payloads are verified with minisign key ID `96BFF1F79F525D77`. Always verify SHA-256 checksums against `SHA256SUMS` published on the [Releases page](https://github.com/LunarWerxs/rbittorrent/releases).
