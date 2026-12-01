<p align="center">
  <img src="art/logo.svg" width="108" height="108" alt="Fleench Logo" />
</p>

<h1 align="center">Fleench</h1>

<p align="center">
  <strong>Instant, in-context explanations for anything on your Android screen.</strong>
</p>

<p align="center">
  <a href="https://android.com"><img src="https://img.shields.io/badge/Platform-Android%209.0%2B-blue?style=flat-square" alt="Platform" /></a>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Language-Kotlin-purple?style=flat-square" alt="Language" /></a>
  <a href="https://github.com/ogboNoble001/fleench"><img src="https://img.shields.io/badge/Build-Passing-brightgreen?style=flat-square" alt="Build" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-slate?style=flat-square" alt="License" /></a>
</p>

---

## What is Fleench?

Have you ever been reading a tweet, a Reddit thread, an article, or a fast-moving group chat and stumbled across a word, acronym, internet slang, or complicated phrase you did not quite understand?

Normally, you have to leave what you are doing, switch apps, open a web browser, type it out, and hope you find a definition that matches how the word was actually used.

Fleench removes all of that friction.

It places a tiny, subtle floating bubble resting quietly on the edge of your screen. Whenever you see something unfamiliar, simply drag the bubble over the text. A precise crosshair snaps directly to the word or sentence. When you release your finger, a beautiful frosted-glass card slides up with a concise, direct explanation grounded in the exact context of what you are reading :)

---

## How It Works

1. **Drag**: Pull the floating bubble resting on the edge of your screen toward any word or phrase.
2. **Snap**: Hold briefly (`300ms`) for the precision crosshair to lock onto a word, then drag in any direction—even across wrapped lines—to select a multi-word phrase or sentence. Near the right or bottom edges of your screen, the crosshair automatically flips direction so you can reach edge text comfortably.
3. **Understand**: Lift your thumb. A clean explanation card slides up with definitions, pronunciation, and context-aware meaning.
4. **Ask Anything**: Type directly into the follow-up chat at the bottom of the card. The cursor and keyboard stay ready after every reply so you can keep asking without re-tapping.
5. **Tap Anytime**: Tap the floating bubble without dragging to reopen your latest session—or bring up a fresh Ask AI panel even if you haven't selected anything yet.

---

## Highlights

- **True In-Context Understanding**: Fleench does not just spit out textbook definitions. It reads the surrounding text on screen so it can tell you what a word actually means in that specific situation.
- **Slang and Culture Aware**: From standard vocabulary to fast-evolving internet terms, slang, portmanteaus, and acronyms, Fleench understands modern language and never refuses to explain.
- **Edge-Aware Crosshair**: Keeps a comfortable North-West offset in the middle of the screen so your thumb never blocks the text, and smoothly flips East or South near the right and bottom bezels so edge words stay easy to reach.
- **Seamless Session Memory**: Closing the panel via the floating bubble, `X`, Back button, or drag handle automatically saves your conversation so a single tap on the bubble brings you right back where you left off.
- **Smart Sheet Physics & Jitter-Free Chat**: Velocity-aware drag handling distinguishes gentle resizing from intentional swipe-to-dismiss, while synchronized keyboard animations slide the card smoothly without focus loss.
- **Non-Intrusive Edge Resting**: When idle, Fleench hugs the side bezel as a minimal edge tab (`35dp` default peek, adjustable from `14dp` to `54dp`). Customize its resting side, vertical position, size, opacity, and peek width in settings.
- **Offline Typography**: Uses custom Outfit fonts bundled directly inside the APK for crisp readability without external font downloads.

---

## Privacy by Design

Fleench relies on Android's native Accessibility Service framework for one reason: Android does not allow an app to inspect text in other apps without Accessibility permission.

- Fleench only inspects text when you actively touch the bubble and point at a word.
- It never monitors background typing or passwords.
- It never logs or sells your personal activity. Your reading stays yours ;)

---

## Getting Started

### Prerequisites

- An Android device running Android 9.0 (Pie / API 28) or higher.
- Ready to go out of the box — zero account creation or setup required.

### Installation

1. Download the latest APK from the [Releases](https://github.com/ogboNoble001/fleench/releases) section.
2. Open the APK on your Android device and install it.
3. Open the **Fleench** app.
4. Customize your bubble size, resting side, opacity, or peek width if desired.
5. Tap the toggle to enable the Fleench Accessibility Service.
   *(On Android 13+, if the system restricts the service, go to Settings &gt; Apps &gt; Fleench &gt; tap the three dots in the top-right &gt; choose "Allow restricted settings", then turn the service on).*

---

## Building from Source

To compile the APK yourself using Android Studio or the command line:

```bash
# Clone the repository
git clone https://github.com/ogboNoble001/fleench.git
cd fleench/WordExplainer/WordExplainer

# Copy and fill in your API keys
cp secrets.properties.example secrets.properties

# Build debug APK
./gradlew assembleDebug
```

The compiled APK will be located at:
`app/build/outputs/apk/debug/app-debug.apk`

---

## Technical Architecture

- **Platform**: 100% Kotlin, targeting Android 14 (API 34) with backward compatibility to Android 9 (API 28).
- **Universal Text Recognition Engine**: Bundled, on-device Google ML Kit Latin Text Recognition (100% offline and private) via `AccessibilityService.takeScreenshot` (API 30+) with `WindowMetrics` coordinate alignment, plus automatic fallback to the `AccessibilityNodeInfo` tree on older devices.
- **Overlay Window**: Custom `TYPE_ACCESSIBILITY_OVERLAY` managed directly through `WindowManager` with zero third-party UI dependencies.
- **Touch & Hit-Testing**: Y-weighted Euclidean distance word-snapping (`300ms` lock-on, backward dead-zone, and dynamic edge-flipping crosshair geometry) with reading-order block sorting.
- **Sheet & Keyboard Physics**: `VelocityTracker`-backed resize vs. dismiss gesture handling paired with hardware-accelerated `WindowInsetsAnimation.Callback` synchronized to the soft input method (IME), ensuring smooth keyboard transitions and continuous `EditText` focus retention.
- **AI Engine**: Low-latency inference pipeline with `reasoning_effort` tuning and automatic Google Gemini `generateContent` fallback.

---

## Contributing & Feedback

Found a bug or have a UX suggestion? Open an issue or pull request on [GitHub](https://github.com/ogboNoble001/fleench/issues).

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
