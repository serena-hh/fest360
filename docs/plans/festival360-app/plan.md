# Implementation Plan: Festival360 — Profile & Onboarding

> Output of Step 3 (Plan). A comprehensive, dependency-ordered TDD build plan.
> Location: `docs/plans/festival360-app/plan.md`

**Design doc:** [design.md](./design.md)
**Brainstorm:** [brainstorm.md](./brainstorm.md)
**Date:** 2026-07-16
**Status:** ready
**Estimated steps:** 24 (0–23) + final validation

---

## How to read this plan

This plan assumes you are a strong developer who is **new to this codebase, new to Expo/React
Native, new to the harm-reduction festival domain, and not yet fluent in test design.** Every
step is self-contained and small enough to finish and commit in one sitting. Do them **in order** —
later steps depend on earlier ones.

**The rules for every step (from `AGENTS.md`):**

1. **TDD.** Write the failing test first. Run it, watch it fail for the _right reason_. Then write
   the minimum code to make it pass. Then refactor.
2. **Commit after each step** with the message shown. Keep the working tree clean and all tests
   green before moving on.
3. **DRY / YAGNI.** Build only what the step asks. No speculative abstractions.
4. **One thing per function.** If describing it needs "and", split it.

Read the two sections below **before writing any code.**

---

## Part 1 — Orientation (read once, refer back often)

### 1.1 What the app is (domain in 60 seconds)

Festival360 helps festival-goers stay safe and connected. This slice builds **onboarding + a
profile**: a user creates an **anonymous identity** (an email/password login, plus a public
**alias** and **avatar** that are deliberately _not_ tied to their real name), and receives a
**digital keypass** — a card with a scannable QR code representing their festival identity.
Everything is stored **on the device only** (no server yet). Privacy is the product: collect the
minimum, never expose personal details.

### 1.2 The toolset (what these libraries are)

| Tool                              | What it is                                                                                                                                                                                                                                           | Where you'll meet it                         |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- |
| **Expo**                          | A framework/toolchain on top of React Native. Gives you prebuilt native modules and `npx expo` commands.                                                                                                                                             | Everywhere                                   |
| **expo-router**                   | **File-based routing.** A file at `src/app/foo.tsx` becomes the route `/foo`. A folder in `(parentheses)` is a "route group" — it organizes files **without** adding a URL segment. `_layout.tsx` defines the navigator (Stack/Tabs) for its folder. | `src/app/**`                                 |
| **Typed routes**                  | `app.json` has `experiments.typedRoutes: true`, so route strings like `/(tabs)/profile` are **type-checked**. A typo won't compile.                                                                                                                  | `router.replace(...)`, `<Redirect href=...>` |
| **React Compiler**                | `experiments.reactCompiler: true` auto-memoizes components. **Do not** hand-add `useMemo`/`useCallback` for performance — let the compiler do it. Write plain code.                                                                                  | All components                               |
| **NativeTabs**                    | `expo-router/unstable-native-tabs` renders a **real native** tab bar (not JS). See `src/components/app-tabs.tsx` for the existing pattern.                                                                                                           | `(tabs)/_layout.tsx`                         |
| **AsyncStorage**                  | `@react-native-async-storage/async-storage` — a simple async key→string store for non-sensitive data.                                                                                                                                                | `LocalProfileRepository`                     |
| **SecureStore**                   | `expo-secure-store` — Keychain (iOS) / Keystore (Android) backed store for **secrets**.                                                                                                                                                              | `LocalProfileRepository`                     |
| **expo-crypto**                   | Random UUIDs + hashing (SHA-256).                                                                                                                                                                                                                    | id generation, password hashing              |
| **react-native-qrcode-svg**       | Renders a QR code as an SVG. Needs `react-native-svg`.                                                                                                                                                                                               | keypass screen                               |
| **jest-expo**                     | The Jest preset that knows how to run Expo/RN code.                                                                                                                                                                                                  | testing                                      |
| **@testing-library/react-native** | Render components and assert on what the **user sees/does** (not internals).                                                                                                                                                                         | component tests                              |

### 1.3 Codebase conventions (match these exactly)

- **Path alias:** `@/` → `src/`, and `@/assets/` → `assets/` (see `tsconfig.json`). Always import
  with `@/...`, never long relative paths.
- **Theming:** never hardcode colors in components. Use the `useTheme()` hook
  (`src/hooks/use-theme.ts`) which returns the color set for light/dark, and the `Colors`,
  `Spacing`, `Fonts` tokens in `src/constants/theme.ts`.
- **Text & containers:** use `ThemedText` (`src/components/themed-text.tsx`) and `ThemedView`
  (`src/components/themed-view.tsx`) instead of raw `Text`/`View` for anything themed. `ThemedText`
  has `type` variants (`title`, `subtitle`, `small`, etc.).
- **Spacing:** use `Spacing.one|two|three|four|five|six` (4/8/16/24/32/64 px). No magic numbers.
- **Files:** kebab-case filenames (`sign-up.tsx`, `use-profile.ts`), matching the existing style.
- **No comments explaining "what"** — name things well. Comments only for non-obvious "why".

### 1.4 Commands you will run

```bash
npm test                 # run the Jest suite (added in Step 1)
npm test -- --watch      # watch mode while doing TDD
npm run lint             # expo lint — must be clean before commit
npm run ios              # build & run on iOS simulator
npm run android          # build & run on Android emulator
npx expo prebuild        # (re)generate native ios/ + android/ projects
```

### 1.5 Where things will live (target structure)

```
src/
  app/
    _layout.tsx              # root: providers + gate (rewritten)
    index.tsx                # gate: redirects based on profile (rewritten)
    (onboarding)/
      _layout.tsx            # Stack navigator, header hidden
      welcome.tsx
      sign-up.tsx
      alias.tsx
      avatar.tsx
      keypass.tsx
    (tabs)/
      _layout.tsx            # NativeTabs with 5 triggers
      profile.tsx
      maps.tsx               # ComingSoon
      groups.tsx             # ComingSoon
      directory.tsx          # ComingSoon
      insights.tsx           # ComingSoon
  components/
    coming-soon.tsx
    (existing themed-* etc. reused)
  constants/
    avatars.ts               # bundled avatar registry
    theme.ts                 # extended with Figma tokens
  data/
    profile-repository.ts     # interface + LocalProfileRepository
  state/
    profile-provider.tsx      # Context + useProfile()
  types/
    profile.ts
  utils/
    validators.ts
    alias-generator.ts
    password.ts
    qr-payload.ts
  __tests__ or *.test.ts colocated next to each unit
```

### 1.6 Figma (visual source of truth)

When a step says "match Figma", pull the spec via the **Figma MCP** (server already configured in
`mcp.json`). The onboarding/profile frame is node **`586-11326`** in the
`High-Fidelity` file. Extract colors, font sizes, spacing, and export avatar/keypass assets.
If the MCP is unavailable, build a clean, on-brand approximation and leave a `// TODO(figma):`
note — do not block.

---

## Part 2 — Test design primer (read before Step 4)

You'll write a lot of tests. Good tests here follow a few rules:

1. **Arrange–Act–Assert (AAA).** Set up inputs, perform the action, assert the outcome. Keep the
   three visually separated.
2. **Test behaviour, not implementation.** Assert on what a caller/user observes (return values,
   rendered text, whether a button is disabled) — never on private variables or "was this internal
   function called". If you rename an internal helper and a test breaks, the test was wrong.
3. **Name tests as scenario + expected outcome.** e.g.
   `it('disables Continue when the email is invalid')`,
   `it('returns null when no profile has been saved')`.
4. **One behaviour per test.** Multiple asserts are fine if they describe one behaviour; don't test
   three unrelated things in one `it`.
5. **Deterministic.** No reliance on real time, real randomness, or real device storage. **Mock**
   `expo-crypto`, `AsyncStorage`, and `SecureStore` (see Step 2). For randomness (alias generator),
   inject or mock the random source so the output is predictable.
6. **For components** (`@testing-library/react-native`): render, find elements **the way a user
   would** (`getByText`, `getByPlaceholderText`, `getByRole`), fire events with `fireEvent`, and
   assert on the resulting UI. Wrap async state updates in `await waitFor(...)` / use `findBy*`.
7. **Red → Green → Refactor.** Never write implementation before a failing test exists for it.

A tiny example (validators):

```ts
// src/utils/validators.test.ts
import { isValidEmail } from "@/utils/validators";

describe("isValidEmail", () => {
  it("returns true for a standard address", () => {
    expect(isValidEmail("sam@fest.io")).toBe(true);
  });

  it("returns false when the @ is missing", () => {
    expect(isValidEmail("sam.fest.io")).toBe(false);
  });
});
```

---

## Part 3 — The steps

> Each step: **What**, **Files**, **Test first**, **Done when**, **Commit**.
> Run `npm test` and `npm run lint` before every commit.

---

### Step 0: Create a feature branch

**Status:** pending
**What:** Create and switch to a working branch so nothing lands on `main` directly (AGENTS.md).
**Files:** none.
**Test first:** N/A (no code).
**Done when:** `git checkout -b feat/profile-onboarding` done; `git status` clean.
**Commit:** _(no commit; branch only)_

---

### Step 1: Add dependencies

**Status:** pending
**What:** Install the runtime + dev libraries the build needs. Use Expo's installer so versions
match the SDK.
**Files:** `package.json`, `package-lock.json`.
**Commands:**

```bash
npx expo install @react-native-async-storage/async-storage expo-secure-store expo-crypto react-native-svg react-native-qrcode-svg
npm install --save-dev jest jest-expo @testing-library/react-native @testing-library/jest-native react-test-renderer
```

**Test first:** N/A (dependency step — no behaviour yet).
**Done when:** All packages appear in `package.json`; `npm install` completes with no errors.
**Commit:** `Add onboarding dependencies and test tooling`

---

### Step 2: Configure Jest + prove it runs

**Status:** pending
**What:** Wire up `jest-expo` with the `@/` path alias and native-module mocks, and add the test
script. Prove the harness works with one trivial test.
**Files:**

- `package.json` — add `"test": "jest"` to `scripts`, and a `jest` config block:
  ```json
  "jest": {
    "preset": "jest-expo",
    "setupFilesAfterEnv": ["@testing-library/jest-native/extend-expect", "<rootDir>/jest.setup.ts"],
    "moduleNameMapper": {
      "^@/(.*)$": "<rootDir>/src/$1",
      "^@/assets/(.*)$": "<rootDir>/assets/$1"
    },
    "transformIgnorePatterns": [
      "node_modules/(?!((jest-)?react-native|@react-native(-community)?|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg|react-native-qrcode-svg))"
    ]
  }
  ```
- `jest.setup.ts` (new, repo root) — global mocks for native modules used across tests:

  ```ts
  import "@testing-library/jest-native/extend-expect";

  jest.mock("expo-secure-store", () => ({
    setItemAsync: jest.fn(async () => {}),
    getItemAsync: jest.fn(async () => null),
    deleteItemAsync: jest.fn(async () => {}),
  }));
  jest.mock("@react-native-async-storage/async-storage", () =>
    require("@react-native-async-storage/async-storage/jest/async-storage-mock"),
  );
  jest.mock("expo-crypto", () => ({
    randomUUID: jest.fn(() => "00000000-0000-4000-8000-000000000000"),
    digestStringAsync: jest.fn(
      async (_algo: string, data: string) => `hashed:${data}`,
    ),
    CryptoDigestAlgorithm: { SHA256: "SHA-256" },
    CryptoEncoding: { HEX: "hex" },
  }));
  ```

- `src/utils/sanity.test.ts` (new, temporary):
  ```ts
  it("runs the test harness", () => {
    expect(1 + 1).toBe(2);
  });
  ```
  **Test first:** The sanity test _is_ the test — write it, then make config changes until it passes.
  **Done when:** `npm test` runs and the sanity test passes. Then **delete** `sanity.test.ts` before
  committing (no dead code).
  **Commit:** `Configure Jest with jest-expo and native mocks`

---

### Step 3: Profile domain types

**Status:** pending
**What:** Define the `Profile` and `QRPayload` types from the design's data model. Types only — no
logic.
**Files:** `src/types/profile.ts` (new).

```ts
export type Profile = {
  localId: string;
  email: string;
  passwordHash: string;
  alias: string;
  avatarId: string;
  createdAt: string;
  hasOnboarded: boolean;
};

export type QRPayload = {
  v: 1;
  alias: string;
  localId: string;
};
```

**Test first:** N/A (types have no runtime behaviour). A later step's compile is the check.
**Done when:** File compiles (`npx tsc --noEmit` clean, or no red in `npm run lint`).
**Commit:** `Add Profile and QRPayload types`

---

### Step 4: Email & password validators (TDD)

**Status:** pending
**What:** Pure functions enforcing the design's validation rules.
**Files:** `src/utils/validators.test.ts` (new), then `src/utils/validators.ts` (new).
Functions: `isValidEmail(value: string): boolean`, `isValidPassword(value: string): boolean`,
`isValidAlias(value: string): boolean`.
**Rules:** email matches a standard pattern; password ≥ 8 chars with ≥1 letter and ≥1 number;
alias 3–20 chars of `[A-Za-z0-9_]`.
**Test first:** Write `validators.test.ts` covering, for each function, a valid case and each
failure mode (empty, too short, missing digit, bad char, etc.). Watch them fail (functions don't
exist), then implement.
**Done when:** All validator tests pass. Suite green, lint clean.
**Commit:** `Add email, password, and alias validators`

---

### Step 5: Alias generator (TDD)

**Status:** pending
**What:** Generate a random festival handle `adjective + noun + 2-digit number`, always passing
`isValidAlias`. Make randomness injectable so tests are deterministic.
**Files:** `src/utils/alias-generator.test.ts` (new), `src/utils/alias-generator.ts` (new).
Signature: `generateAlias(rng: () => number = Math.random): string`.
**Test first:** With a stubbed `rng` (e.g. `() => 0`), assert an exact expected handle; assert the
result always satisfies `isValidAlias` for several stubbed values. Then implement using small
`ADJECTIVES` / `NOUNS` constant arrays.
**Done when:** Generator tests pass; output always valid.
**Commit:** `Add random alias generator`

---

### Step 6: Password hashing (TDD)

**Status:** pending
**What:** Hash a password with a random salt via `expo-crypto`; never return plaintext. Store salt
alongside the hash so it's self-contained (e.g. `"<salt>:<hash>"`).
**Files:** `src/utils/password.test.ts` (new), `src/utils/password.ts` (new).
Functions: `hashPassword(plain: string): Promise<string>` and
`verifyPassword(plain: string, stored: string): Promise<boolean>`.
**Test first:** With `expo-crypto` mocked (Step 2), assert `hashPassword` returns a string that
contains neither the plaintext nor is empty, and has the `salt:hash` shape; assert
`verifyPassword` returns `true` for the matching plain and `false` otherwise.
**Done when:** Password tests pass.
**Notes for the engineer:** on-device hashing has no server-side security value — its only job here
is to avoid storing plaintext at rest. Do **not** invent a bespoke crypto scheme; use
`Crypto.digestStringAsync(SHA256, salt + plain)`.
**Commit:** `Add password hashing and verification`

---

### Step 7: QR payload builder (TDD)

**Status:** pending
**What:** Build and serialize the versioned QR payload; provide a parse function for round-trip
tests.
**Files:** `src/utils/qr-payload.test.ts` (new), `src/utils/qr-payload.ts` (new).
Functions: `buildQrPayload(alias: string, localId: string): string` (returns JSON of
`{ v: 1, alias, localId }`), `parseQrPayload(raw: string): QRPayload | null`.
**Test first:** Assert `parseQrPayload(buildQrPayload('raver_07','id-1'))` deep-equals
`{ v: 1, alias: 'raver_07', localId: 'id-1' }`; assert `parseQrPayload('not json')` returns `null`.
**Done when:** QR payload tests pass.
**Commit:** `Add QR payload builder and parser`

---

### Step 8: Profile repository (TDD)

**Status:** pending
**What:** Define the `ProfileRepository` interface and a `LocalProfileRepository` that splits
storage: secrets (`passwordHash`, `localId`) → SecureStore; the rest → AsyncStorage. Reassembles a
full `Profile` on read.
**Files:** `src/data/profile-repository.test.ts` (new), `src/data/profile-repository.ts` (new).
Interface:

```ts
export interface ProfileRepository {
  getProfile(): Promise<Profile | null>;
  saveProfile(profile: Profile): Promise<void>;
  clear(): Promise<void>;
}
```

**Test first (behaviour, using the Step 2 mocks):**

- `getProfile` returns `null` when nothing is stored.
- After `saveProfile(p)`, `getProfile()` returns a `Profile` deep-equal to `p` (make the
  AsyncStorage mock actually store/return; the community mock does this — assert secrets were
  written via `SecureStore.setItemAsync` and non-secrets via AsyncStorage).
- `clear()` results in `getProfile()` returning `null` and calls `deleteItemAsync` for secret keys.
  Use **named constants** for storage keys (e.g. `const PROFILE_KEY = 'f360.profile'`).
  **Done when:** Repository tests pass. No screen imports storage libs directly — only this file does.
  **Commit:** `Add local profile repository with secure/async split`

---

### Step 9: Profile provider + useProfile hook (TDD)

**Status:** pending
**What:** A React Context that hydrates from the repository on mount and exposes state + actions.
**Files:** `src/state/profile-provider.test.tsx` (new), `src/state/profile-provider.tsx` (new).
Expose: `ProfileProvider` (accepts an optional `repository` prop for test injection, defaulting to
`LocalProfileRepository`), and `useProfile()` returning
`{ profile, isHydrating, signUp, setAlias, setAvatar, completeOnboarding, reset }`.

- `signUp(email, password)` → hashes password, stores draft `{ email, passwordHash }` in memory.
- `setAlias(alias)` / `setAvatar(avatarId)` → update draft.
- `completeOnboarding()` → generate `localId` + `createdAt`, assemble `Profile` with
  `hasOnboarded: true`, `saveProfile`, set `profile` state.
- `reset()` → `repository.clear()` + clear state.
  **Test first:** Inject a **fake in-memory repository** (a tiny object implementing the interface).
  Render a test component with `renderHook`/a harness wrapped in `ProfileProvider`. Assert:
- On mount with an empty repo, `isHydrating` becomes `false` and `profile` is `null`.
- On mount with a pre-seeded repo, `profile` hydrates to the seeded value.
- Walking `signUp → setAlias → setAvatar → completeOnboarding` results in `profile.hasOnboarded`
  true and the repo having been saved.
- `reset()` sets `profile` back to `null` and clears the repo.
  **Done when:** Provider tests pass.
  **Why inject the repo:** it keeps this test fast, deterministic, and free of native mocks — good
  test design (dependency inversion).
  **Commit:** `Add ProfileProvider with hydrate, mutate, and reset`

---

### Step 10: ComingSoon component (TDD)

**Status:** pending
**What:** One reusable placeholder for the four deferred tabs (DRY).
**Files:** `src/components/coming-soon.test.tsx` (new), `src/components/coming-soon.tsx` (new).
Props: `{ title: string }`. Renders the title and a "Coming soon" line using `ThemedView` /
`ThemedText`.
**Test first:** Render `<ComingSoon title="Maps" />`; assert `getByText('Maps')` and
`getByText(/coming soon/i)` are present.
**Done when:** Component test passes.
**Commit:** `Add reusable ComingSoon placeholder`

---

### Step 11: Root gate + provider wiring (TDD)

**Status:** pending
**What:** Rewrite the root so the app is wrapped in `ProfileProvider` and a gate route redirects
based on profile state. This replaces the current `_layout.tsx` that renders `AppTabs` directly.
**Files:**

- `src/app/_layout.tsx` — keep `ThemeProvider` + `AnimatedSplashOverlay`; wrap children in
  `ProfileProvider`; render an expo-router `<Stack screenOptions={{ headerShown: false }} />`
  instead of `<AppTabs />`.
- `src/app/index.tsx` — **rewrite** as the gate: use `useProfile()`; while `isHydrating` render
  `null` (splash stays up); if `profile?.hasOnboarded` return `<Redirect href="/(tabs)/profile" />`
  else `<Redirect href="/(onboarding)/welcome" />`.
- `src/app/index.test.tsx` (new) — render the gate inside a `ProfileProvider` with an injected fake
  repo (seeded vs empty) and assert the correct `Redirect` target. (Mock `expo-router`'s `Redirect`
  to a component that renders its `href` as text so you can assert on it.)
  **Test first:** Write `index.test.tsx` asserting: empty repo → redirects to `/(onboarding)/welcome`;
  seeded onboarded repo → redirects to `/(tabs)/profile`.
  **Done when:** Gate tests pass. App still builds (`npm run ios` boots — it will error on missing
  route files until Step 12/13; that's expected, so **do this and Step 12–13 together before a device
  build**, but commit after tests pass).
  **Commit:** `Add root profile gate and provider wiring`

---

### Step 12: Onboarding stack skeleton

**Status:** pending
**What:** Create the `(onboarding)` route group with a Stack layout and five empty screens so
routing resolves.
**Files:**

- `src/app/(onboarding)/_layout.tsx` — `<Stack screenOptions={{ headerShown: false }} />`.
- `src/app/(onboarding)/welcome.tsx`, `sign-up.tsx`, `alias.tsx`, `avatar.tsx`, `keypass.tsx` —
  each a minimal `ThemedView` with a `ThemedText` label for now (filled in Steps 15–19).
  **Test first:** N/A structurally, but add a trivial render test per screen only once it has
  behaviour (Steps 15–19). For now no test.
  **Done when:** `npx tsc --noEmit` clean; routes resolve.
  **Commit:** `Scaffold onboarding stack and screens`

---

### Step 13: Tabs group with native tabs + placeholders

**Status:** pending
**What:** Create the `(tabs)` group. Adapt the existing `src/components/app-tabs.tsx` NativeTabs
pattern into `(tabs)/_layout.tsx` with five triggers: `profile`, `maps`, `groups`, `directory`,
`insights`. Wire the four deferred screens to `ComingSoon`.
**Files:**

- `src/app/(tabs)/_layout.tsx` — NativeTabs (copy the color logic from `app-tabs.tsx`).
- `src/app/(tabs)/profile.tsx` — placeholder for now (built in Step 19).
- `src/app/(tabs)/maps.tsx|groups.tsx|directory.tsx|insights.tsx` — each renders
  `<ComingSoon title="…" />`.
  **Icons:** reuse the two existing icons in `assets/images/tabIcons/` as temporary placeholders, or
  pull the five real icons from Figma (node `586-11326`). Leave a `// TODO(figma): final tab icons`
  if using placeholders.
  **Test first:** N/A for the native tab bar (framework-owned, can't unit test). The `ComingSoon`
  screens are covered by Step 10.
  **Done when:** `npx tsc --noEmit` clean. Now do a device build: `npm run ios` and `npm run android`
  should launch, land on onboarding (no profile yet), and the tab bar renders after you stub through.
  **Commit:** `Add tabs group with native tabs and placeholders`

---

### Step 14: Retire starter files

**Status:** pending
**What:** Delete the now-unused starter scaffolding so there's no dead code (AGENTS.md).
**Files (delete):** `src/app/explore.tsx`, `src/components/app-tabs.tsx`,
`src/components/app-tabs.web.tsx`. Remove any now-unused imports/assets they referenced (check
`src/components/web-badge.tsx`, `hint-row.tsx`, `external-link.tsx`, `ui/collapsible` usage — delete
only if nothing imports them; use search to confirm).
**Test first:** N/A. Rely on `npx tsc --noEmit` + `npm run lint` to catch dangling imports.
**Done when:** Type-check and lint clean; app still builds and routes.
**Commit:** `Remove starter demo screens and JS tab bar`

---

### Step 15: Welcome carousel screen (TDD)

**Status:** pending
**What:** Build the swipeable intro. A horizontal pager (use a `FlatList` with `horizontal pagingEnabled`,
or `react-native-reanimated`/`ScrollView` — keep it simple with `FlatList`) of value-prop slides
with progress dots and a "Get started" button on the last slide that navigates to `sign-up`.
**Files:** `src/app/(onboarding)/welcome.tsx`, `src/app/(onboarding)/welcome.test.tsx`.
**Test first:** Render `welcome`; assert the first slide's headline text renders and a "Get started"
control exists; fire press on "Get started" and assert `router.push`/`router.navigate` was called
with `'/(onboarding)/sign-up'` (mock `expo-router`'s `useRouter`).
**Match Figma** node `586-11326` for copy, colors, imagery.
**Done when:** Welcome tests pass; screen matches Figma reasonably.
**Commit:** `Add welcome carousel screen`

---

### Step 16: Sign-up screen (TDD)

**Status:** pending
**What:** Email + password form with real-time validation. "Continue" disabled until both valid; on
submit, call `signUp(email, password)` then navigate to `alias`.
**Files:** `src/app/(onboarding)/sign-up.tsx`, `src/app/(onboarding)/sign-up.test.tsx`.
**Test first:**

- Render inside `ProfileProvider` (fake repo). Assert "Continue" is disabled initially.
- Type an invalid email → assert an inline error shows and "Continue" stays disabled.
- Type a valid email + valid password → assert "Continue" enabled.
- Press "Continue" → assert `signUp` was called with the entered values and navigation to
  `'/(onboarding)/alias'` occurred. (Spy on the provider action by injecting a fake repo and
  asserting the resulting draft, or mock `useProfile`.)
  **Done when:** Sign-up tests pass.
  **Commit:** `Add sign-up screen with live validation`

---

### Step 17: Alias screen (TDD)

**Status:** pending
**What:** Alias input + **Generate** button + live validation; "Continue" calls `setAlias` and
navigates to `avatar`.
**Files:** `src/app/(onboarding)/alias.tsx`, `src/app/(onboarding)/alias.test.tsx`.
**Test first:**

- Press **Generate** → assert the input's value updates to a valid alias (mock the alias generator
  to return a fixed value so the assertion is deterministic).
- Type an invalid alias → error shows, "Continue" disabled.
- Valid alias + "Continue" → `setAlias` called with the value, navigate to `'/(onboarding)/avatar'`.
  **Done when:** Alias tests pass.
  **Commit:** `Add alias screen with generate button`

---

### Step 18: Avatar registry + selection screen (TDD)

**Status:** pending
**What:** A bundled avatar registry and a selection grid. "Continue" (disabled until one is picked)
calls `setAvatar` and navigates to `keypass`.
**Files:**

- `src/constants/avatars.ts` — `export const AVATARS = [{ id, source }, ...]` referencing bundled
  images (export from Figma into `assets/images/avatars/`).
- `src/app/(onboarding)/avatar.tsx`, `src/app/(onboarding)/avatar.test.tsx`.
  **Test first:** Render; assert "Continue" disabled; press an avatar → assert it shows a selected
  state (e.g. `toHaveStyle`/an accessibility state) and "Continue" enabled; press "Continue" → assert
  `setAvatar` called with that id and navigation to `'/(onboarding)/keypass'`.
  **Done when:** Avatar tests pass.
  **Commit:** `Add avatar selection screen`

---

### Step 19: Keypass screen (TDD)

**Status:** pending
**What:** Finalize onboarding: call `completeOnboarding()`, render the keypass card (alias, avatar)
with a real QR from `buildQrPayload(alias, localId)`, and provide a "Done" action that routes to
`/(tabs)/profile`.
**Files:** `src/app/(onboarding)/keypass.tsx`, `src/app/(onboarding)/keypass.test.tsx`.
**Test first (mock `react-native-qrcode-svg` to a simple component that renders its `value` prop as
text):**

- On mount (or on a "Generate keypass" press, matching Figma), assert `completeOnboarding` runs and
  the profile becomes onboarded.
- Assert the QR component received a `value` equal to `buildQrPayload(profile.alias, profile.localId)`.
- Press "Done" → assert navigation to `'/(tabs)/profile'` (use `router.replace`).
  **Done when:** Keypass tests pass; a device build shows a scannable QR.
  **Manual check:** scan the QR with a phone; it should decode to the JSON `{ v, alias, localId }`.
  **Commit:** `Add keypass screen with scannable QR`

---

### Step 20: Profile home screen (TDD)

**Status:** pending
**What:** The post-onboarding home. Shows alias, avatar, email; lets the user view the keypass QR,
edit alias/avatar, and **Reset/Sign out** (calls `reset()` → gate sends them back to onboarding).
**Files:** `src/app/(tabs)/profile.tsx`, `src/app/(tabs)/profile.test.tsx`.
**Test first (render inside `ProfileProvider` seeded with an onboarded profile):**

- Assert alias, email, and the avatar render.
- Assert the keypass QR receives the correct `value`.
- Edit alias (open edit, change, save) → assert `setAlias` called and the new alias renders.
- Press "Reset" → assert `reset` called (and, if you render the gate, that it redirects to
  onboarding).
  **Done when:** Profile tests pass.
  **Commit:** `Add profile home with edit and reset`

---

### Step 21: Apply Figma design tokens

**Status:** pending
**What:** Replace starter theme values with the real brand. Extend `src/constants/theme.ts`
(colors, font sizes/families, spacing) from Figma node `586-11326`, and apply across the new
screens. DRY: tokens live in `theme.ts`, screens reference them — no inline hex.
**Files:** `src/constants/theme.ts`, plus touch-ups across `(onboarding)/*` and `(tabs)/profile.tsx`.
**Test first:** N/A (visual). Existing behaviour tests must **stay green** — run the full suite
after the refactor to catch regressions.
**Done when:** Screens visually match Figma; `npm test` still green; `npm run lint` clean.
**Commit:** `Apply Festival360 design tokens`

---

### Step 22: Accessibility & empty/error states pass

**Status:** pending
**What:** Add accessibility labels/roles to interactive elements and the error UI from the design's
error table (storage write failure → non-blocking "Couldn't save — try again"; QR failure →
fallback text). Keep it minimal (YAGNI) — only the states listed in the design.
**Files:** the `(onboarding)/*` and `(tabs)/profile.tsx` screens; possibly small helper in
`src/components/`.
**Test first:** Add tests asserting: a save failure (make the fake repo's `saveProfile` reject)
shows the error message and keeps the user on the screen; interactive controls expose an
`accessibilityRole`/label (`getByRole`).
**Done when:** New tests pass; suite green.
**Commit:** `Add accessibility labels and error states`

---

### Step 23: Coverage sweep

**Status:** pending
**What:** Run coverage; fill gaps on **new** code toward ~100% (AGENTS.md). Do not add tests for
framework/native chrome.
**Files:** any under-covered new file.
**Command:** `npm test -- --coverage`
**Test first:** Add the missing behaviour tests the report reveals.
**Done when:** New source files are at or near 100% line/branch coverage (excluding native tab
chrome); suite green.
**Commit:** `Fill test coverage gaps`

---

## Final step: Full validation

**Status:** pending
**What:** Full regression + manual QA on both platforms, then open a PR.
**Checks:**

- `npm test` — all green.
- `npm run lint` — clean.
- `npx tsc --noEmit` — clean.
- `npm run ios` **and** `npm run android`: complete the full loop —
  welcome → sign-up → alias (Generate) → avatar → keypass (QR renders) → profile; edit alias;
  Reset → returns to welcome; relaunch after completing → **auto-resumes** to profile.
- Scan the keypass QR with a phone → decodes to `{ v: 1, alias, localId }`.
  **Test first:** N/A — verifies all previous tests.
  **Done when:** CI green, PR open against `main`, `/review festival360-app` requested.

---

## Step completion log

| Step  | Commit | Completed |
| ----- | ------ | --------- |
| 0     |        |           |
| 1     |        |           |
| 2     |        |           |
| 3     |        |           |
| 4     |        |           |
| 5     |        |           |
| 6     |        |           |
| 7     |        |           |
| 8     |        |           |
| 9     |        |           |
| 10    |        |           |
| 11    |        |           |
| 12    |        |           |
| 13    |        |           |
| 14    |        |           |
| 15    |        |           |
| 16    |        |           |
| 17    |        |           |
| 18    |        |           |
| 19    |        |           |
| 20    |        |           |
| 21    |        |           |
| 22    |        |           |
| 23    |        |           |
| Final |        |           |

---

## Appendix — quick reference

- **Add a route:** create `src/app/<group>/<name>.tsx`; it's auto-registered. Navigate with
  `router.push('/(group)/name')` (typed).
- **Read/write profile in a screen:** `const { profile, setAlias } = useProfile();` — never import
  storage libs in a screen.
- **Theme a component:** `const theme = useTheme();` then `theme.text`, `theme.background`, etc.;
  spacing via `Spacing.three`.
- **Run one test file:** `npm test -- src/utils/validators.test.ts`.
- **If a native module explodes in a test:** it needs a mock in `jest.setup.ts` (see Step 2).
