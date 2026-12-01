# ADQ Alpha 5 — Browser intelligence

2026-12-01 checkpoint. All ADQ components belong under Sandbox/ADQ; trial belongs under trial/.

## Actual qualification
- Chromium 144.0.7559.96, Linux, owned in-memory fixture only: 9/9 scenarios passed.
- Normal delivery, alternate selectors, DOM replacement, ambiguous controls blocked, timeout with uncertain send, new-context recovery without resend, late receipt recovery, completed-context duplicate prevention, external target rejected.
- Existing 38 regression cases passed across two executions (29 before first command timed out, remaining 9 separately). Combined full Alpha 5 qualification has not completed.
- Browser profiles separated per project; live profile lock implemented, not verified on Windows or live ChatGPT.
- Chromium loopback navigation was blocked by administrator policy; no policy was modified. Fixture redesigned to use in-memory browser content with network requests blocked.

## Package
ADQ_1.0.0_Alpha5_Windows.zip
SHA-256: 422a9545e5e87a968b89850a37a5b065748907c77126751bd26fe199c294779f

The package was created in the development environment. This commit records the checkpoint; application source and package have not yet been published to this repository.

## Remaining gates
Live ChatGPT remains user-supervised; no live response extraction or automated submission. Simulated receiver is scripted, not an AI. Native Windows verification, monorepo candidate execution and source/trial publication, genuine live repair cycles and final standalone acceptance remain open. No WCS integration, no Codex, no paid model API.
