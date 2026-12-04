<div align="center">

<img src="https://img.icons8.com/?size=100&id=30840&format=png&color=808080" alt="Apple Icon" width="64" />

# Apple Developer Academy Challenges

[![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)](https://developer.apple.com/swift/)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-blue?style=flat-square&logo=swift)](https://developer.apple.com/xcode/swiftui/)
[![Core ML](https://img.shields.io/badge/Core%20ML-000000?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/documentation/coreml)
[![SwiftData](https://img.shields.io/badge/SwiftData-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/xcode/swiftdata/)
[![CloudKit](https://img.shields.io/badge/CloudKit-38BDF8?style=flat-square&logo=icloud&logoColor=white)](https://developer.apple.com/icloud/cloudkit/)

[Overview](#overview) • [Challenges at a Glance](#challenges-at-a-glance) • [Getting started](#getting-started) • [Repository Structure](#repository-structure)

</div>

## 🌟 Overview & My Journey

<img align="right" src="./profile.jpeg" alt="Mohamed Morad at Apple Developer Academy" width="280" style="border-radius: 10px; margin-left: 20px; margin-bottom: 10px;" />

Officially the **first Egyptian at the Apple Developer Academy Bali!** 🇪🇬

When I started my journey leaving Egypt on the Indonesian UII scholarship, I couldn't have predicted this milestone. Out of 5,000+ applicants from all around the world, I'm thrilled to be one of the 220 accepted into this international cohort. 

This repository documents my time embracing the Apple ecosystem—spanning both design and SwiftUI development. Most folders are self-contained Xcode projects that demonstrate incremental learning and skill acquisition. I'm excited to see where my curiosity and passion lead me to build in this new chapter on a global stage.

**GO BIG, OR GO HOME!** ✨

> [!NOTE]
> Challenges 0–4 contain self-contained projects with their own detailed `README.md`, code breakdowns, and screenshots. Challenges 5 and 6 (the Final Challenge) are curated showcase folders linking to Sortla's public team repository and documenting Digitale's private final-challenge project.

<br clear="both"/>

## Challenges at a Glance

| # | Folder | App Name | Core Concepts |
|---|---|---|---|
| 0 | [`AppleAcademy-Ch0-PrimeShift`](./AppleAcademy-Ch0-PrimeShift) | PrimeShift (2 Screen App) | `NavigationStack`, `List`, `HStack`, `Image`, assets |
| 1 | [`AppleAcademy-Ch01-HelpAnAcademyFriend`](./AppleAcademy-Ch01-HelpAnAcademyFriend) | Individual Design (Sketch) | UI/UX design, Sketch artboards, design-to-dev handoff |
| 2 | [`AppleAcademy-Ch02-ContactsAppRemix`](./AppleAcademy-Ch02-ContactsAppRemix) | Contacts | `Dictionary(grouping:)`, sectioned `List`, toolbar, search |
| 3 | [`AppleAcademy-Ch03-Nutrition`](./AppleAcademy-Ch03-Nutrition) | Numo (Gym Nutrition Tracker) | Modular architecture, SwiftUI, health goals |
| 4 | [`AppleAcademy-Ch04-iStack`](./AppleAcademy-Ch04-iStack) | Distill (iPadOS Painting App) | `CoreGraphics`, `PencilKit`, `AVFoundation`, iPadOS UI |
| 5 | [`AppleAcademy-Ch05-Sortla`](./AppleAcademy-Ch05-Sortla) | Sortla (Smart Waste-Sorting Kiosk) | YOLOv8 Core ML, `BeliefEngine`, AprilTag gating, Private Cloud Compute judge |
| 6 (Final) | [`AppleAcademy-Ch06-Digitale`](./AppleAcademy-Ch06-Digitale) | Digitale (Family Screen-Time Deals) | Swift 6, SwiftData migrations, CloudKit sync, `AGENTS.md` agentic workflow, Vision & Core ML, CI guardrails |

## Challenge Summaries

### Challenge 0 — PrimeShift
The first individual challenge completed. Built to maintain manual motorcycle maintenance checkups and log the learning journey of how to ride a manual motorcycle.

### Challenge 1 — Help an Academy Friend
A team project focused on UI/UX design using Sketch. This challenge taught empathy and user-centered design, resulting in an individual design file with artboards and UI components ready for developer handoff.

### Challenge 2 — Contacts
A clone and remix of Apple's Contacts app built in two stages: a static version for structure and a dynamic version powered by `Dictionary(grouping:)` for scalability.

### Challenge 3 — Numo (Gym Nutrition Tracker)
An iOS application designed to help gym-goers track their daily nutrition. It emphasizes a clean separation of concerns and robust UI development using a modular SwiftUI architecture.

### Challenge 4 — Distill (iPadOS Painting & Multimedia)
An iPadOS application combining CoreGraphics and PencilKit for a responsive canvas, alongside AVFoundation for a rich media experience.

### Challenge 5 — Sortla (Smart Waste-Sorting Kiosk)
Built with a 5-person team around Bali's three-bin waste rules ([`JavohirMX/waste-sort`](https://github.com/JavohirMX/waste-sort)). Pairs on-device Core ML YOLOv8 segmentation with a multi-frame `BeliefEngine`, fail-closed AprilTag lid gating, and a log-only Private Cloud Compute judge for auditable retraining exports. See [`AppleAcademy-Ch05-Sortla`](./AppleAcademy-Ch05-Sortla).

### Challenge 6 (Final Challenge) — Digitale (Family Screen-Time Agreements)
Our final Sunrise Challenge project (`cocolemon`), built by a 6-person team to help parents and children co-create screen-time deals instead of fighting over lockouts. An iPad landscape-first Swift 6 app with zero third-party SDKs, where I set up the team's `AGENTS.md` agentic engineering workflow (`scripts/check.sh` hooks, vendored skills, and `xcode-27` CI) alongside versioned SwiftData migrations, hardened CloudKit sync, and interactive deal sealing ([App Store](https://apps.apple.com/id/app/digitale/id6835331964) · [digitaleapp.vercel.app](https://digitaleapp.vercel.app)). See [`AppleAcademy-Ch06-Digitale`](./AppleAcademy-Ch06-Digitale).

## Getting started

To explore the challenges locally, follow these steps:

> [!IMPORTANT]
> You need a Mac with Xcode 15+ installed to run the SwiftUI projects.

1. Clone the repository:
```bash
git clone https://github.com/mo7morad/My_Apple-Developer-Academy_Journey.git
```

2. Open any challenge in Xcode:
```bash
# Challenge 0 — PrimeShift
open AppleAcademy-Ch0-PrimeShift/MyFirstBaliApp/MyBaliApp.xcodeproj

# Challenge 2 — Contacts Remix
open AppleAcademy-Ch02-ContactsAppRemix/Contacts.xcodeproj

# Challenge 3 — Numo
open AppleAcademy-Ch03-Nutrition/Numo.xcodeproj

# Challenge 4 — Distill
open AppleAcademy-Ch04-iStack/Distill/Distill.xcodeproj
```

3. Pick a simulator (iPhone or iPad) and press **⌘ R** to run.

To explore **Challenge 5 (Sortla)** locally from its public team repository:

```bash
git clone https://github.com/JavohirMX/waste-sort.git
open waste-sort/waste-sort.xcodeproj
```

> [!NOTE]
> **Challenge 6 (Digitale)** lives in a private team repository (`cocolemon`) and is live on the [App Store](https://apps.apple.com/id/app/digitale/id6835331964); you can explore its architecture, visuals, and engineering breakdown in [`AppleAcademy-Ch06-Digitale/README.md`](./AppleAcademy-Ch06-Digitale/README.md) and at [digitaleapp.vercel.app](https://digitaleapp.vercel.app).

## Repository Structure

```
My_Apple-Developer-Academy_Journey/
├── AppleAcademy-Ch0-PrimeShift/
├── AppleAcademy-Ch01-HelpAnAcademyFriend/
├── AppleAcademy-Ch02-ContactsAppRemix/
├── AppleAcademy-Ch03-Nutrition/
├── AppleAcademy-Ch04-iStack/
├── AppleAcademy-Ch05-Sortla/
└── AppleAcademy-Ch06-Digitale/
```
