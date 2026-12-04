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

1. **Token-Budgeted Single Source of Truth (`AGENTS.md` + `CLAUDE.md`)**
   - `CLAUDE.md` loads `@AGENTS.md` directly so every agent reads one concise, version-controlled rulebook (*"add a rule only after an agent repeats a mistake; route to skills, never paste skill content here; update via reviewed commits"*).
   - Encodes the **Swift 6.4** concurrency defaults (`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`, `SWIFT_APPROACHABLE_CONCURRENCY = YES`, zero third-party SDKs), feature-sliced MVVM layout (`Views/`, `ViewModels/`, `Models/`), strict domain vocabulary (`Child`, `Parent`, `Deal`, `Rule`, `Topic`, `Story`, `Quiz`, `Seal`, `Check-in`), Figma `[DONE]`-frame gating, and settled choices in `docs/decisions.md`.

2. **Real-Time Mechanical Guardrails (`scripts/check.sh` + `.claude/settings.json` `PostToolUse` Hook)**
   - Wired `scripts/check.sh --hook` to run automatically after every `Edit`, `Write`, `XcodeWrite`, and `XcodeUpdate` tool call—and across all tracked Swift files in CI—blocking 8 failure classes immediately:
     - Hardcoded SwiftUI style values outside `DesignSystem/Tokens/` (raw `.padding`, `.font(.system(size:))`, RGB `Color(...)`, `spacing:`, `cornerRadius:`, `frame(width:/height:)`)
     - ViewModels importing `SwiftUI` (keeping business logic cleanly unit-testable)
     - Missing `#Preview` blocks in `Views/`
     - Vague type names (`Manager`, `Helper`, `Utils`, `Common`, `Handler`)
     - Logging calls (`print`, `debugPrint`, `dump`, `NSLog`) in app code (zero children's personal data in logs)
     - Off-glossary vocabulary (`kid` instead of `child`)
     - Stale `*Placeholder.swift` files once a real Swift file lands in a feature folder
     - Hardcoded `DEVELOPMENT_TEAM` signing overrides in `project.pbxproj`

3. **Grounded iOS 27 / Apple API Lookup ("Look Them Up, Don't Recall Them")**
   - Prevented outdated API hallucinations on iOS 27 by requiring agents to verify every Apple framework symbol against Xcode documentation search, Apple's Markdown docs (`developer.apple.com` allowlisted in `.claude/settings.json`), WWDC session transcripts, or direct `.swiftinterface` SDK greps before writing code.

4. **Vendored, Hash-Locked Team Skills (`.agents/skills/` + `skills-lock.json`)**
   - Pinned shared MIT-licensed skills (`ponytail`, `swiftui-expert-skill`, `swift-concurrency`, `swift-testing-expert`) alongside a custom project reviewer (`digitale-review`), keeping agent behavior consistent across Claude Code, Codex, and teammates' machines without bloating every prompt.

5. **Human-in-the-Loop Git & Privacy Boundaries (`.claude/settings.json`)**
   - Agents default to read-only git commands and must ask human approval before any mutating git operation (`add`, `commit`, `push`, `merge`, `rebase`, `reset`, `checkout`, `switch`, `restore`, `stash`, `clean`, or branch deletion).
   - Hard `Never` rules prohibit logging children's personal data, writing secrets, adding AI `Co-Authored-By` trailers, or committing personal signing configuration.

6. **Scaled Verification, PR Hand-Off & CI Parity (`.github/pull_request_template.md` + `.github/workflows/ci.yml`)**
   - Checks scale with change size: docs link-checks → unit tests & `digitale-review` → `#Preview` rendering via Xcode MCP `RenderPreview` → simulator walkthroughs on iPad landscape and largest Dynamic Type.
   - Every PR fills a structured Definition of Done template citing Apple docs/WWDC sessions and any unchecked items, backed by GitHub Actions on an Apple Silicon `xcode-27` iPad Pro simulator runner executing `scripts/check.sh`, `build`, and `test`.

## My Contributions

1. **Team-Wide Agentic Engineering Workflow & CI Guardrails**
   - Set up the repository's end-to-end `AGENTS.md` operating system, Claude Code `PostToolUse` edit hooks, vendored skills, and PR/CI gates detailed above.
   - Eliminated personal Xcode signing conflicts across the 6-contributor repository by moving developer signing and container overrides into gitignored local `.xcconfig` files and enforcing pre-merge checks in `scripts/check.sh` + GitHub Actions that reject accidental `DEVELOPMENT_TEAM` diffs in `project.pbxproj`.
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
