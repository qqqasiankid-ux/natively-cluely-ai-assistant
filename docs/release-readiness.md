# Vexl — release readiness

**Brand:** Vexl · **bundle id:** `ai.vexl.assistant` · **on-disk name:** `corespeechd` (macOS) / `audiodg` (Windows) · **version:** 3.2.1

This file is the gate ledger for the production release. `npm run verify:release`
was last run end-to-end on 2026-12-04 and exited **0** (clean build, built-brand
scan, full gate chain, crash/stealth harnesses). Each row names the
command that proves it and the current evidence. Physical Windows execution and
kernel-level capture are called out where they are not reproducible from this
checkout.

## Exit gates

| # | Requirement | Command | Status |
| --- | --- | --- | --- |
| 1 | Clean build, strict typecheck, linter, tests = 0 | `npm run verify:gates` | **PASS** — renderer+Electron typecheck, ESLint, all suites (main 18 chunks, lib 3,225, components 964, scripts 405), random crash/stealth harnesses |
| 2 | Zero plaintext keys; zero non-configured traffic | `npm run verify:privacy`, `npm run verify:outbound`, `npm run audit:egress`, `npm run audit:egress:byok` | **PASS** — real userData scan clean; 49 reviewed origins; dev and packaged boots contacted only reviewed hosts/localhost; BYOK-only boot made zero requests |
| 3 | Invisible to capture; absent from Dock/Taskbar/switchers | `npm run test:capture` (macOS), `npm run test:capture:gdm`, `npm run test:capture:native`, `npm run test:capture:win` (Windows), `npm run test:stealth:mac` | **macOS PARTIAL PASS** — external `proctor-sim` 30/30: hidden from `desktopCapturer`, `getDisplayMedia`, WindowServer `screencapture`, **ScreenCaptureKit still and stream** (0.00%); **CAPTURED by AVFoundation** (ffmpeg, 99.85%). Accessory activation policy and sanitized titles pass; process path/signature still identifies the app (scan claim FAIL). **Windows:** Win32 affinity/toolwindow harness runs in the CI matrix; `tools/proctor-sim/win` (DXGI/WGC/BitBlt/PrintWindow) builds but is not run here. See `docs/audit/2026-12-04-ud-claims.md` and `docs/audit/2026-12-04-proctor-sim.md`. |
| 4 | Display refresh + renderer crash recover stealth and answers | `npm run test:crash`, `DisplayChangeRecovery` tests | **PASS** — answer restored in ~100–220 ms across 3 real crashes; display-change recovery 7/7 |
| 5 | 0 vision tokens on unchanged screens; bounded payload | `node scripts/bench-token-replay.mjs --frames=20 --scenarios=static,static_noise --strategies=baseline,cross_turn --assert` | **PASS** — 20 captures → 1 send (93%), payload ceiling held, verdicts h/i/j true |

## Installers

- macOS: `npm run dist` on a machine with Xcode 26 / Swift 6.2 and Rust. Builds
  the stealth `corespeechd.app` inside a **Vexl** DMG. An unsigned Intel DMG was
  built and identity-verified in this checkout (`electron-builder --mac dmg --x64`
  with an icon override because the host lacks Xcode 26).
- Windows: `.github/workflows/release-windows.yml` builds the NSIS setup and
  portable `.exe` on `windows-latest` (optional Authenticode).
- Both workflows run `scripts/verify-packaged-identity.mjs` before upload.

## Commands

```bash
npm run verify:release    # clean build + built-brand check + the full gate chain
npm run verify:gates      # typecheck + lint + privacy + outbound + all suites + crash/stealth
npm run test:capture      # live macOS desktopCapturer exclusion (awake display)
npm run test:capture:gdm  # live macOS getDisplayMedia/WebRTC exclusion
npm run test:capture:native # live macOS AVFoundation+screencapture (expected FAIL for ffmpeg on macOS 15+)
npm run test:capture:win  # Win32 WDA_EXCLUDEFROMCAPTURE + WS_EX_TOOLWINDOW (Windows host)
npm run test:stealth:mac  # accessory policy + sanitized window titles (macOS)
npm run audit:egress      # boot with an isolated profile; classify every fetch origin
npm run verify:audit      # npm audit --omit=dev (currently 0; 8 dev-build-only advisories remain)
npm run build && npm run verify:brand  # built renderer says Vexl, not Natively
```

## Known environment limits

- **macOS ScreenCaptureKit is not excluded.** Measured 2026-12-04:
  `ffmpeg -f avfoundation` captured a protected window at 99.4% while
  `screencapture` saw 0.3%. OBS Display Capture on macOS uses
  ScreenCaptureKit, so an OBS recording can see the overlay. No public Electron
  API can change this; the honest claim is "hidden from desktopCapturer,
  getDisplayMedia and WindowServer capture", not "invisible on macOS".
- This host has no Windows runtime and the configured GitHub token lacks
  `workflow` scope, so the Windows CI legs were not triggered from here. The
  harness and both workflows are committed and ready.
- Full macOS packaging needs Xcode 26 (Parakeet Neural Engine helper, Swift 6.2,
  Icon Composer). This host has only Command Line Tools; the Intel DMG build
  used an icon override and skipped the arm64-only helper.
- Kernel-level capture (capture cards, EDR/DLP, hypervisor recorders) is outside
  any user-mode API; see the OS-boundary section in
  `docs/audit/2026-12-03-gates-round1.md`.
