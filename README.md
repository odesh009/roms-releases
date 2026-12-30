# ROMS — Official Downloads

**ROMS** is a free, local-first speech-to-text dictation app for **macOS 14.0+** (Apple Silicon & Intel Universal Binary).

## Download

- **Latest Release:** [Download ROMS v1.0.0 (macOS Universal `.dmg`)](https://github.com/odesh009/roms-releases/releases/latest)
- **Requirements:** macOS 14.0 (Sonoma) or newer • Apple Silicon (`arm64`) or Intel (`x86_64`)

## Highlights

- **100% On-Device & Private:** Audio is processed locally using `tinyasr` — never uploaded, zero tracking, zero analytics.
- **On-Demand Language Packs:** Download only the languages you need (~30–38 MB each), starting with English.
- **Live Cursor Typing:** Press `⌥⇧Space` (configurable) to speak and watch words appear and refine straight at your active cursor.
- **Minimalist Floating Bar:** Wispr Flow-style dark pill that automatically follows your live cursor across multiple monitors.
- **Rules, Dictionary & Snippets:** Deterministic filler cleanup, personal dictionary boosts, voice snippets, and searchable local history (FTS5).

## First-Time Install (Preview / Pre-Notarization Build)

1. Open `ROMS-1.0.0-universal.dmg` and drag **ROMS** into **Applications**.
2. Because this `1.0.0` preview build is **ad-hoc signed** (not yet notarized with an Apple Developer ID), macOS Gatekeeper will warn on first open:
   - Try opening **ROMS** once, then go to **System Settings → Privacy & Security → Open Anyway** *(on older macOS: right-click → **Open** → **Open**; or run `xattr -cr /Applications/ROMS.app` once in Terminal)*.
3. Follow the 4-step Setup Guide to grant **Microphone** & **Accessibility** permissions and download the English model (~34 MB).

## Support & Feedback

- **Email:** `roms@omdeshmukh.com` (also built into **ROMS → Send Feedback / Report Issue…**)
- **Privacy Policy:** https://roms.omdeshmukh.com/privacy
- **Website:** https://roms.omdeshmukh.com

## Open-Source Notices

ROMS is free, independent software developed by Om Deshmukh and is not affiliated with `tinyasr` or Telegram. Full license texts are bundled inside `ROMS.app/Contents/Resources/` (`THIRD_PARTY_NOTICES.md` and `TINYASR_LICENSE.txt`) and summarized below:

- **tinyasr** — Apache License 2.0 (`https://github.com/dkaraush/tinyasr`)
- **YODAS v3 corpus** — CC BY 3.0 (`https://huggingface.co/datasets/espnet/yodas3`), Uzbek with `kotib.ai`
- **Silero VAD** — MIT License (`https://github.com/snakers4/silero-vad`)
- **Sparkle 2** — MIT License (`https://github.com/sparkle-project/Sparkle`)
