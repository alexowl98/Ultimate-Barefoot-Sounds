# Ultimate Barefoot Sounds 1.0.5

Barefoot footstep replacement for Crimson Desert.

## Build

Windows x64, Python 3 and Zig 0.14.1 are required.

```powershell
./build.ps1 -Zig C:/path/to/zig.exe
```

The installable archive is written to dist/Ultimate_Barefoot_Sounds_1.0.5.zip.
Import it into DMM. Enable ASI loading for the mod.

src/ contains the runtime and bank embedding declarations; banks/ contains
15 ready-to-embed Wwise banks. package/ contains the DMM configuration.
The build uses these banks directly; audio conversion tools are not required.
To change the audio, supply compatible replacement banks while preserving
the bank and event identifiers referenced by src/generated_banks.h.

MinHook and HDE license notices are in LICENSES/MinHook-LICENSE.txt.
