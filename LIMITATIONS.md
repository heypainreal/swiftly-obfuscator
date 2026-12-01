# Swiftly — Limitations and Safety Notes

Swiftly is an **AST-level obfuscator**, not a compiler plugin and not a
replacement for server-side secret storage. Read this file before shipping a
build made with it.

## What Swiftly does safely

- Renames declarations when **every declaration with that name** is safe to
  rename. A single `Codable` property, `@objc` member, `dynamic` member,
  override, public/open declaration (with `--ignore-public`), or external
  supertype protects the whole name.
- Skips declarations whose names are also used as string literals. This covers
  `NSClassFromString`, `NSSelectorFromString`, KVC keys, notification names and
  similar implicit references.
- Scans `.storyboard`, `.xib` and `.nib` files for `customClass`, `selector` and
  `property` references and protects those names.
- Rewrites synthesized memberwise-initializer labels when the corresponding
  struct properties are renamed.
- Preserves `Codable` stored properties, `CodingKey` types/cases, and case names
  of `Codable` enums without raw values.
- Keeps both sides of `override`/protocol requirements consistent by using a
  single name-based map, and stays away from members of types that inherit from
  anything outside the project.
- Detects floating-point contexts and refuses to apply integer MBA/blinding
  transforms there.
- Skips `@inlinable`, `@_transparent`, `StaticString`, `os_log` and macro /
  attribute string contexts.
- Restricts the VM stage to operands whose fixed-width integer type can be
  proven, and preserves trapping vs. wrapping semantics.
- Only rewrites control flow when no local declaration, conditional
  compilation, `defer`, `break`, `continue`, `throw` or `yield` can change
  meaning.
- Writes files atomically and creates a timestamped backup before modifying
  anything.

## Known limitations

1. **No type checker.** Swiftly does not resolve expressions like a compiler.
   It is deliberately conservative, which means some declarations are left
   unrenamed. If a name collides with an external API that is not in the
   built-in denylist, use `--ignore-names` or `--ignore-public`.
2. **Public/open API is renamed unless `--ignore-public` is used.** For
   libraries, SDKs and binary frameworks, always pass `--ignore-public`. For
   multi-module apps, also check `--ignore-targets`.
3. **String-based reflection is protected only by exact strings.** Dynamically
   constructed names (`"My" + "Class"`) cannot be detected. Use
   `--ignore-names` for those classes.
4. **Storyboard coverage is best-effort.** Swiftly scans XML attributes, not the
   binary nib format. Classes referenced from compiled `.nib` files or from
   server-provided configuration need manual protection.
5. **Macros and generated code.** Swift macros that expand to declarations or
   that consume string literals are not expanded by Swiftly. Such files are
   usually best excluded with `--ignore-targets` or `--ignore-names`.
6. **Runtime guards need an entry point.** Anti-debug, integrity and watermark
   probes are injected into known lifecycle methods (`main`,
   `applicationDidFinishLaunching`, `scene(_:willConnectTo:options:)`,
   SwiftUI `App.body`, `viewDidLoad`) or into the function named by
   `--entrypoint`. If no entry point is found, Swiftly prints a warning and the
   probes remain dormant.
7. **Runtime guards are deterrence, not a security boundary.** A determined
   attacker can patch them out. False positives are possible under unusual
   debuggers, jailbreak environments or security tooling. `--profile maximum`
   defaults to `--anti-debug-reaction terminate`; use `report` while testing.
8. **Watermarks are provenance tags.** The encrypted source representation is
   not a secret, and the binary marker intentionally contains a recoverable
   identifier so `swiftly extract-watermark` works. Do not embed secrets in a
   watermark.
9. **The VM is not a full bytecode compiler.** It virtualizes conservative
   integer operations only. It is not a replacement for a real virtual machine
   obfuscator.
10. **Function splitting/merging is experimental.** `FunctionSplitter` and
    `FunctionMerger` are not wired into the CLI. The current implementation is
    suitable for experimentation only.
11. **Darwin-only hardening.** Anti-debug, Mach-O integrity and jailbreak checks
    are compiled only for Darwin. On other platforms they are no-ops.
12. **Obfuscation is not encryption.** Keys and bytecode are embedded in the
    binary. String encryption only removes cleartext from `__cstring`; it does
    not make a secret recoverable only by the app.
13. **Performance and binary size.** Maximum profile can increase compile times
    and binary size substantially (the VM interpreter is emitted per file that
    needs it). Measure on a release build.
14. **Swift package manifests and `Tests/` are skipped** by the directory
    provider. If you need to obfuscate tests, use a copy and an explicit file
    list.

## Recommended release checklist

1. Commit or stash your work. Swiftly also creates `swiftly-backups/`.
2. Run `swiftly obfuscate --project-file ... --profile maximum --seed <int>
   --ignore-public --verbose`.
3. Build the project in the same configuration you ship.
4. Run your test suite and a smoke test on a device.
5. Check `strings <binary> | grep <secret>` for the values you expect to be
   hidden.
6. Keep `swiftly-output/` out of version control; it contains the deobfuscation
   map.
7. Restore with `swiftly restore --backup swiftly-backups/<timestamp>` if
   anything goes wrong.
