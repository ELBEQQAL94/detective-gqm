# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A React Native noir detective game built with Expo (SDK 54). Players solve cases by reading swipeable clue cards, then committing to a single suspect as the guilty party. Cases are static and pre-written for MVP (V1). Targets Android (primary), iOS, and web.

Full MVP design: `docs/plans/2026-04-09-detective-ai-mvp/design.md`
Design system + screen mockups: `design-schema/`

## Commands

```bash
npm install          # Install dependencies
npx expo start       # Start dev server (Expo Go / dev client)
expo run:android     # Run on Android emulator/device
expo run:ios         # Run on iOS simulator/device
npm run lint         # Run ESLint via expo lint
npx expo-doctor      # Check for Expo config issues
```

**EAS Builds:**
```bash
eas build --platform android --profile preview --local    # Local APK build
eas build --platform android --profile production         # Production build via EAS cloud
```

CI/CD runs `eas build --platform android --profile preview --local` on every push to `main` via `.github/workflows/`.

## Architecture

### Routing

Uses **Expo Router** (file-based routing). All screens live under `app/`:

- `app/_layout.tsx` — Root Stack layout, wraps everything in `SafeAreaProvider`
- `app/(game)/` — Game flow screens:
  - `index.tsx` — Home / Case Board (active dossiers, user rank)
  - `case-intro/[id].tsx` — Case intro (title, location, timer start)
  - `clues/[id].tsx` — Clue cards (swipeable, typewriter animation)
  - `suspects/[id].tsx` — Suspect selection (single locked commit)
  - `result/[id].tsx` — Result screen (flip card reveal + explanation)
- `app/(auth)/` — Auth screens (login, register) — V1 stub

### Constants Pattern

All string literals and design tokens are extracted into `constants/`:

| File | Contents |
|------|----------|
| `constants/screens.ts` | `Screens`, `ScreensName`, `ScreensTitle` — route paths and labels |
| `constants/theme.ts` | `Colors`, `Fonts`, `Spacing` — design tokens from the Noir Dossier design system |
| `constants/errors.ts` | `Messages` — validation and error strings |
| `constants/titles.ts` | `Titles` — button and action labels |
| `constants/game.ts` | `Ranks`, `RankThresholds`, `TimerDefaults`, `CaseStatus` — game domain constants |

Always use these constants instead of inline strings or numbers.

**Never hardcode domain string values inline.** Any string that represents a domain concept (rank, case status, clue type, difficulty) must be defined in `constants/` and referenced from there.

**No magic numbers.** Any number that carries meaning (timer limit, points threshold, rank threshold) must be named and defined in `constants/game.ts`.

**Before creating a helper inside a component folder, ask: could this be used elsewhere?** If yes, it belongs in `utils/`. Only create a component-specific helper when the logic is truly exclusive to that one component.

### Components

- `components/ui/` — Shared primitive wrappers only (`CustomText`, `CustomView`, `FlipCard`, `TypewriterText`, etc.). Generic enough to be used across multiple screens.
- `components/clues/` — Clue card variants: `EvidenceCard`, `TestimonyCard`, `AudioCard`, `TraceCard`
- `components/suspects/` — `SuspectCard`, `SuspectRow`
- `components/case/` — `CaseDossierCard`, `CaseStatusBadge`, `TimerBar`
- `components/profile/` — `RankBadge`, `PointsDisplay`, `RankProgressBar`

### Types

- `types/case.ts` — `Case`, `Clue`, `Suspect` interfaces
- `types/user.ts` — `UserProgress` interface
- `types/enums/` — `CaseStatus`, `ClueType`, `Difficulty`, `Rank` enums

### External Services

`services/` holds backend integrations:
- `services/api.ts` — Axios instance (base URL, interceptors)
- `services/cases.ts` — Fetch cases by rank level
- `services/submissions.ts` — Submit answer, receive result
- `services/progress.ts` — Get/update user rank and points

### Path Aliases

`@/` maps to the project root (configured in `tsconfig.json`). Use `@/constants/...`, `@/components/...`, `@/services/...` etc. for all internal imports.

### Styling

`StyleSheet.create()` per component. Use `Colors`, `Fonts`, `Spacing` from `constants/theme.ts` for all design tokens. Never hardcode hex values or font names inline — always reference the theme constants.

### Design System

The project uses the **"Noir Dossier"** design system. See `design-schema/case_file_noir/DESIGN.md` for full spec. Key rules:
- `0px` border radius everywhere
- No border strokes — tonal shifts only
- Noise grain overlay on surfaces
- Ink-smudge shadows (large blur, low opacity)
- Fonts: `Epilogue` (headlines), `Space Grotesk` (body/labels)
- All 6 MVP screen mockups live in `design-schema/` as HTML files — use them as the implementation reference

## Agent Rules

- **Never generate game logic — always ask the engineer to write it.** Any logic that computes points, rank thresholds, timer expiry, case outcome derivation, or scoring must be written and verified by the engineer, not auto-generated by the agent. The agent may scaffold the structure and propose the logic, but must stop and ask for confirmation before writing any calculation. Wrong game logic silently shows incorrect results to users.

- **Never scan `node_modules/`.** Never search, grep, glob, or read any file inside `node_modules/`. Always restrict file searches to the project source. If a search accidentally returns `node_modules` results, discard them.
- **Never run commands automatically.** The agent must not execute shell commands (e.g. `npm`, `npx`, `git`, `rm`) on its own. Include commands in plan steps as instructions for the engineer to run manually.
- **Never include git commands in plans.** Do not add `git add`, `git commit`, `git push`, or any git command to plan steps. When a task is complete, ask the engineer to commit manually. Git commands are the engineer's responsibility.
- **Never delete files.** When a file needs to be removed, tell the engineer which file to delete and why — do not run `rm` or any equivalent command. Example: "Please delete `components/categories/SpendingChart.tsx` — it was created for per-category donuts that are no longer needed since the Statistics screen already has aggregate charts."
- **Never run `npm test` or any test command.** Tests must always be run manually by the engineer. Never invoke `jest`, `npm test`, `npx jest`, or any variant under any circumstance.
- **Write unit tests for every bug fix and new feature.** Place tests in `__tests__/` using a filename matching the module under test (e.g., `__tests__/notificationFilters.test.ts` for `utils/notificationFilters.ts`). Only test pure functions — do not mock business logic. Tests for time-dependent logic must use `jest.useFakeTimers()` and `jest.setSystemTime()`. After writing tests, remind the engineer to run `npm test` manually.
- **Explain every change before making it.** Before editing or creating any file, state what is being changed and why. Wait for user confirmation before proceeding.
- **Always walk through code logic with the engineer before writing it.** For every non-trivial function, explain the logic line by line and wait for the engineer's review and approval before writing the code. Never write a function the engineer hasn't explicitly confirmed.
- **Never use `console.log` or `Sentry.logger` directly.** Always use the `logger` utility from `utils/logger.ts`. It routes to `console` in dev and `Sentry.logger` in production. `Sentry.captureException` is the only Sentry call allowed outside of `logger.ts`.
- **Use `useScreenLogger` on every screen.** Call `useScreenLogger(ScreensName.XxxScreen)` at the top of every screen component. This logs screen views in dev and adds Sentry breadcrumbs in production, building a navigation trail before any crash.
- **Fix crashes at the source — do not mask them with ErrorBoundary.** Write defensive null checks, guard missing data with safe defaults, and use `?? fallback` patterns. `Sentry.wrap` in `_layout.tsx` already captures unhandled crashes in production. The `useApp()` hook throws in dev (catches programming mistakes) and returns a safe no-op default in production (prevents user-facing crashes from a missing provider).
- **When analysing a bug, always identify the root cause before proposing a fix.** State which file and line is the source of the problem, why it causes the symptom, and what the minimal correct fix is. Do not patch symptoms.
- **When a test fails, classify it before touching any code.** State whether it is an *expected failure* (test asserts old behavior that was intentionally changed — fix the test) or a *regression* (new code broke existing correct behavior — fix the code). Never update a test to make it pass without first confirming the behavior change was intentional.
- **Keep plan docs in sync with implementation.** Whenever a change deviates from or extends the original plan — new files, renamed files, architectural decisions, added constants — update the relevant plan document before moving to the next task. Mark completed tasks with ✅. Document the actual decision made, not just the original intent.

## Code Style & Architecture Rules

### Component Design
- **Smart / dumb split:** Screens and parent components own state and logic (smart). Child components only receive props and render (dumb). A component must never fetch or mutate data it could receive as props.
- **One component per file.** A file must export exactly one component. No helper components defined in the same file. If a form or screen needs sub-components (e.g. progress summaries, section cards), each must live in its own file and be imported. Shared styles across sibling components must be extracted to a co-located `*Styles.ts` file.
- **One `useEffect` per file.** If more than one side effect is needed, split into separate hooks or components.
- **Keep components small.** If a component exceeds ~100 lines, split it. Each component does one thing.
- **Always pass a stable `key` prop** (e.g. `key={item.id}`) to any component whose internal state must reset when the data identity changes. Missing `key` causes `useState` to retain stale values across re-renders with new props — a common source of forms showing wrong data.
- **Arrow function style** for all components and functions:
  ```ts
  const MyComponent: FC<Props> = ({ name }) => { ... }
  const calculate = (x: number): number => x * 2;
  ```

### Naming
- **PascalCase** for component files: `SpendingCard.tsx`, `GoalCard.tsx`, `ProgressBar.tsx`.
- **camelCase** for non-component files (hooks, utils, context, services): `useCategories.ts`, `appContext.ts`, `logger.ts`.
- **PascalCase** for component names and types/interfaces.
- **camelCase** for variables, functions, and props.
- **UPPER_SNAKE_CASE** for constants (already followed in `constants/`).
- **No abbreviated or ambiguous parameter names.** Use full descriptive names: `lastBillAmount` not `last`, `currentMonth` not `cur`, `categoryId` not `id` when context is ambiguous. Every parameter name must be self-explanatory without needing to read the function body.

### Comments
- Avoid verbose or obvious comments. Do not comment what the code already says.
- Only comment **why**, never **what**. If the logic needs a "what" comment, simplify the logic instead.

### SOLID Principles
- **Single Responsibility:** Each file/component/function has one reason to change.
- **Open/Closed:** Extend behavior through props/composition, not by modifying existing components.
- **Dependency Inversion:** Components depend on props/context interfaces, not concrete implementations.

### Functional Programming
- Prefer pure functions — same input always produces same output, no side effects.
- Use `map`, `filter`, `reduce` over imperative loops.
- Never mutate state directly. Always return new objects/arrays.
- Derive values from state rather than storing redundant state.

### Performance & Hooks
- **Use `memo`** to wrap components that receive stable props — prevents unnecessary re-renders when parent state changes unrelated to the child.
- **Use `useCallback`** for functions passed as props to memoized child components.
- **Use `useMemo`** for expensive derived values (e.g. filtered lists, computed totals).
- **Avoid infinite `useEffect` loops** — never put objects, arrays, or functions created inline in the dependency array. Derive stable primitives or use `useCallback`/`useMemo` first. If a value should only run once, use an empty dependency array `[]` and document why.

### React Native Best Practices
- Use `StyleSheet.create()` for all styles — never inline style objects.
- Use `Colors`, `Spacing`, `Radius` from `constants/theme.ts` — never hardcode values.
- Always handle loading and empty states explicitly.
- Wrap touch targets in `TouchableOpacity`, not bare `View`.
- Use `ScrollView` with `showsVerticalScrollIndicator={false}` for scrollable content.
- Use `KeyboardAvoidingView` on screens with text inputs to prevent keyboard overlap.
- Always set `accessibilityLabel` on interactive elements.
- Never use `any` type — use proper TypeScript types or `unknown`.

## Game Domain Definitions

### Case Outcomes

| Outcome | Condition | Points | Retry? |
|---------|-----------|--------|--------|
| **Solved** | Correct suspect, within time | Full points | No |
| **Solved (slow)** | Correct suspect, low time remaining | Partial points | No |
| **Unsolved** | Wrong suspect selected | 0 | Yes — from Case Board |
| **Cold Case** | Timer expired, no selection | 0 | Yes — from Case Board |

### Clue Types

| Type | Description | UI treatment |
|------|-------------|-------------|
| **evidence** | Factual scene observation | Typewriter text, default case-file style |
| **testimony** | Witness statement | Labeled "Witness: [Name]", quote style |
| **audio** | Phone call or recording | Waveform visual + play button, transcript typewriters in as audio plays |
| **trace** | Physical evidence | Image + short typewriter description below |

### Rank Progression

| Rank | Cases unlocked |
|------|----------------|
| **Rookie** | Petty theft, stolen pets, neighborhood disputes |
| **Detective** | Robbery, fraud, disappearances |
| **Senior Detective** | Complex fraud, missing persons |
| **Inspector** | Murder, heist |
| **Chief Inspector** | Cold cases inspired by real-world events |

- User starts as Rookie by default
- Points earned unlock the next rank — thresholds defined in `constants/game.ts`
- Unsolved/Cold cases stay on the Case Board for retry after ranking up

## Architecture Philosophy

This project follows:

- Feature-first organization
- Dumb UI components + smart screens
- Business logic in services
- Constants centralization
- Strict typing everywhere

## Code Generation Rules

When generating code:

- prefer simple solutions
- avoid unnecessary abstractions
- do not introduce new dependencies without justification
- reuse existing utilities when possible
- follow existing project patterns before inventing new ones
- **Use `axios` for all HTTP requests.** Never use `fetch` directly. `axios` is the standard HTTP client for this project.

## Development Workflow

When implementing a feature:

1. Analyse the request
2. Identify affected modules
3. Propose a short implementation plan
4. Wait for approval
5. Implement step-by-step
6. Review code for performance and edge cases

## Code Generation Guardrails

When generating code:

1. Always search existing components before creating new ones.
2. Prefer modifying existing files rather than duplicating logic.
3. Do not introduce new libraries unless absolutely necessary.
4. Keep implementations minimal and readable.
5. Follow existing patterns in the repository before inventing new patterns.
6. If unsure about architecture, ask for clarification before coding.

## Change Safety Rules

Before modifying code:

1. Identify all affected files.
2. Explain the change briefly.
3. Implement minimal changes.
4. Avoid modifying unrelated files.
5. Preserve existing APIs and interfaces.
6. If a breaking change is required, explain why.

## Architecture Constraints

The following rules must never be violated:

- Screens own state and logic
- UI components must remain pure and receive props
- Business logic must not live in UI components
- Constants must not be duplicated
- Types must be defined in the types directory

## Self Review

After implementing code, review it for:

- unnecessary complexity
- duplicated logic
- missing edge cases
- performance issues
- type safety

## Versioning Rules

The version is set in `app.json` under `expo.version`. Update it on every meaningful change following semver (`MAJOR.MINOR.PATCH`):

| Change type | Version part | Example trigger |
|-------------|-------------|-----------------|
| Bug fix | **PATCH** `0.0.x` | Fix a crash, wrong calculation, broken UI element |
| New feature | **MINOR** `0.x.0` | New screen, new component, new user-facing behaviour |
| System redesign or new phase | **MAJOR** `x.0.0` | Architectural overhaul, moving to a new phase of the product roadmap |

**Rules:**
- After fixing one or more bugs in a session, bump the patch version in `app.json` before closing the task.
- After adding a new feature, bump the minor version and reset patch to 0.
- After a system-level redesign or phase change, bump the major version and reset minor + patch to 0.
- Never skip a version bump — every merged change must be reflected in the version.
- The version in `app.json` is the single source of truth. Do not change it in `package.json` or anywhere else independently.

## Forbidden Patterns

Never do the following:

- inline style objects
- direct state mutation
- using `props.x` — always destructure: `({ x }) => ...` not `(props) => props.x`
- business logic inside UI components
- multiple components in one file
- useEffect dependency hacks
