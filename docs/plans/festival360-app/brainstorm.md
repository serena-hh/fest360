# Brainstorm: Festival360 — Profile & Onboarding

> Output of Step 1 (Brainstorm). Q&A record that grounds the design and plan.
> Location: `docs/plans/festival360-app/brainstorm.md`

**Date:** 2026-07-16
**Feature slug:** `festival360-app`
**Status:** complete

---

## Context

Festival360 is a harm-reduction festival companion app (university project by Serena Huang,
now being built for real). It promotes safer, more connected festival experiences through
anonymous identity, curated information, group coordination, and emergency features. The
starting codebase is a fresh Expo Router starter (Expo SDK 57, React Native 0.86, React 19,
`expo-router` 57) with themed primitives and a native tab bar — no backend, auth, or data layer.

The full product has five sections in Figma: **Profile/Onboarding**, **Maps**, **Groups**,
**Directory**, **Insights**. This effort builds the first slice only.

**Personas (from case study):** Compassionate Health Advocate, Novice Risktaker, Responsible
Explorer, Cautious Expert. Target users: 18–25 festival-goers.

---

## Questions & Answers

| #   | Question                                             | Answer                                                                                                                                                                       |
| --- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Which sections should this first build implement?    | **Just Profile/Onboarding to start.** Defer Maps/Groups/Directory/Insights.                                                                                                  |
| 2   | Real backend or local-only?                          | **Local-only now, backend-ready architecture.** On-device persistence behind an abstraction so a BaaS can drop in later.                                                     |
| 3   | Which onboarding/profile screens?                    | **All six:** Welcome/intro carousel, Email sign-up (minimal), Anonymous alias creation (Generate button), Avatar selection, Digital wallet keypass setup, Profile view/edit. |
| 4   | How to source visual design?                         | **Figma via MCP** (server configured at `https://mcp.figma.com/mcp`). Figma frames are the visual source of truth, pulled at build time.                                     |
| 5   | Platform target?                                     | **iOS + Android.** Web not required.                                                                                                                                         |
| 5b  | Native or cross-platform?                            | **Single React Native + Expo (TypeScript) codebase.** No hand-written Swift/Kotlin. Android added via `expo prebuild`.                                                       |
| 6   | How real should the keypass be?                      | **Real scannable QR** encoding `{ alias, localId }`. No server verification, no scanner/kiosk screen.                                                                        |
| 7   | Where do users land after onboarding + tab handling? | **Profile home + placeholder tabs.** Land on Profile; scaffold all 5 tabs; the other four show "Coming soon".                                                                |
| 8   | Returning users?                                     | **Auto-resume + reset action.** Existing on-device profile skips to Profile home; a Reset/Sign-out action clears data and returns to onboarding.                             |

---

## Figma frames (visual source of truth)

- Profile & onboarding — node `586-11326` (relevant to this build)
- Maps — node `605-16356` (future)
- Groups — node `736-16408` (future)
- Directory — node `628-14013` (future)
- Insights — node `628-14879` (future)

File: `https://www.figma.com/design/B4SF3LSlM7IqWydRWKVwGp/High-Fidelity`
