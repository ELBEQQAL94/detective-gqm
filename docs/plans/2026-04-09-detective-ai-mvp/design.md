# DetectiveAI — MVP Design

**Date:** 2026-04-09
**Version:** 1.0 (MVP)

---

## Overview

A noir-themed detective game for mobile (React Native / Expo). Users read swipeable clue cards, then commit to a single suspect as the guilty party. Cases are static and pre-written for MVP. Requires network. Validates the core gameplay loop before investing in AI generation and offline support.

---

## MVP Scope

### In (V1)
- Static pre-written cases, same for all users
- Swipeable clue cards with typewriter animation (text, witness testimony, audio/phone call, physical traces)
- Suspect row with single locked commit
- Countdown timer per case
- Card flip result reveal + explanation
- Points system (speed-based)
- Level progression (Rookie → ranks up with points)
- Requires network connection to submit

### Out (V2+)
- AI-generated cases per user
- AI-generated suspect portraits
- Offline mode + answer sync queue
- Global leaderboard
- Badges system

---

## Core Game Loop

```
App Open
   ↓
Home / Case Board  (list of available cases for current level)
   ↓
Case Intro  (title, location, date, context)  →  timer starts on "Start Investigation"
   ↓
Clue Cards  (swipeable, typewriter animation, timer visible)
   ↓
Suspect Selection  (row of cards, single commit, "Submit" button)
   ↓
Result Screen  (card flip → Solved / Unsolved / Cold Case + explanation + points)
   ↓
Home  (updated score + rank progress)
```

---

## Progression System

| Rank | Unlocks |
|------|---------|
| Rookie | Petty theft, stolen pets, neighborhood disputes |
| Detective | Robbery, fraud, disappearances |
| Senior Detective | Complex fraud, missing persons |
| Inspector | Murder, heist |
| Chief Inspector | Cold cases inspired by real-world events |

- User starts as **Rookie** by default
- Earning enough points triggers rank-up animation and unlocks next level cases
- Insufficient points → user retries unsolved cases from the Case Board

---

## Case Outcomes

| Outcome | Condition | Points | Can Proceed? |
|---------|-----------|--------|--------------|
| Solved | Correct answer within time | Full points | Yes |
| Solved (slow) | Correct answer, low time remaining | Partial points | Yes |
| Unsolved | Wrong answer | 0 | Yes — retry later |
| Cold Case | Timer expired | 0 | Yes — retry later |

Unsolved and Cold Cases remain on the Case Board for retry after ranking up.

---

## Screen Flow

### 1. Splash / Onboarding
- App logo + detective noir intro animation
- First launch only: brief explanation of how to play

### 2. Home / Case Board
- User rank + points at top
- List of cases: title, difficulty tag, status (Unsolved / Solved / Cold Case)
- Locked cases shown greyed out (insufficient rank)

### 3. Case Intro
- Case title, location, date
- One-line context ("A jewel was stolen from the Grand Hotel...")
- "Start Investigation" button — starts countdown timer

### 4. Clue Cards
- Full-screen swipeable cards
- Progress indicator: "Clue 2 of 5"
- Countdown timer top-right — turns red under 30 seconds
- Swipe or arrow buttons to navigate
- Four card types, each with a distinct visual treatment:
  - **Evidence** — typewriter text, default case-file style
  - **Witness Testimony** — labeled "Witness: [Name]", typewriter text with a quote style
  - **Audio / Phone Call** — waveform visual + inline play button, transcript appears as audio plays
  - **Trace** — physical evidence image (photo/illustration) + short typewriter description below

### 5. Suspect Selection
- Horizontal scrollable row of suspect cards
- Each card: avatar illustration + name + role (e.g. "John — Butler")
- Tap to select — highlighted border, one selection only
- "Submit" button appears after selection — locked once tapped
- Timer still running

### 6. Result Screen
- Flip card animation → green ✓ Solved or red ✗ Unsolved
- Points earned displayed
- Explanation: "John is guilty because clue 3 stated he left at 9pm..."
- Rank progress bar updates
- "Next Case" button

---

## Data Model

```ts
interface Case {
  id: string
  title: string
  location: string
  date: string
  difficulty: 'easy' | 'medium' | 'hard'
  level: number          // minimum rank level required to unlock
  timeLimit: number      // seconds allowed
  clues: Clue[]
  suspects: Suspect[]
  guiltyId: string       // matches a suspect id — stored server-side only
  explanation: string    // revealed after result
}

interface Clue {
  id: string
  type: 'evidence' | 'testimony' | 'audio' | 'trace'
  text: string           // typewriter text content (transcript for audio)
  order: number          // swipe sequence
  // testimony only
  witnessName?: string
  // audio only
  audioUrl?: string
  // trace only
  imageUrl?: string
  imageCaption?: string
}

interface Suspect {
  id: string
  name: string
  role: string           // e.g. "Butler", "Neighbor"
  avatarUrl: string      // static illustration for MVP
}

interface UserProgress {
  userId: string
  rank: 'rookie' | 'detective' | 'senior_detective' | 'inspector' | 'chief_inspector'
  points: number
  solvedCases: string[]
  unsolvedCases: string[]
}
```

> **Note:** `guiltyId` is never sent to the client. Answer verification happens server-side only.

---

## Technical Architecture (MVP)

**Frontend:**
- React Native / Expo (SDK 54)
- Expo Router for navigation
- Local state + AsyncStorage for user progress
- Axios for all HTTP requests

**Backend:**
- REST API (Node.js)
- Endpoints: fetch cases by level, submit answer, get user progress
- Cases and correct answers stored server-side
- Returns result + explanation after answer submission

**Answer flow:**
1. User selects suspect → stored locally
2. On submit → POST to server with `{ caseId, suspectId }`
3. Server compares against stored `guiltyId` → returns `{ correct: boolean, explanation: string, pointsEarned: number }`
4. Client triggers card flip with result

---

## UI Design

> Full design system defined in `design-schema/case_file_noir/DESIGN.md`.
> All 6 MVP screens have HTML mockups in `design-schema/` — use these as the source of truth for implementation.

**Design System: "The Noir Dossier"**

| Token | Value | Purpose |
|-------|-------|---------|
| `background` | `#131313` | Base — dark void |
| `primary` | `#FFFFFF` | Harsh interrogation light |
| `primary-fixed` | `#B22A27` | Red accent — dried blood / redacted ink |
| `primary-fixed-dim` | `#8F0E12` | CTA press state |
| `tertiary-fixed` | `#775A19` | Brass — interactive metal elements |
| `surface-container-high` | `#2A2A2A` | Card / dossier surfaces |
| `on-surface-variant` | `#C6C6C6` | Secondary text |

**Typography:**
- Headlines: `Epilogue` — bold, uppercase, newspaper 1948 feel
- Body + Labels: `Space Grotesk` — typewriter rhythm

**Core Rules:**
- `0px` border radius everywhere — sharp, no curves
- No border strokes — tonal shifts define separation
- Noise grain overlay at 2–3% opacity on all surfaces
- Ink-smudge shadows: large blur (40–60px), low opacity — never standard drop shadow
- Asymmetric card padding for off-kilter, evidence-tossed-on-desk feel
- No blue or green — success uses white light, error uses red tokens

**Screen Mockups (HTML):**
- `design-schema/splash_screen/` — cinematic noir splash, START CASE CTA
- `design-schema/home_screen/` — Active Dossiers bento grid, user rank badge
- `design-schema/case_intro/` — case title, location, timer start
- `design-schema/clues_screen/` — swipeable clue cards
- `design-schema/suspects_screen/` — suspect row, single commit
- `design-schema/result_screen/` — flip card reveal

**Difficulty scaling (V1 static, V2+ AI-driven):**
- Easy: 2–3 suspects, clear clues
- Medium: 4–5 suspects, 1–2 red herrings
- Hard: 6+ suspects, multiple misleading clues

---

## Error Handling

| Scenario | Behaviour |
|----------|-----------|
| Timer runs out | Auto-submit with no selection → Cold Case → show explanation → proceed |
| No network on submit | "No connection" toast — answer held, user retries when connected |
| All level cases completed, insufficient points | Prompt to retry unsolved cases |
| App closed mid-case | Timer pauses, case resumes on reopen |
| Wrong answer | Case marked Unsolved → explanation shown → available for retry |

---

## V2+ Roadmap

- AI case generation per user (Claude API for story/clues, DALL·E for suspect portraits)
- **Interrogation mode** — user taps a suspect before committing to enter a chat-style Q&A; suspect responds with AI-generated answers based on their alibi and personality; adds a full investigation layer before the final commit
- Offline-first: cases cached locally, answers synced on reconnect
- Global leaderboard
- Badges system (e.g. "5 cases solved in a row", "First murder solved")
- User-generated case sharing
