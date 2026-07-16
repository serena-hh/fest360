# Design: Festival360 — Profile & Onboarding

> Output of Step 2 (Describe). Generated from the brainstorm session.
> Location: `docs/plans/festival360-app/design.md`

**Date:** 2026-07-16
**Author:** Architect agent
**Status:** approved
**Brainstorm:** [brainstorm.md](./brainstorm.md)

---

## Overview

We are building the first slice of Festival360: a complete, anonymous **Profile & Onboarding**
experience for a harm-reduction festival companion app, targeting iOS and Android from a single
React Native + Expo (TypeScript) codebase. This build establishes the foundation — navigation,
theming, local data, identity flow — so the remaining four sections (Maps, Groups, Directory,
Insights) can be layered on later without rework.

The onboarding funnel takes a brand-new user from a value-prop intro to a fully provisioned,
anonymous festival identity with a scannable digital keypass, all stored on-device. It embodies
the product's privacy-first, dignity-preserving ethos: collect the bare minimum, decouple the
public alias from the email, and make no network calls.

**Key decisions:**

- **Scope is Profile/Onboarding only.** The other four sections render "Coming soon" placeholders
  so the tab bar feels complete without implying broken features. (YAGNI — build only this slice.)
- **Local-only, backend-ready.** All persistence sits behind a `ProfileRepository` interface so a
  future `SupabaseProfileRepository` can drop in without touching screens.
- **Real scannable QR from a locally generated identity** — visually and functionally complete for
  demos, with no server/kiosk dependency.
- **Figma (via MCP) is the visual source of truth**, pulled at build time.

---

## Data Model

A single `Profile` entity captures the user's identity. It lives on-device, split across two
stores by sensitivity.

| Field          | Type           | Store        | Notes                                           |
| -------------- | -------------- | ------------ | ----------------------------------------------- |
| `localId`      | `string`       | SecureStore  | UUID from `expo-crypto`; identifies the keypass |
| `email`        | `string`       | AsyncStorage | Only PII collected                              |
| `passwordHash` | `string`       | SecureStore  | Salted hash; never plaintext                    |
| `alias`        | `string`       | AsyncStorage | Public, anonymous handle                        |
| `avatarId`     | `string`       | AsyncStorage | References a bundled avatar asset               |
| `createdAt`    | `string` (ISO) | AsyncStorage |                                                 |
| `hasOnboarded` | `boolean`      | AsyncStorage | Drives auto-resume gating                       |

The QR payload is a small, versioned subset: `{ v: 1, alias, localId }`, serialized to JSON.

**Key decisions:**

- **Split storage by sensitivity** — secrets (`passwordHash`, `localId`) go to `expo-secure-store`
  (Keychain/Keystore-backed); everything else to `AsyncStorage`. This is the boundary where
  security matters (per AGENTS.md "validate at system boundaries").
- **Versioned QR payload (`v`)** so future scanners can evolve the schema safely.

---

## API / Interface

There is no network API. The "interface" is (a) the on-device repository contract and (b) the UI
surfaces.

**Repository contract** (`ProfileRepository`): `getProfile(): Promise<Profile | null>`,
`saveProfile(profile: Profile): Promise<void>`, `clear(): Promise<void>`. First implementation:
`LocalProfileRepository`.

**State/context** (`ProfileProvider`) exposes `{ profile, isHydrating }` plus actions: `signUp`,
`setAlias`, `setAvatar`, `completeOnboarding`, `reset`. Screens consume it via a `useProfile()`
hook — they never touch storage directly.

**UI surfaces (routes):**

- `(onboarding)/welcome` → `sign-up` → `alias` → `avatar` → `keypass` (an ordered stack).
- `(tabs)/profile` (default), plus `maps`, `groups`, `directory`, `insights` (placeholders).
- A root gate (`/`) redirects: no profile → `welcome`; `hasOnboarded` → `profile`.

**Key decisions:**

- **Screens depend on `useProfile()`, not storage** — Dependency Inversion keeps screens testable
  and backend-swappable.
- **A dedicated route-level gate** keeps redirect logic in one obvious place.

---

## Business Logic

The onboarding sequence, step by step:

1. **Welcome** — swipeable value-prop slides; "Get started" advances to sign-up.
2. **Sign-up** — email + password with real-time validation; "Continue" stays disabled until both
   are valid; on submit, the password is salted+hashed and held in draft state.
3. **Alias** — user types a handle or taps **Generate** for a random festival handle
   (`adjective + noun + 2-digit number`); validated for length/allowed characters.
4. **Avatar** — pick one preset avatar (clear selected state).
5. **Keypass** — generate `localId` (UUID), assemble the full `Profile`, persist it, set
   `hasOnboarded = true`, render the keypass card with a real QR, then route into `(tabs)/profile`.

**Returning users:** on launch the provider hydrates from the repository; if a profile exists, the
gate sends the user straight to Profile. **Reset** clears both stores and returns to `welcome`.

**Validation rules:**

| Field    | Rule                                                |
| -------- | --------------------------------------------------- |
| Email    | Non-empty, matches a standard email pattern         |
| Password | Minimum 8 chars, at least one letter and one number |
| Alias    | 3–20 chars, alphanumeric + underscore               |

**Key decisions:**

- **Partial progress is not persisted mid-flow** — only a completed profile is saved (simpler,
  avoids half-provisioned identities). Draft fields live in provider memory until `completeOnboarding`.
- **Alias is decoupled from email** to preserve anonymity.

---

## Error Handling

| Scenario                             | Response                                                                | User-facing?                      |
| ------------------------------------ | ----------------------------------------------------------------------- | --------------------------------- |
| Invalid email/password format        | Inline field error; submit disabled                                     | Yes                               |
| Alias fails validation               | Inline field error; submit disabled                                     | Yes                               |
| No avatar selected                   | "Continue" disabled                                                     | Yes                               |
| SecureStore/AsyncStorage write fails | Show a non-blocking "Couldn't save — try again" message; stay on screen | Yes                               |
| Hydration read fails on launch       | Treat as "no profile" → route to onboarding; log to console in dev      | Partially (falls back gracefully) |
| QR generation fails                  | Show fallback text with the `localId`; log in dev                       | Yes                               |

All errors are handled at the boundary (storage/crypto calls wrapped in try/catch). No network,
so no network error handling. No alerting/telemetry in this build (YAGNI).

---

## Testing Strategy

| Layer     | What                                                                                                                           | Why                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Unit      | Validators, alias generator, password hashing, QR payload builder                                                              | Pure logic — cheapest, highest-value tests                                           |
| Unit      | `LocalProfileRepository` against mocked AsyncStorage + SecureStore                                                             | Confirms storage split + serialization without native modules                        |
| Component | `ProfileProvider` (hydrate/mutate/reset), each screen's behavior (validation gating, Generate button, avatar selection, reset) | Verifies user-observable behavior via Testing Library                                |
| Manual    | Full onboarding→profile→reset loop on iOS + Android; scan the QR                                                               | Native tab bar, Keychain/Keystore, and camera scanning can't be unit-tested reliably |

**Not tested (and why):** the native tab bar chrome (framework-owned), Figma pixel fidelity
(manual/visual), and real camera scanning (out of scope — no scanner screen).

---

## Out of Scope

- Any real backend, accounts, or network calls.
- Kiosk hardware and QR **scanning** (we generate, we don't scan).
- Deep links.
- Maps, Groups, Directory, Insights functionality (placeholders only).
- Web platform.
- Password reset / account recovery flows.
