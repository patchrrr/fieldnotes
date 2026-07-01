# Unpacking a Custom UPX Variant

**Sample:** `b5a3c...` (SHA256 truncated)  
**Tags:** packer, UPX, custom stub, x64

## Initial Static Look

The binary is 64-bit PE with high entropy in the first section (`.upx0`). Standard `UPX!` magic is absent; the stub has been modified to break automated unpackers.

## Entry Point Analysis

The entry point lands in a small stub that:
1. Pushes registers to stack
2. Calls a function that resolves `VirtualProtect` via PEB walk
3. Overwrites the first section with decrypted payload

The decryption loop is a simple XOR with a 4-byte key rotated every 0x1000 bytes. Key is derived from the timestamp field of the PE header.

## Unpacking Strategy

Set hardware breakpoint on write to the first section's virtual address. Run until hit. Dump the decrypted region. The OEP is a standard MSVC CRT entry with a recognizable `sub rsp, 0x28` prologue.

## Post-Unpack

The payload is a Cobalt Strike beacon with a modified config. Config is RC4-encrypted with a hardcoded 16-byte key at offset `0x1F000`. Decrypting reveals the C2 domain and a valid SSL certificate thumbprint.

## Indicators

| Type | Value |
|------|-------|
| C2 | `hxxps://cdn-updates[.]net` |
| User-Agent | `Mozilla/5.0 (Windows NT 10.0; Win64; x64)` |
| Sleep | 30000ms |

---
*Analyzed: 2026-06-15*
