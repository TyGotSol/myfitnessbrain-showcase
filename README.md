# MyFitnessBrain: Local-First iOS Fitness and Nutrition App with a Guardrailed AI Coach

**Tyriq Gholston** | Raleigh, NC | Cisco CCNA (Dec 2026) | Cisco CCST Networking | CompTIA Security+ (in progress) | AAS Cybersecurity, Wake Tech

MyFitnessBrain is an iOS fitness and nutrition app I built that keeps all personal data on the device. It has no backend and no user accounts, and it includes an AI coach ("Brain") that can read and write the on-device SQLite database through 21 local tools, with each risky action gated by user approval.

This repo is a public showcase. The source code is private, and I can grant read-only access on request during interviews.

---

## Overview

| | |
|---|---|
| **Type** | Local-first iOS fitness and nutrition app with an AI coach |
| **Version** | v1.1.0 (Dec 2026) |
| **Platform** | iOS |
| **Backend** | None. No server, no proxy, no user accounts. All personal data stays on the device. |
| **Distribution** | EAS Build to TestFlight, internal testers only. No public App Store link or web app. |
| **Source code** | Private |

---

## Architecture

The app runs entirely on the iPhone. The only network calls are direct ones from the app to outside APIs for AI, food data, and crash reports.

```mermaid
flowchart TB
    User(["User"])

    subgraph iPhone["iPhone: MyFitnessBrain"]
        UI["App screens<br/>Diary, Trends, Coach, More"]
        Brain["Brain AI Coach<br/>21 local tools"]
        Guards["Security Guardrail Layer<br/>Consent tokens, plausibility checks,<br/>fail-closed Health privacy,<br/>safe tool dispatch, step caps"]
        DB[("Local SQLite<br/>expo-sqlite, WAL mode")]
        Keychain[("iOS Keychain<br/>expo-secure-store")]
        Health[("Apple Health<br/>bidirectional sync")]
    end

    Anthropic["Anthropic Messages API<br/>(user's own key, BYOK)"]
    USDA["USDA FoodData Central"]
    OFF["Open Food Facts<br/>(search and barcode)"]
    Sentry["Sentry<br/>(optional, crashes only)"]

    User --> UI
    UI --> Brain
    Brain -- "tool calls" --> Guards
    Guards -- "approved reads and writes" --> DB
    UI --> DB
    UI <--> Health
    Guards -. "Health data only if sharing is on" .-> Health
    Brain -- "streaming HTTPS" --> Anthropic
    Brain -. "reads key" .-> Keychain
    UI -- "food search" --> USDA
    UI -- "food search and barcode" --> OFF
    UI -. "crash reports, no PII" .-> Sentry
```

---

## Security and Privacy Controls

These are the controls built into the app today.

| Control | How it works | Why it matters |
|---|---|---|
| **Local-first data, no accounts** | There is no backend database, server, or user account. Personal health and nutrition data stays on the device. | No central store of user data to breach. |
| **Keychain secret storage** | API keys the user supplies (Anthropic, Meta, personal USDA) are stored in the iOS Keychain with `expo-secure-store`. No AI key is bundled in the app. `.env` is gitignored. | Secrets are not left in plain storage or shipped in the app. |
| **Single-use consent tokens** | Risky AI tool actions need a consent token that expires after 30 minutes. It cannot be used automatically in the same turn without a user tap. Cancelled tokens stay refused, and the app runs only the exact stored payload. | The AI cannot take a risky action without a clear, one-time approval from the user. |
| **Deterministic guardrails** | Rule-based plausibility checks, with no AI model involved, hold doubtful writes behind a Confirm/Edit card and hard-block clearly invalid writes. | Bad data is caught by fixed rules that do not depend on the AI judging itself. |
| **Fail-closed privacy guard** | Apple Health weight data is withheld from the AI model unless Health sharing is explicitly turned on. If any check fails, the data stays hidden. | On an error, the app defaults to private. |
| **Prototype-safe tool dispatch** | Tool lookup checks only the tool's own properties, which blocks `constructor` and `__proto__` dispatch. | Stops a crafted tool name from calling code that is not a real tool. |
| **Bounded execution** | The agent loop is capped at 12 tool steps per turn, and server-side web search is capped at 3 uses. | Limits runaway loops and cost. |
| **Zero-PII telemetry** | Optional Sentry crash reporting captures crashes only, with no PII and no tracing. | Crash data does not carry personal details. |

---

## Tech Stack

| Area | Technologies |
|---|---|
| **Mobile / UI** | Expo SDK 56, React Native 0.85, React 19, TypeScript (strict mode, React Compiler, typed routes), Expo Router (4 tabs: Diary, Trends, Coach, More) |
| **On-device storage** | `expo-sqlite` in WAL mode, 14 atomic transactional migrations tracked with `PRAGMA user_version`, serialized FIFO transaction queue, 16 repository modules |
| **AI** | Direct streaming calls to the Anthropic Messages API with `expo/fetch`, using the user's own API key (BYOK). Prompt caching is on. Claude Sonnet, Opus, or Haiku can be picked in settings. |
| **Food data** | USDA FoodData Central, Open Food Facts (search and barcode) |
| **Device integrations** | Bidirectional Apple Health sync, voice input (`expo-speech-recognition`), camera barcode scanning, local notifications, recipe share-intent |
| **Reports** | CSV and PDF export |
| **Monitoring** | Optional Sentry crash reporting (crashes only, no PII, no tracing) |
| **Build and release** | EAS Build to TestFlight, CI on EAS Workflows |

---

## Engineering and Reliability

- **Local-first database:** 14 atomic migrations run in transactions, and a serialized FIFO queue keeps writes in order so two changes cannot collide.
- **Fault-isolated multi-source search:** If one food API fails, that failure is reported on its own and search keeps working with the other sources.
- **Automatic data repair:** Malformed Open Food Facts nutrition records are fixed when they are read, for example when kJ was misread as kcal.
- **Testing:** 180 test files. 137 are unit tests that run the real migrations against real SQLite, and 43 are iOS component tests.
- **Code quality gates:** Type checks with `tsc --noEmit` and ESLint set to `--max-warnings 0`.
- **AI coach checks:** An offline eval harness for the AI coach runs in CI.
- **Controlled releases:** CI runs on EAS Workflows, and a manual approval is required before any build is uploaded to TestFlight.

---

## Core Features

- **Diary / Today:** Meal logging, calorie and macro ring, exercise, water, full nutrient panel, and streaks.
- **Food logging:** Search across USDA, Open Food Facts, and saved recipes, plus barcode scanning, Quick Add, favorites, and editable gram servings.
- **Recipes:** Build from ingredients or macros only, import from video captions, and get AI recipe checks with swap suggestions.
- **Meal plans:** Weekday or 7-day plans with a checkable grocery list, and plan items can be logged to today.
- **Oracle:** Suggests foods that fit the remaining daily targets.
- **Trends and tracking:** Trends calendar, weight and metric charts, biometrics, fasting timer, supplements, workout logging, Apple Health sync, reminders, and CSV or PDF reports.
- **Brain AI Coach:** Streaming chat and voice input, 21 local tools, and approval cards before risky changes.

---

## Screenshots and Demo

<table>
  <tr>
    <td align="center">
      <img src="screenshots/today-diary.png" alt="Diary / Today screen with calorie and macro rings" width="220" /><br />
      <sub>Diary / Today screen</sub>
    </td>
    <td align="center">
      <img src="screenshots/food-search.png" alt="Food search and barcode scan screen" width="220" /><br />
      <sub>Food search or barcode scan</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="screenshots/ai-coach.png" alt="Brain AI Coach chat screen" width="220" /><br />
      <sub>Brain AI Coach chat</sub>
    </td>
    <td align="center">
      <img src="screenshots/trends.png" alt="Trends screen with monthly calendar and weight graph" width="220" /><br />
      <sub>Trends charts</sub>
    </td>
  </tr>
</table>

Video demo coming soon.

---

## Source Code

The source code is private and not open source. I can grant read-only access on request during interviews.

---

## Contact

- **LinkedIn:** [linkedin.com/in/tyriq-gholston-60397a290](https://www.linkedin.com/in/tyriq-gholston-60397a290)
- **Email:** [demeatress10@gmail.com](mailto:demeatress10@gmail.com)

*Facts in this showcase come from the MyFitnessBrain `main` branch, v1.1.0, as of Dec 2026.*
