<div align="center">

<img src="ReadmeAssets/icon.webp" alt="Digitale App Icon" width="104" />

# Digitale — Guided Family Screen-Time Deals (Final Challenge) 🍋✨

[![Swift 6](https://img.shields.io/badge/Swift-6-F05138?style=flat-square&logo=swift&logoColor=white)](https://developer.apple.com/swift/)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-blue?style=flat-square&logo=swift)](https://developer.apple.com/xcode/swiftui/)
[![SwiftData](https://img.shields.io/badge/SwiftData-000000?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/xcode/swiftdata/)
[![CloudKit](https://img.shields.io/badge/CloudKit-0A84FF?style=flat-square&logo=icloud&logoColor=white)](https://developer.apple.com/icloud/cloudkit/)
[![Vision & Core ML](https://img.shields.io/badge/Vision%20%26%20Core%20ML-6366F1?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/machine-learning/)
[![Zero 3rd-Party SDKs](https://img.shields.io/badge/3rd--Party%20SDKs-0-22C55E?style=flat-square)](#architecture--privacy-by-design)

[Overview](#overview--the-story) • [Project Facts](#project-facts) • [Family Deal Flow](#the-story--family-deal-flow) • [Architecture](#architecture--privacy-by-design) • [Agentic Workflow](#agentic-engineering-workflow) • [My Contributions](#my-contributions) • [Engineering Highlights](#engineering-highlights--tradeoffs) • [Links](#links--showcase-structure)

</div>

> [!NOTE]
> **Digitale** (team repository codename `cocolemon`) is our **Challenge 6 & Final Challenge (Sunrise Challenge)** at the Apple Developer Academy @ BINUS Bali (Oct – Nov 2026). The team's source repository is currently **private** to protect shared team artwork and App Store / CloudKit release identifiers, so this folder documents the product, system architecture, and my engineering contributions (`125+` commits on `development`).

## Overview & The Story

<div align="center">
  <img src="ReadmeAssets/story-scene-og.jpg" alt="Digitale interactive family story scene illustrating digital habits" width="85%" />
</div>

Screen-time limits fail when parents impose them one-sidedly without explaining the *why*, turning healthy digital boundaries into daily arguments.

**Digitale** is an iPad landscape-first native **Swift 6** app built by our 6-person team with **zero third-party SDKs** and full **English & Indonesian** support. Instead of silent device lockouts, Digitale brings parent and child together on the same screen—reading illustrated narrated stories, playing reflection quizzes and sorting games, co-writing a family "deal", sealing it interactively, walking through **Assistive Access** setup, and checking in weekly over private iCloud sync.

## Project Facts

| Fact | Details |
|---|---|
| **Challenge** | Challenge 6 / Final Challenge (Sunrise Challenge, Oct – Nov 2026) |
| **Team** | 6-person Academy team (codename `cocolemon`) |
| **Platform & Stack** | iPadOS & iOS · Swift 6 (strict concurrency, `@MainActor` isolation) · SwiftUI · SwiftData · CloudKit · `NSUbiquitousKeyValueStore` · Apple Vision & Core ML · Swift Testing |
| **Dependencies** | Zero third-party SDKs — 100% native Apple frameworks |
| **My Role** | Agentic engineering workflow lead (`AGENTS.md`, hooks & vendored skills), persistence & SwiftData migrations, CloudKit / iCloud sync hardening, deal session continuity, CI guardrails, sealing & accessibility polish |
| **Website** | [digitaleapp.vercel.app](https://digitaleapp.vercel.app) |
| **Case Study** | [moemorad.vercel.app/work/digitale](https://moemorad.vercel.app/work/digitale/) |

## The Story & Family Deal Flow

```mermaid
flowchart LR
  pick["Select Child & Topic"] --> story["Illustrated Story (EN/ID Narration & Word Highlights)"]
  story --> activity["Quiz & Sorting Activity"]
  activity --> deal["Build Deal & Check-In Schedule"]
  deal --> seal["Co-Seal (Photo / Dual-Thumb / Dual-Ink)"]
  seal --> follow["Assistive Access Setup & Weekly Check-Ins"]
```

<table>
  <tr>
    <td width="120" align="center">
      <img src="ReadmeAssets/koko.webp" alt="Koko mascot character from Digitale" width="96" />
    </td>
    <td>
      <strong>Co-Use First, Not Surveillance:</strong> Kids pick from custom family mascot avatars (like <em>Koko</em>) and walk through bilingual (English & Indonesian) illustrated stories with synchronized word-by-word narration highlights, interactive quizzes, and drag-and-drop sorting games before agreeing on a rule together.
    </td>
  </tr>
</table>

## Architecture & Privacy by Design

All family profiles, stories, and agreements stay strictly on-device and in the family's private iCloud database—with zero external backend servers, zero tracking, and zero third-party frameworks. When iCloud entitlements or network access are unavailable, the app automatically falls back to local-only storage without blocking the family session.

```text
Digitale/
├── App/           # AppDelegate, AppRouter, deep-link routing & notifications
├── Models/        # FamilySchemaV1, FamilyStore, Child, Deal, Rule, Topic, CloudKit KVS
├── DesignSystem/  # Tokens, reusable liquid-glass components & balanced SFX/narration
├── Features/
│   ├── Onboarding/# Animated splash, guided tour & child dashboard
│   ├── Topics/    # Topic catalog, rule preview cards & coming-soon gates
│   ├── Session/   # Narrated stories, karaoke word highlights, quizzes & sorting game
│   ├── Sealing/   # Family Photo, simultaneous dual-thumb hold & dual signature pads
│   ├── Deals/     # Active/scheduled deals, check-in reminders & revisions
│   ├── Profiles/  # Family & child profile management
│   └── Settings/  # Language toggle, iCloud status & Assistive Access setup guide
├── Localization/  # English & Indonesian string catalogs + localized topic content
└── DigitaleTests/ # Swift Testing suites (schema migrations, sync, sealing & flow logic)
```

## Agentic Engineering Workflow

Because six teammates shared a Swift 6.4 / iOS 27 repository while using different AI coding agents (Claude Code, Codex, and Xcode agents), I designed and set up the project's end-to-end **agentic engineering operating system** from day one so every AI-assisted change stayed small, reviewable, grounded in current Apple SDKs, and mechanically verified before human review.

```mermaid
flowchart LR
  rules["AGENTS.md + CLAUDE.md"] --> skills["Vendored Skills & Apple SDK Lookup"]
  skills --> edit["Agent Edit / Xcode MCP Write"]
  edit --> hook["PostToolUse Hook (scripts/check.sh)"]
  hook --> verify["Scaled Checks (#Preview + Simulator + digitale-review)"]
  verify --> pr["Human-Approved Git & PR Template"]
  pr --> ci["GitHub Actions CI (xcode-27 iPad Pro)"]
```

### What `AGENTS.md` Enforced & Why

| Failure Mode (6-Dev Team + AI) | Rule / Skill in `AGENTS.md` | Why It Mattered |
|---|---|---|
| AI code slop, over-abstraction & SOLID/MVVM drift | `clean-code-guard` + `ponytail` (later distilled with `test-guard` into `digitale-review`) | Kept diffs minimal (YAGNI — e.g., an enum case instead of a premature protocol), enforced strict View/ViewModel/Model boundaries, and made every PR easy for a teammate to explain |
| Bloated or tautological AI-generated tests | `test-guard` + `swift-testing-expert` (folded into `digitale-review`) | Enforced behavior-named Swift Testing (`@Test`/`#expect`) checking real caller behavior with zero sleeps, zero network flakiness, and zero test-the-implementation noise |
| Outdated pre-iOS 27 / Swift 6.4 API hallucinations | *"Look them up, don't recall them"* + `swiftui-expert-skill` + `swift-concurrency` | Required verifying Apple symbols in Xcode docs, Apple Markdown docs, WWDC transcripts, or `.swiftinterface` SDK headers under `@MainActor` default isolation |
| Hardcoded styles, PII leaks, wrong terms & broken signing | `scripts/check.sh` via `.claude/settings.json` `PostToolUse` hook + `xcode-27` CI | Caught 8 recurring mistakes mechanically on every edit (`Edit`, `Write`, Xcode MCP writes) before a human ever opened the PR |
| Unreviewable mega-diffs & unverified "it passes" claims | Plan-first (3+ files), ~200-line step cap, `RenderPreview`, simulator walkthroughs & read-only git default | Forced small explainable steps, visual `#Preview` + iPad landscape/Dynamic Type checks, and explicit human approval before any git write |
| Prompt bloat & inconsistent agent setups across teammates | Token-budgeted `AGENTS.md` (`CLAUDE.md` → `@AGENTS.md`) + vendored `.agents/skills/` (`skills-lock.json`) | Kept every line lean (*"add a rule only after an agent repeats a mistake; route to skills, never paste them"*) so every teammate's Claude Code or Codex ran the exact same versioned rules |

### How the System Worked in Practice

1. **Token-Budgeted Single Source of Truth (`AGENTS.md` + `CLAUDE.md`)**
   - `CLAUDE.md` loads `@AGENTS.md` directly so every agent reads one concise, version-controlled rulebook encoding **Swift 6.4** concurrency defaults (`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`, zero third-party SDKs), feature-sliced MVVM (`Views/`, `ViewModels/`, `Models/`), strict domain vocabulary (`Child`, `Parent`, `Deal`, `Rule`, `Topic`, `Story`, `Quiz`, `Seal`, `Check-in`), Figma `[DONE]`-frame gating, and settled choices in `docs/decisions.md`.

2. **Vendored, Hash-Locked Team Skills (`.agents/skills/` + `skills-lock.json`)**
   - Originally vendored 6 pinned MIT-licensed skills into the repo so every teammate had the exact same guardrails: `clean-code-guard`, `test-guard`, `ponytail`, `swiftui-expert-skill`, `swift-concurrency`, and `swift-testing-expert`. The team later consolidated `clean-code-guard` and `test-guard` into a tailored `digitale-review` skill enforcing Digitale's own layer, design-system, privacy, and Swift Testing rules without bloating prompts.

3. **Real-Time Mechanical Guardrails (`scripts/check.sh` + `.claude/settings.json` `PostToolUse` Hook)**
   - Wired `scripts/check.sh --hook` to run automatically after every `Edit`, `Write`, `XcodeWrite`, and `XcodeUpdate` call—and across all tracked Swift files in CI—blocking 8 failure classes: hardcoded SwiftUI styles outside `DesignSystem/Tokens/`, ViewModels importing `SwiftUI`, missing `#Preview` blocks in `Views/`, vague names (`Manager`, `Helper`, `Utils`, `Common`, `Handler`), logging calls (`print`, `debugPrint`, `dump`, `NSLog`), off-glossary `kid` copy, stale `*Placeholder.swift` files, and hardcoded `DEVELOPMENT_TEAM` overrides in `project.pbxproj`.

4. **Grounded iOS 27 Lookup, Human-Gated Git & Scaled CI Parity**
   - Agents verify Apple APIs against live documentation (`developer.apple.com` allowlisted) or `.swiftinterface` SDK headers, default to read-only git with explicit approval required for mutating commands, never log children's PII or attach AI `Co-Authored-By` trailers, and scale verification from unit tests and `digitale-review` to `RenderPreview`, iPad landscape / Dynamic Type simulator walkthroughs, `.github/pull_request_template.md`, and Apple Silicon `xcode-27` GitHub Actions CI.

## My Contributions

1. **Team-Wide Agentic Engineering Workflow & CI Guardrails**
   - Authored the shared `AGENTS.md` + `CLAUDE.md` rulebook to stop common AI failure modes across a 6-developer team: vendored **`clean-code-guard`** (preventing AI slop and over-abstraction), **`test-guard`** (preventing bloated/tautological tests), **`ponytail`** (smallest YAGNI diff), and Swift 6.4 / SwiftUI / Swift Testing skills (later distilled into `digitale-review`), paired with mandatory iOS 27 SDK doc verification, plan-first ~200-line steps, `RenderPreview` + simulator hand-off checks, and read-only git defaults requiring human approval for writes.
   - Wired `scripts/check.sh` into both a Claude Code `PostToolUse` edit hook and GitHub Actions (`xcode-27` CI) to mechanically catch hardcoded styles, `SwiftUI` imports in ViewModels, missing `#Preview`s, children's PII logging, vague names, and personal `DEVELOPMENT_TEAM` signing overrides in `project.pbxproj` (moving personal signing into gitignored `Config/Local.xcconfig`).
   - Executed the repository-wide **CocoLemon → Digitale** project, target, and documentation cleanup while keeping the team's registered App ID and CloudKit container continuity intact.

2. **SwiftData Persistence, Schema Migrations & Session Continuity (`FamilySchemaV1`, `FamilyStore`, `Deal`)**
   - Implemented versioned SwiftData persistence (`v0 → v1` migration plan) and deterministic Swift Testing suites verifying that unversioned local stores migrate cleanly to Schema v1 and failed saves roll back atomically with zero partial or orphan records.
   - Persisted encrypted in-progress deal steps across app exits and CloudKit sync so families can leave mid-session (for example, to configure iOS **Assistive Access** in Settings) and resume at the exact step on return.

3. **CloudKit & iCloud Key-Value Sync Hardening**
   - Monitored CloudKit sync state from app launch, preserving downloaded records across transient network drops, syncing preferences and onboarding completion via `NSUbiquitousKeyValueStore`, initializing debug schemas cleanly, and falling back gracefully to local-only persistence when offline or unentitled.

4. **Interactive Sealing, Accessibility & Polish**
   - Contributed to the three interactive co-sealing experiences—**Family Photo**, **simultaneous dual-thumb pact**, and **dual signature pads**—alongside VoiceOver accessibility audits, Dynamic Type scaling, responsive iPad/iPhone layouts, and splash/navigation polish.

## Engineering Highlights & Tradeoffs

- **Honest Fairness Tradeoff in Photo Sealing:** Our initial photo-sealing implementation paired Apple **Vision** face detection (requiring exactly 2 faces) with a custom **6.7 KB** on-device Core ML classifier trained on 8,000 FairFace crops (0.8 confidence threshold). Across 10,954 unseen FairFace faces, false seals stayed low (3.8% children, 5.5% adults), but retake rates reached ~25–27% for Black, East Asian, and Southeast Asian adults even after ethnic-group balancing. Surfacing that limitation drove the team's later shift toward fast, topic-specific hand-sign verification (such as a peace sign or pinky promise) backed by a persistent live camera preview.

## Links & Showcase Structure

- **Live Website:** [digitaleapp.vercel.app](https://digitaleapp.vercel.app)
- **Full Engineering Case Study:** [moemorad.vercel.app/work/digitale](https://moemorad.vercel.app/work/digitale/)
- **Interactive Story Demo Video:** [moemorad.vercel.app/videos/digitale-stories.mp4](https://moemorad.vercel.app/videos/digitale-stories.mp4)

```text
AppleAcademy-Ch06-Digitale/
├── README.md
└── ReadmeAssets/
    ├── icon.webp
    ├── koko.webp
    └── story-scene-og.jpg
```
