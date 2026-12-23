# Patches

Everything below is relative to upstream **v2.3.0** (`6887ed0`).
Only the iOS phone-control path and one background-task behaviour are touched.

**Why:** on a real device the iOS phone-control feature could not complete a
single action — it could not open a third-party app, refused taps on animated
pages and refused text input — and the system "DSH Go is working" card kept a
Dynamic Island spinner alive after minimising. The fixes below make phone
control usable and silence that card when silent-audio protection is on.

## Ported from `dawnnnnnnnnnnnnnnnn/dsh-go-ios-screen-fix` (7 files)

Applied as precise diffs of `v1.4.0 → dawn HEAD (4fe8bc4f)` onto `v2.3.0`,
not whole-file copies, so upstream PR #3505 (reuse of an already-mounted
developer disk image) is preserved everywhere.

| File | What the port does |
|---|---|
| `app/ios/Runner/IOSPhoneScreen.swift` | Skip the top 8 % (status bar / Dynamic Island) and bottom 4 % (home indicator) bands in pixel and OCR-text comparison; judge caret blink before the text-region veto; keep element label identity and re-find it near the approved point; local-region stability for coordinate taps; normalised vs pixel coordinate fix; labelled coordinate grid on annotated frames; in production (`strict: false`) a changed frame is reported in the result instead of blocking. `strict` keeps its `true` default for the upstream contract tests. |
| `app/ios/Runner/IOSPhoneCoreActions.swift` | Accept any installed third-party bundle id for `open`; poll the real foreground scene state instead of waiting for a precondition that is never true right after launching; query CoreDevice first for the full installed-app list (merging `LSApplicationWorkspace` without letting iOS 27 sandbox truncation shadow App Store apps), expand failed-`open` name hints, and clarify English-name `apps` query misses; `open` no longer arms `prepareInput` early and destroys the tunnel; scrolling/collect/operation results align with non-blocking reporting. |
| `app/ios/Runner/IOSPhoneClipboard.swift` | Pass `targetText` through the clipboard input path; verify after paste with local coordinates instead of the field's stale label; do not block input when the clipboard is unreadable; skip the extra sheet round trip when it would cost one. |
| `app/ios/Runner/IOSPhoneCoreDevice.swift` | Only true mutating operations (`tap`/`swipe`/`key`/`paste`/`ascii`) are marked non-retryable; a request timeout no longer tears the tunnel down (only cancellation, revocation, pairing change and explicit stop keep their cleanup). **PR #3505 content in and around this file is untouched.** |
| `app/ios/Runner/IOSPhoneOperation.swift` | `wantsImage` defaults to true so a multimodal caller is given the frame, not just OCR text. |
| `app/ios/Runner/IOSPhoneTaskConsent.swift` | Production no longer hard-refuses ordinary Chinese input on sensitive-word or masked-dot heuristics; detection is still computed and reported, and the approval card still shows the exact text, so an OCR miss can no longer silently clear a granted approval. |
| `tooling/ios/phone-self-runner/src/core_device.rs` | `Input::Launch` no longer sets `may_have_acted` before the call, so one failed `open` can no longer retire the whole run; `apps()` keeps `default_apps=true` so iOS 27 CoreDevice returns App Store apps rather than only developer-provisioned apps. **All of PR #3505 (`ddi_ready_event`, product-version plumbing, reused-image reporting and its test) is preserved.** |

## Exclusive patch (1 file)

| File | What it does |
|---|---|
| `app/ios/Runner/ContinuedRun.swift` | At the top of `submit()`: when `dsh.backgroundProtection.audioEnabled` is on, trace `skipped-audio-protection` and return instead of submitting a `BGContinuedProcessingTask`. iOS 26/27 then stop showing the system "DSH Go is working" card and its Dynamic Island spinner after the user minimises the app. With the setting off, behaviour is identical to upstream. |

## Deliberately kept

- `revalidate` still refuses on a frame **size change** (rotation, keyboard):
  the coordinates would land somewhere else entirely.
- `strict` (default `true`) preserves the upstream contract tests; production
  passes `strict: false`.
- `LICENSE` (AGPL-3.0) is unmodified; see `NOTICE.md`.

## Build note

Unsigned only. Sign locally (e.g. SideStore with your own Apple ID) to install.
