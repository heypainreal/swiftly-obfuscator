# Security Policy

Swiftly is a source obfuscator and binary hardening helper. It is **not** a
sandbox, DRM system, or a guarantee that an attacker cannot reverse engineer an
application.

## Reporting a vulnerability

Open a private security advisory on GitHub or contact **heypain** on Telegram
([@heypaintech](https://t.me/heypaintech)). Please include:

- the Swiftly version (`swiftly --version`),
- the command line used,
- a minimal source sample that reproduces the issue,
- the compiler/Xcode version and target platform.

## Scope

Issues in scope:

- generated code that fails to compile or changes program semantics,
- source-file corruption or data loss,
- incorrect handling of `Codable`, Objective-C, KVC, storyboards or public API,
- bypasses that make the documented protection layers no-ops.

Out of scope:

- the fact that a determined attacker can patch runtime checks,
- secrets stored in the app bundle,
- vulnerabilities in the user's own code.

## Operational guidance

- Keep `swiftly-output/` and `swiftly-backups/` private; the conversion map
  contains the original names.
- Use `--ignore-public` for libraries and frameworks.
- Test with `--anti-debug-reaction report` before enabling `terminate`.
- Runtime guards are deterrence; keep server-side authorization and secret
  storage where they belong — on the server.
