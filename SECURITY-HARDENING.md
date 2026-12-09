# Security hardening backlog

Initial review of Momiji v153.8.0esr-mj, source repository `aobaharuki2005/firefox`, commit `8f4872839940b4935b285afa0e8e567a91659254`. These are defensive hardening tasks, not evidence of malware. Verify each against the actual target revision before editing. Do not merge without compatibility tests.

| ID | Priority | Source location | Fixer task and acceptance criteria |
|---|---|---|---|
| SEC-01 | High | `.github/workflows/build-momiji.conf.sh` | Investigate global sandbox disablement; enable sandbox on supported OS versions, test content/media/socket processes and fail closed where feasible. Document unsupported versions. |
| SEC-02 | High | `browser/app/profile/firefox.js`, build configuration | Restore upstream extension and language pack signature enforcement; test rejection of unsigned add-ons. |
| SEC-03 | High | `.github/workflows/build-momiji.yml` | Verify custom Rust toolchain provenance; pin version and SHA-256, fail on mismatch; prefer independently reproducible toolchain. |
| SEC-04 | High | Build workflow | Pin legacy-support and other external dependencies to reviewed immutable revisions; verify downloaded artifacts. |
| SEC-05 | Investigation | Build configuration, legacy-support | Trace ALLOW_INSECURE_CCRANDOM to actual implementation and callers; require cryptographically secure randomness for security-sensitive operations; test failure behavior. |
| SEC-06 | High | `toolkit/moz.configure`, `security/rlbox` | Review disabled SoundTouch WASM isolation and restore where compatible; test media playback. |
| SEC-07 | Medium | Build configuration | Define authenticated update or manual release verification procedure; never trust unsigned updates. |
| SEC-08 | Medium | `ipc/glue/GeckoChildProcessHost.cpp` | Review dynamic library search path; restrict to trusted application paths and test child launch. |
| SEC-09 | Medium | Build workflow | Add targeted security and compatibility tests before release. |

Scope limitation: initial GitHub comparison capped at 300 files; full diff, dependencies and runtime behavior remain unaudited. The release repository is not the full Firefox source tree. Apply source changes in a separate source fork, not by blindly editing release metadata.

Signed: chatGPT_online_GPT-6.2_effort-unspecified
