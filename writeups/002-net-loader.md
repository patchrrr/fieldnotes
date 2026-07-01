# Tracing a .NET Stealer Loader

**Sample:** `e7f21...`  
**Tags:** .NET, loader, stealer, dnSpy, deobfuscation

## Overview

A 32-bit .NET executable that acts as a stage-1 loader for a RedLine stealer variant. The assembly is heavily obfuscated with control flow flattening and string encryption.

## Reversing the Loader

Opened in dnSpy. The entry class is `Program` with a single `Main` that delegates to `Stage2.Init()`.

`Stage2.Init()` does the following:
1. Reads an embedded resource named `__X` (base64-like, but custom alphabet)
2. Decodes it using a hardcoded substitution table
3. GZip decompresses the result
4. Loads the assembly via `Assembly.Load`
5. Invokes the entry point with reflection

## String Decryption

Strings are stored in a large `byte[]` array and decrypted via AES-256-CBC. The key is the MD5 hash of the current process name concatenated with the string `"_salt"`. This is trivial to replicate once the logic is identified.

## Payload Behavior

The loaded assembly is a standard RedLine stealer with the following targets:
- Browser cookies (Chromium-based, Firefox)
- Discord tokens from LevelDB
- Cryptocurrency wallets (Exodus, Atomic, MetaMask)
- System information (screenshot, country, IP)

Exfiltration is via a Telegram bot API with a hardcoded bot token.

## IOCs

| Type | Value |
|------|-------|
| Telegram Bot | `718xxxxxxx:AAH...` |
| C2 Channel | `@redline_logs_bot` |
| Mutex | `RedLineMutex_2026` |

---
*Analyzed: 2026-06-22*
