# Etap 4 — Options Özellik Listesi (bellek düzeyi, SS analizsiz)

**Yöntem:** V3.4 `objects class=BoolProperty` + `peek addr+0x38` (değer baytı).

**Bulunan özellikler ve güncel değerleri:**

| Özellik | Bellek adresi (bu süreç) | Değer |
|---|---|---|
| LockToSerialNumber | 0x7ffffe8b4600 | No |
| MemoryProtection | 0x7ffffe8b4600 | Yes |
| ImportProtection | 0x7ffffe8b4600 | Yes |
| ResourceProtection | 0x7ffffe8b4600 | Yes |
| PackOutputFile | 0x7ffffe8b4600 | Yes |
| VirtualizationTools | 0x7ffffe8b4600 | No |
| StripDebugInfo | 0x7ffffe8b4600 | Yes |
| StripRelocations | 0x7ffffe8b4600 | No |
| ShadowStackCompatible | 0x7ffffe8b4600 | No |
| ExcludedFromProtection | 0x7ffffe8b4600 | No |
| ExcludedFromPacking | 0x7ffffe8b4600 | No |
| Readable | 0x7ffffe8b4600 | No |
| Writable | 0x7ffffe8b4600 | No |
| Executable | 0x7ffffe8b4600 | No |
| Shared | 0x7ffffe8b4600 | No |
| Discardable | 0x7ffffe8b4600 | No |
| NotPaged | 0x7ffffe8b4600 | No |
| Blocked | 0x7ffffe8b4600 | No |

- Yes olanlar: **['MemoryProtection', 'ImportProtection', 'ResourceProtection', 'PackOutputFile', 'StripDebugInfo']**
- No olanlar: **['LockToSerialNumber', 'VirtualizationTools', 'StripRelocations', 'ShadowStackCompatible', 'ExcludedFromProtection', 'ExcludedFromPacking', 'Readable', 'Writable', 'Executable', 'Shared', 'Discardable', 'NotPaged', 'Blocked']**

Kanıt SS: `ss_temiz/etap4_secenek_listesi.png`.
