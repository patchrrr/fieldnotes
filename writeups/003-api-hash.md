# Reversing an API Hashing Scheme

**Sample:** `a1c9d...`  
**Tags:** api hashing, ror13, shellcode, x86

## The Problem

The binary resolves all Win32 APIs via a custom hashing function. No import table. No strings. Static analysis is blind without understanding the hash algorithm.

## The Hash Function

Located at `0x401200`. Pseudocode:

```c
uint32_t hash(const char *name) {
    uint32_t h = 0;
    while (*name) {
        h = ((h >> 13) | (h << 19)) + *name;  // ROR13 + add
        name++;
    }
    return h;
}
```

This is a standard ROR13 hash, common in shellcode and malware. The hash table is built at runtime by walking the PEB and hashing every exported name from `kernel32.dll` and `ntdll.dll`.

## Building the Lookup Table

A Python script that replicates the hash and brute-forces common API names:

```python
def ror13(val):
    return ((val >> 13) | (val << 19)) & 0xFFFFFFFF

def hash_api(name):
    h = 0
    for c in name:
        h = ror13(h) + ord(c)
    return h & 0xFFFFFFFF

apis = ["VirtualAlloc", "VirtualProtect", "CreateThread", "LoadLibraryA", ...]
for api in apis:
    print(f"{hash_api(api):08X} -> {api}")
```

## Results

| Hash | API |
|------|-----|
| `0xE553A458` | `VirtualAlloc` |
| `0xC929E63B` | `VirtualProtect` |
| `0xB3415AAD` | `CreateThread` |
| `0x8A8B4036` | `LoadLibraryA` |

With the table mapped, the rest of the binary becomes readable. The payload is a reflective DLL injector with process hollowing targeting `explorer.exe`.

---
*Analyzed: 2026-06-28*
