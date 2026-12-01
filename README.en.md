<div align="center">

# ⚡ Swiftly

### Swift source obfuscator & binary hardening engine

**Author: [heypain](https://t.me/heypaintech)** · Telegram: **[@heypaintech](https://t.me/heypaintech)**

![Version](https://img.shields.io/badge/version-1.0.0-5B8DEF)
![macOS](https://img.shields.io/badge/macOS-12%2B-111111?logo=apple)
![Architecture](https://img.shields.io/badge/arch-x86__64%20%7C%20arm64-6E56CF)
![Swift](https://img.shields.io/badge/Swift-5.9%2B-F05138?logo=swift)
![Status](https://img.shields.io/badge/status-release-2EA043)

**[Русский](README.md) · English**

**A compiled, signed build — no source code in this repository.**

</div>

---

## Download

| Package | What it is | Download |
| :--- | :--- | :--- |
| **Swiftly CLI** | Universal macOS binary + docs | [**swiftly-1.0.0-macos.zip**](https://github.com/heypainreal/swiftly-obfuscator/releases/latest/download/swiftly-1.0.0-macos.zip) |
| **Swiftly.app** | App bundle with `CFBundleIdentifier = com.heypain.swiftly` | [**Swiftly-1.0.0-macos.app.zip**](https://github.com/heypainreal/swiftly-obfuscator/releases/latest/download/Swiftly-1.0.0-macos.app.zip) |

Both packages contain a **universal binary** built for:

```text
x86_64  (Intel)
arm64   (Apple Silicon)
```

Minimum macOS: **12.0**.

### SHA-256

```text
1dab085a3e2005d3ae953d2ec3f578b734b4cf9135093584972e9742e01d5859  swiftly-1.0.0-macos.zip
ae678c9e593befc1c5a0133797fd008b41551124ca8c2712606244e3e809924e  Swiftly-1.0.0-macos.app.zip
```

Verify on macOS:

```bash
shasum -a 256 swiftly-1.0.0-macos.zip
```

---

## What is Swiftly?

Swiftly is a **Swift source obfuscator and binary hardening helper** for macOS
developers. It rewrites Swift sources before compilation:

- renames project declarations;
- encrypts string literals;
- applies Mixed Boolean-Arithmetic (MBA) to proven integer operations;
- blinds integer constants;
- flattens eligible control flow into state machines;
- routes selected calls through indirect trampolines;
- optionally virtualizes safe integer operations into custom bytecode;
- injects watermark, honeypot and runtime anti-tamper probes;
- can harden Xcode build settings for release builds.

It is **not** a packer, not a DRM system and not a server-side security
boundary. See [LIMITATIONS.md](LIMITATIONS.md).

---

## Install

### CLI

```bash
unzip swiftly-1.0.0-macos.zip
cd swiftly
sudo install -m 755 swiftly /usr/local/bin/swiftly
swiftly --version
```

### App bundle

```bash
unzip Swiftly-1.0.0-macos.app.zip
open Swiftly.app
```

The `.app` is a background wrapper; the actual command is:

```bash
Swiftly.app/Contents/MacOS/swiftly --help
```

Bundle ID:

```text
com.heypain.swiftly
```

---

## Quick start

### Xcode project

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --seed 42 \
  --ignore-public \
  --verbose
```

### Swift package or directory

```bash
swiftly obfuscate \
  --project-file ./MyPackage \
  --profile balanced \
  --seed 42 \
  --ignore-public \
  --verbose
```

After obfuscation:

1. build the project in Xcode / SwiftPM;
2. run your test suite;
3. verify with `strings`, `nm`, `otool`;
4. ship the build.

Swiftly creates a backup before touching anything:

```text
swiftly-backups/<timestamp>/manifest.txt
swiftly-output/<scheme>_<date>.txt
```

Restore:

```bash
swiftly restore --backup swiftly-backups/20260101-120000
```

Keep `swiftly-output/` private — it contains the deobfuscation map.

---

## Profiles

| Profile | Layers |
| :--- | :--- |
| **fast** | Symbol renaming + string encryption |
| **balanced** | fast + MBA + trampolines + anti-debug |
| **maximum** | balanced + control-flow flattening + constant blinding + honeypots + integrity checks + ghost decoys + VM virtualization |

`maximum` enables anti-debug termination by default. Use `report` while
developing:

```bash
--anti-debug-reaction report
```

---

## Examples

### Dry run

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --dry-run
```

Nothing is written.

### Reproducible build

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --seed 123456
```

The same seed produces the same sources and conversion map.

### Ignore names and strings

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --ignore-names "AppDelegate,SceneDelegate" \
  --ignore-strings "com.apple.security"
```

### Force a runtime entry point

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --entrypoint applicationDidFinishLaunching
```

### Watermark

```bash
swiftly obfuscate \
  --project-file MyApp.xcodeproj \
  --scheme MyApp \
  --profile maximum \
  --watermark "LICENSE-ACME-2026-0192"
```

Extract:

```bash
swiftly extract-watermark --path MyApp.app/MyApp
```

### Deobfuscate a crash log

```bash
swiftly deobfuscate \
  --crash-file crash.txt \
  --conversion-map swiftly-output/MyApp_2026-01-01_12-00-00.txt
```

### Harden build settings

```bash
swiftly harden --project-file MyApp.xcodeproj --reflection-mode safe
```

---

## Terminal experience

Swiftly prints a live progress bar with:

- current file;
- `N/M` index;
- percentage;
- elapsed time;
- ETA;
- per-file notes: `strings`, `CFF`, `MBA`, `VM`, `bootstrap`;
- final summary with counts, backup and conversion-map paths.

Use:

```bash
--no-color       # CI logs
--no-progress    # no live bar
--verbose        # detailed log
```

---

## CLI reference

```text
swiftly obfuscate       Obfuscate a project or directory
swiftly deobfuscate     Map crash-log symbols back to original names
swiftly extract-watermark
swiftly restore         Restore a backup
swiftly harden          Add reflection/symbol-stripping build settings
swiftly --version
```

Key options:

| Option | Description |
| :--- | :--- |
| `-p, --project-file` | `.xcodeproj`, `.xcworkspace`, package directory or `.swift` file |
| `-s, --scheme` | Scheme for Xcode projects |
| `--profile` | `fast`, `balanced`, `maximum` |
| `--seed` | Deterministic 64-bit seed |
| `--ignore-public` | Keep `public`/`open` declarations |
| `-t, --ignore-targets` | Targets to skip |
| `-n, --ignore-names` | Symbol names to keep |
| `--encrypt-strings` | Encrypt string literals |
| `--ignore-strings` | Strings to keep clear |
| `--flatten-control-flow` | State-machine transformation |
| `--mba` | Mixed Boolean-Arithmetic |
| `--blind-constants` | Integer constant blinding |
| `--trampolines` | Indirect call dispatchers |
| `--honeypots` | Decoy security routines |
| `--vm` / `--virtualize` | Integer VM virtualization |
| `--watermark` | Provenance tag |
| `--integrity-check` | Mach-O / breakpoint checks |
| `--anti-debug` | Debugger/hook checks |
| `--anti-debug-reaction` | `report` or `terminate` |
| `--entrypoint` | Runtime bootstrap function |
| `--ghost-classes` | Synthetic decoy classes |
| `--junk-code` | Ghost decoys preset |
| `--strip-reflection` | Harden `.pbxproj` |
| `--reflection-mode` | `safe`, `aggressive`, `disabled` |
| `--homoglyphs` | Unicode homoglyph names |
| `-d, --dry-run` | Analyze only |
| `-v, --verbose` | Detailed logs |
| `--no-color` | Disable ANSI colors |
| `--no-progress` | Disable live progress |

---

## What it protects against

| Layer | Reduces |
| :--- | :--- |
| Symbol renaming | Class-dump, symbol search, API discovery |
| String encryption | Plaintext `strings` in Mach-O |
| Control-flow flattening | Linear disassembly, CFG recovery |
| MBA | Pattern matching and simple decompilation |
| Constant blinding | Magic-number searches |
| Trampolines | Direct xref/call-graph reconstruction |
| Anti-debug / hooks | LLDB, Frida, Substrate attachment |
| Integrity checks | Patching and inline hooks |
| Ghost decoys | Automatic class/type discovery |
| VM virtualization | Native machine-code decompilation |
| Watermark | Leak provenance and attribution |

**Reality check:** client-side protection can always be defeated with enough
time and resources. Swiftly raises the cost; it does not make an app
unbreakable. Secrets belong on the server.

---

## Requirements

- macOS 12+
- Xcode 15+ / Swift 5.9+ for Xcode projects
- `xcodebuild` for `.xcodeproj` / `.xcworkspace`
- Intel or Apple Silicon

For libraries and binary frameworks use `--ignore-public`.

---

## Security & limitations

- Read [**LIMITATIONS.md**](LIMITATIONS.md) before shipping.
- Keep `swiftly-output/` and `swiftly-backups/` private.
- Do not ship dSYMs.
- Use short-lived server-side tokens instead of long-lived embedded secrets.
- Test with `--anti-debug-reaction report` before `terminate`.

---

## Author

**heypain**

- Telegram: [@heypaintech](https://t.me/heypaintech)
- Copyright © 2026 heypain. All rights reserved.

Built with love for the Swift community.

---

## License

See [LICENSE](LICENSE) in the downloaded package.

For commercial licensing, support or custom work, contact
[@heypaintech](https://t.me/heypaintech).
