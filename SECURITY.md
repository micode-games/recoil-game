# Security Policy

## Supported Versions

Security fixes are applied to the latest revision of the `main` branch. This
project does not maintain long-lived release branches.

## Reporting a Vulnerability

Please report suspected vulnerabilities privately through GitHub's private
vulnerability reporting on this repository (**Security** tab → **Report a
vulnerability**). Do not open a public issue for an unpatched vulnerability.

Please include:

- the affected file, build, or version;
- reproduction steps or a proof of concept;
- the potential impact;
- a suggested fix, if known.

This is a portfolio project maintained on a best-effort basis.

## Scope

RE:COIL is an offline, single-player Unity game. The security surface covered
by this policy is:

- first-party C# code under `Assets/Scripts`;
- Unity project configuration under `ProjectSettings`;
- bundled third-party code under `Assets/Plugins` and `Packages`.

Out of scope:

- Unity Engine or Editor vulnerabilities (report them to Unity);
- third-party packages and plugins (report them upstream; this project will
  update once a fix is available);
- itch.io hosting and distribution (report it to itch.io);
- cheating or modding of an offline single-player game (no anti-cheat is
  provided);
- social engineering and physical access.

## Penetration Test Summary

- **Date:** 2026-12-26
- **Target:** repository snapshot at commit `553c0a2`
- **Type:** static security review and configuration audit (no live service or
  build artifact was tested)
- **Result:** no critical, high, or medium severity issues identified

### Findings

| ID    | Severity | Finding | Recommendation | Status |
|-------|----------|---------|----------------|--------|
| PT-01 | Low | `submitAnalytics: 1` is set in `ProjectSettings/ProjectSettings.asset`, so a release build may submit Unity player analytics even though the game code makes no analytics calls. | Set to `0` for public builds unless telemetry is intentionally required. | Open (release decision) |
| PT-02 | Low | `usePlayerLog: 1` keeps the player log enabled in release builds. Logs can expose local paths, device details, or stack traces to anyone with filesystem access. | Set to `0` for public builds and collect logs only in diagnostic builds. | Open (release decision) |
| PT-03 | Low | `webGLExceptionSupport: 1` exposes exception details and stack traces to WebGL players in production. | Set to `0` for release WebGL builds. | Open (release decision) |
| PT-04 | Info | Precompiled `DOTween.dll` and `DOTweenEditor.dll` binaries are bundled under `Assets/Plugins/Demigiant/DOTween`; their source cannot be reviewed in this repository. | Verify provenance before updating and keep the recorded hashes below. | Accepted |
| PT-05 | Info | There is no anti-tamper or anti-cheat protection, and gameplay logic is client-side. | Accepted risk: the game is offline and single-player, so tampering has no server-side or economic impact. | Accepted |
| PT-06 | Info | Third-party Unity packages are pinned in `Packages/packages-lock.json`. Pinned versions can drift behind security fixes. | Periodically update Unity packages and the Unity 6 editor; re-run this review after upgrades. | Accepted |

Recorded hashes for the bundled DOTween binaries (SHA-256):

```text
cefd0aa74f6cf643fea2c5d10197f5b34e8546adf885fd1e617c7e057f504a0e  DOTween.dll
32fb539dc737dc9316a4e8802724a4c28ac765851652cbc7a22bd1a9179cdb8f  DOTweenEditor.dll
```

### Verified controls

- No credentials, API keys, tokens, private keys, keystores, or signing
  passwords are committed. The `ps4NPTitleSecret` and
  `metroCertificatePassword` fields in `ProjectSettings.asset` are empty.
- First-party scripts contain no networking (`UnityWebRequest`, `HttpClient`,
  `System.Net`), filesystem access (`System.IO`), process execution
  (`Process`), P/Invoke, registry access, `Application.OpenURL`, `PlayerPrefs`,
  AssetBundle, or `Resources.Load` usage.
- `insecureHttpOption: 0` disallows cleartext HTTP for Unity networking.
- `allowUnsafeCode: 0`, `stripEngineCode: 1`, `useDeterministicCompilation: 1`,
  `cloudEnabled: 0`, and `ForceInternetPermission: 0` are configured.
- Android builds use IL2CPP (`scriptingBackend: Android: 1`).
- The game processes no accounts, saves, or user data; gameplay is fully
  offline.

### Re-running the review

The static checks used for this assessment can be repeated from the repository
root:

```bash
# Secret scan (expects only the two empty Unity signing fields:
# ps4NPTitleSecret and metroCertificatePassword)
rg -n -i --hidden -g '!.git/**' -g '!.repobird-sandbox/**' -g '!SECURITY.md' -e \
  'password|passwd|secret|api[_-]?key|access[_-]?token|private[_-]?key|BEGIN (RSA|OPENSSH|EC|PGP)|client[_-]?secret|bearer ' .

# Risky API scan in first-party code (expects no matches)
rg -n -e \
  'WebRequest|HttpClient|UnityWebRequest|System\.Net|System\.IO|File\.|Directory\.|Process\.|DllImport|Marshal\.|Environment\.|OpenURL|PlayerPrefs|AssetBundle|Resources\.Load' \
  Assets/Scripts -g '*.cs'

# Security-relevant player settings
rg -n -e \
  'insecureHttpOption|allowUnsafeCode|submitAnalytics|usePlayerLog|webGLExceptionSupport|ForceInternetPermission|stripEngineCode|cloudEnabled' \
  ProjectSettings/ProjectSettings.asset
```

## Hardening Recommendations

- For public builds, disable the player log (`usePlayerLog: 0`) and WebGL
  exception support (`webGLExceptionSupport: 0`), and set `submitAnalytics: 0`
  if telemetry is not intended.
- Keep the Unity editor and packages up to date, especially the Input System,
  Universal Render Pipeline, and TextMesh Pro packages.
- Verify the provenance of bundled plugin binaries before updating them and
  update the hashes in this document.
- If online features are added later (accounts, leaderboards, cloud saves),
  perform a new threat model and penetration test covering server-authoritative
  validation, TLS, authentication and authorization, input validation, and
  secrets management.
