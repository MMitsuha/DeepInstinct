<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="DeepInstinct — Pre-entry TLS callback allocation PoC for EDR study" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

![C++](https://img.shields.io/badge/C%2B%2B-MSVC%20v143-F43F5E?style=flat-square&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20x86%20%7C%20x64-E11D48?style=flat-square)
![Research](https://img.shields.io/badge/Topic-Security%20Research-D97706?style=flat-square)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)](LICENSE.txt)

<p>
  <strong>A Windows PE TLS-callback proof-of-concept studying pre-entry memory allocation behavior</strong><br>
  Demonstrates how a PE Thread Local Storage (TLS) callback executes before <code>main()</code> to pre-allocate an executable region for deferred payload execution.
</p>

<p>
  <a href="#mechanism-overview">Mechanism Overview</a> ·
  <a href="#execution-flow">Execution Flow</a> ·
  <a href="#components">Components</a> ·
  <a href="#build-notes">Build Notes</a> ·
  <a href="#project-structure">Project Structure</a>
</p>

</div>

> [!CAUTION]
> **Security Research & Educational Disclaimer**: This repository is archived strictly for **defensive security research, detection engineering, and educational analysis** of Windows PE loader / TLS callback mechanics in **isolated test environments**. Do not deploy or run this code on production systems or environments without explicit authorization.

---

## Mechanism Overview

On Windows, callbacks registered in the PE TLS directory (`IMAGE_DIRECTORY_ENTRY_TLS`) are invoked by `ntdll` during process initialization **before** the executable's normal entry point (`main` / CRT startup) runs. This PoC splits memory allocation and payload invocation across that loader boundary:

1. **Executable `.data` Section**: `DeepInstinct/DeepInstinct.cpp` marks the `.data` section as read/write/execute via `#pragma comment(linker, "/section:.data,RWE")` and stores the precompiled `Shellcode` helper in `unsigned char data[3072]`.
2. **TLS Directory Registration**: Linker directives force inclusion of `_tls_used` (`__tls_used` on x86) and register `tls_callback_func` in `.CRT$XLF` pointing to `data + 0x430`.
3. **Pre-Entry Allocation (`Shellcode/Shellcode.cpp`)**: Before `main()` runs, the Windows loader invokes the TLS callback, which resolves `LoadLibraryA`, `VirtualAlloc`, and `MessageBoxA` dynamically via `lazy_importer`, allocates `90000` bytes of `PAGE_EXECUTE_READWRITE` memory at fixed base address `0x190000000`, and displays a proof-of-concept `MessageBoxA` if the allocation matches `0x190000000`.
4. **Deferred Execution in `main()`**: When `main()` executes, it avoids calling `VirtualAlloc` directly—instead copying `shellcode` (`83714` bytes) into `(PVOID)0x190000000`, invoking it, logging progress via `spdlog`, and releasing the buffer with `VirtualFree(buffer, 0, MEM_RELEASE)`.

---

## Execution Flow

```mermaid
sequenceDiagram
    participant Loader as "Windows PE Loader (ntdll)"
    participant TLS as "tls_callback_func (data + 0x430 in .data RWE)"
    participant Main as "DeepInstinct :: main()"

    Loader->>TLS: Invoke .CRT$XLF TLS callback (before EP)
    TLS->>TLS: LI_FN(LoadLibraryA)("User32.dll")
    TLS->>TLS: LI_FN(VirtualAlloc)(0x190000000, 90000, RWX)
    TLS->>TLS: Show PoC MessageBoxA on fixed-address match
    TLS-->>Loader: Return from TLS callback
    Loader->>Main: Transfer control to CRT / main()
    Main->>Main: memcpy(0x190000000, shellcode, 83714)
    Main->>Main: Invoke ((int(*)())0x190000000)()
    Main->>Main: VirtualFree(0x190000000, 0, MEM_RELEASE)
```

---

## Components

| Project | Source | Role & Key Compiler/Linker Settings |
| --- | --- | --- |
| **`Shellcode`** | `Shellcode/Shellcode.cpp` | Standalone position-independent TLS callback helper (`VOID NTAPI main(PVOID, DWORD, PVOID)`). Uses MSVC `v143` (C++20, Release), merges `.data`, `.rdata`, and `.pdata` into `.text` with `/align:512`, disables default libraries (`/NODEFAULTLIB`), exceptions, `/GS`, ASLR, and DEP, and resolves Win32 APIs through `lazy_importer`. |
| **`DeepInstinct`** | `DeepInstinct/DeepInstinct.cpp` | Host console PoC (`v143`, static runtime `/MT`, static vcpkg `spdlog`). Marks `.data` as `RWE`, wires `.CRT$XLF` to `data + 0x430`, embeds `data[3072]` and `shellcode[83714]`, and executes the payload from the pre-allocated `0x190000000` region. |

---

## Build Notes

### Prerequisites

- **Windows** (isolated lab VM) with **Visual Studio 2022** (`v143` toolset)
- **vcpkg** with static triplets enabled (`VcpkgUseStatic = true`) providing:
  - `spdlog` (used by `DeepInstinct`)
  - `lazy-importer` (used by `Shellcode`)

### Building the Solution

Open `DeepInstinct.sln` in Visual Studio 2022 or build via MSBuild:

```powershell
msbuild /m /p:Configuration=Release /p:Platform=x64 DeepInstinct.sln
```

> [!NOTE]
> The embedded `data[3072]` byte array and `0x430` entry offset in `DeepInstinct/DeepInstinct.cpp` correspond to a prebuilt x64 image of the `Shellcode` project. If `Shellcode/Shellcode.cpp` is modified and rebuilt, regenerate the byte array and update the callback offset accordingly.

---

## Project Structure

```text
DeepInstinct/
├── DeepInstinct/
│   ├── DeepInstinct.cpp        # Host executable with RWE .data, .CRT$XLF TLS callback & runner
│   └── DeepInstinct.vcxproj
├── Shellcode/
│   ├── Shellcode.cpp           # lazy_importer TLS callback helper pre-allocating 0x190000000
│   └── Shellcode.vcxproj
├── DeepInstinct.sln            # Visual Studio 2022 solution
└── LICENSE.txt                 # AGPL-3.0 license
```

---

## License

Licensed under the [GNU Affero General Public License v3.0](LICENSE.txt).
