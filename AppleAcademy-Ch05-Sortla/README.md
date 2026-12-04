<div align="center">

<img src="ReadmeAssets/app-icon.png" alt="Sortla App Icon" width="110" />

# Sortla (ECOdyssey) — Smart Waste-Sorting Kiosk ♻️

[![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)](https://developer.apple.com/swift/)
[![SwiftUI](https://img.shields.io/badge/SwiftUI-blue?style=flat-square&logo=swift)](https://developer.apple.com/xcode/swiftui/)
[![Core ML](https://img.shields.io/badge/Core%20ML-000000?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/documentation/coreml)
[![YOLOv8](https://img.shields.io/badge/YOLOv8--seg-22C55E?style=flat-square)](https://github.com/ultralytics/yolo-ios-app)
[![Private Cloud Compute](https://img.shields.io/badge/Private%20Cloud%20Compute-6366F1?style=flat-square&logo=apple&logoColor=white)](https://security.apple.com/blog/private-cloud-compute/)
[![iPadOS & iOS](https://img.shields.io/badge/iPadOS%20%26%20iOS-0A84FF?style=flat-square&logo=apple&logoColor=white)](https://developer.apple.com/ipados/)

[Overview](#overview--the-story) • [Team & Links](#team--production-repository) • [How It Works](#how-it-works) • [My Contributions](#my-contributions) • [Benchmarks & Learnings](#benchmarks--engineering-learnings) • [Visuals](#visuals) • [Getting Started](#getting-started)

</div>

> [!NOTE]
> This folder is a curated showcase so this journey repository stays lightweight without duplicating ~110 MB of Core ML `.mlpackage` weights.
> - **Production team repository (`main` — exhibition kiosk build):** [JavohirMX/waste-sort](https://github.com/JavohirMX/waste-sort)
> - **PCC Judge, BeliefEngine & clean-crop audit branch:** [`feat/clean-training-crops`](https://github.com/JavohirMX/waste-sort/tree/feat/clean-training-crops)
> - **Marketing website:** [sortla-org.github.io/Sortla-Website](https://sortla-org.github.io/Sortla-Website/) ([repo](https://github.com/mo7morad/Sortla-Website))
> - **Full engineering case study:** [moemorad.vercel.app/work/sortla](https://moemorad.vercel.app/work/sortla/)

## Overview & The Story

Standing in front of three waste bins in Bali (**Organic**, **Residual**, and **Recyclable**), people constantly hesitate—not because they cannot name the item in their hand, but because local sorting policy (Pergub 47/2019) depends on **contamination and material rules** (for instance, food-soiled wrappers go to residual while clean, dry plastic or cardboard goes to recyclable).

**Sortla (ECOdyssey)** was built by our 5-person team at the Apple Developer Academy @ BINUS Bali to remove that guesswork at the bin. Mounted overhead on an iPad or iPhone (or paired with a USB-C webcam), the kiosk runs **100% on-device YOLOv8 instance segmentation** via Core ML, highlighting the target bin on a live HUD alongside optional spoken confirmations, per-bin CoreHaptics, Siri App Intents, barcode assist, photo sorting, and recoverable overlay/CSV session logs.

<div align="center">
  <img src="ReadmeAssets/station.jpg" alt="Sortla smart waste-sorting kiosk station with overhead iPad and three bins" width="70%" />
</div>

## Team & Production Repository

| Fact | Details |
|---|---|
| **Challenge** | Challenge 5 — ECOdyssey / Sortla (Apple Developer Academy @ BINUS Bali) |
| **Team** | 5-person Academy team |
| **Production App (`main`)** | [JavohirMX/waste-sort](https://github.com/JavohirMX/waste-sort) (team exhibition kiosk build) |
| **Extended Branch** | [`feat/clean-training-crops`](https://github.com/JavohirMX/waste-sort/tree/feat/clean-training-crops) (59 commits covering BeliefEngine, AprilTag gating, PCC judge & dataset exports) |
| **Website** | [sortla-org.github.io/Sortla-Website](https://sortla-org.github.io/Sortla-Website/) ([source](https://github.com/mo7morad/Sortla-Website)) |
| **Case Study** | [moemorad.vercel.app/work/sortla](https://moemorad.vercel.app/work/sortla/) |

<div align="center">
  <img src="ReadmeAssets/exhibition-team.webp" alt="Sortla exhibition team demoing the live waste-sorting kiosk" width="80%" />
</div>

## How It Works

```mermaid
flowchart LR
  camera["Camera / USB-C Webcam"] --> yolo["YOLOv8-seg (Core ML)"]
  yolo --> tracker["DetectionTracker"]
  tracker --> belief["BeliefEngine"]
  appearance["Appearance Prior"] -.-> belief
  recheck["Zoom Re-check"] -.-> belief
  belief --> gate["AprilTag Lid Gate & BinGuide"]
  gate --> output["Live HUD, Voice & Haptics"]
  belief -. "Async log-only" .-> pcc["PCC Judge (Private Cloud Compute)"]
  pcc --> exports["Auditable 448px Training Exports"]
```

Every camera frame runs locally through Core ML and `DetectionTracker` (confirmation hits, IoU association, EMA smoothing). Each confirmed track maintains a recency-decayed class belief inside `BeliefEngine`, fusing raw detections with an appearance prior and native-resolution zoom re-checks for uncertain objects. When the kiosk needs a second opinion for future retraining—without ever slowing down or altering the live screen—an asynchronous, **log-only** Private Cloud Compute judge records auditable verdicts and 448px crops.

| Model Class | Target Bin | Sorting Guidance (Bali Policy) |
|---|---|---|
| `organic` | **Organic** (Green / Brown) | Food scraps, peels, garden and plant matter |
| `residual` | **Residual** (Black / Grey) | Tissues, diapers, styrofoam, sachets, soiled or unsure items |
| `clean_inorganic` | **Recyclable** (Blue / Yellow) | Empty, dry plastic, metal, glass, and clean paper/cardboard |
| `dirty_recyclable` | **Overlay Guidance** | Recyclable material with possible food/drink residue—rinse to recycle, or drop in residual as-is |

## My Contributions

While the team built the YOLOv8 dataset/weights, kiosk UI, recording pipeline, and physical station, I owned the **decision architecture, deposit gating, cloud second-opinion judge, and evaluation benchmarks**:

1. **Multi-Frame `BeliefEngine` & Deterministic Bake-Off (`Core/Detection`, `Core/Evaluation`)**
   - Built a per-object, recency-decayed belief tracker fusing YOLOv8 detections with a box-sampled appearance prior and a native-resolution zoom re-check pass for low-margin items.
   - Enforced an honest uncertainty contract: a bin is only announced when the top class clears both an absolute confidence threshold and a runner-up margin; otherwise, the item stays marked unsure and guides users to the residual bin.
   - Created `BinDecisionBakeOffTests`, a deterministic frame-replay harness comparing `BeliefDecisionStrategy` against `LegacyConfidenceStrategy` using **confidently-wrong verdicts** as the primary gate (**1 vs. 3** on the bundled mix, including an intentional 3-second occlusion trap where legacy wins to keep tradeoffs honest).

2. **Fail-Closed AprilTag Lid Gating & Deposit Tracing (`Core/AprilTag`, `Core/Zones`)**
   - Gated throw feedback and deposit scoring strictly on verified AprilTag bin-open evidence so closed lids or background motion do not trigger false throws.
   - Added blur-lost flight crediting for drawer-style bins and live drop-reason diagnostics to trace exactly why deposits counted or were filtered out.

3. **Log-Only Private Cloud Compute Judge & Retraining Loop (`Core/Intelligence/PCCJudge`, `specs/001`–`003`)**
   - Designed an asynchronous, strictly log-only second-opinion arbiter on Apple's **Private Cloud Compute** (`specs/001`), ensuring zero live-kiosk latency penalty and **zero fabricated fallback answers** when PCC is offline, rate-limited, or times out.
   - Implemented evidence-based learned bin-routing overrides (`specs/002`), confident-verdict auditing (`specs/003`), sharpest-frame crop selection, track settlement (so one physical item never logs duplicate judge records), bounded quota-aware queues, and fine-tune-ready 448px JPEG + JSONL/CSV dataset exports.

## Benchmarks & Engineering Learnings

- **13-Photo Bali Policy Benchmark (5/13 vs. 13/13):** Running a 3-axis evaluation across 13 real Bali waste captures revealed that on-device **Apple Foundation Models** scored **61.5%** on object identification, **46.2%** on material, and only **5/13 (38.5%)** on local Bali sorting policy—compared to **13/13 (100%)** from **Private Cloud Compute**. Measuring that gap honestly drove our hybrid architecture: fast on-device Core ML for live sorting, backed by a silent PCC teacher for dataset refinement.
- **~80% Faster Diagnostic PCC Round-Trip (6–8s → ~1.3s):** Diagnostic PCC calls were stalling near the 10-second timeout while live judge calls finished quickly. Tracing both pipelines uncovered a crop-size drift: the diagnostic screen was sending **1,024px** crops while production used **448px**. Unifying both paths on shared 448px 8-bit sRGB JPEG encoding constants cut round-trip latency to **~1.3s**.
- **Isolating OS Beta Mach Traps (`PCCVisionGate`):** Early iOS 27 beta builds triggered an uncatchable `EXC_BAD_ACCESS` inside FoundationModels image attachments due to Xcode/OS beta SDK drift. Bisecting with a text-only probe isolated the fault to the attachment path, so image calls sit behind an opt-in gate (default OFF) to keep the kiosk un-crashable across beta updates.

## Visuals

<table>
  <tr>
    <td align="center"><img src="ReadmeAssets/detect-organic.webp" alt="Live organic detection at 89% confidence" width="320" /><br /><sub><strong>Organic (89%)</strong> — Overhead live detection</sub></td>
    <td align="center"><img src="ReadmeAssets/detect-recyclable.webp" alt="Live recyclable detection at 96% confidence" width="320" /><br /><sub><strong>Recyclable (96%)</strong> — Clean cardboard / dry packaging</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="ReadmeAssets/detect-residual.webp" alt="Live residual detection at 89% confidence" width="320" /><br /><sub><strong>Residual (89%)</strong> — Non-recyclable waste</sub></td>
    <td align="center"><img src="ReadmeAssets/detect-boundary-flip.webp" alt="Boundary case flipping to residual at 61% confidence" width="320" /><br /><sub><strong>Boundary Case (61%)</strong> — Honest uncertainty routing</sub></td>
  </tr>
</table>

<div align="center">
  <img src="ReadmeAssets/yolo-dataset.webp" alt="448px academy training crops paired with Private Cloud Compute judge verdicts" width="85%" />
  <br /><sub><em>448px academy crops paired with log-only Private Cloud Compute teacher verdicts for YOLOv8 retraining.</em></sub>
</div>

## Getting Started

To build and run the full Sortla application locally:

> [!IMPORTANT]
> Requires a Mac with Xcode including the **iOS 26.5+** SDK. The Simulator builds and runs unit tests, while live camera sorting, USB-C webcams, and recording require a physical iPhone or iPad.

```bash
# 1. Clone the team repository
git clone https://github.com/JavohirMX/waste-sort.git
cd waste-sort

# Optional: inspect the extended PCC Judge & clean-crop audit branch
git checkout feat/clean-training-crops

# 2. Open in Xcode
open waste-sort.xcodeproj
```

To run the Swift Testing suite from the command line:

```bash
xcodebuild test -scheme waste-sort \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro,OS=26.5'
```

## Showcase Folder Structure

```text
AppleAcademy-Ch05-Sortla/
├── README.md
└── ReadmeAssets/
    ├── app-icon.png
    ├── detect-boundary-flip.webp
    ├── detect-organic.webp
    ├── detect-recyclable.webp
    ├── detect-residual.webp
    ├── exhibition-team.webp
    ├── station.jpg
    └── yolo-dataset.webp
```
