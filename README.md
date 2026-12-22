# Polyglot Game Loc Studio (v1.0.0)

**100% Editor-Only Localization QA, UMG Overflow Heatmap, Pseudo-Localization & BYOK Glossary-Locked LLM Refiner for Unreal Engine 5.**

- **Official Documentation**: https://richdaddycruise.github.io/polyglot-game-loc-studio-docs/
- **Support & Issue Tracker**: https://github.com/richdaddycruise/polyglot-game-loc-studio-docs/issues

## Product Overview

- **Supported Engine Versions**: Unreal Engine 5.4 – 5.9 (Editor-Only — zero runtime footprint, never ships in packaged game builds)
- **Epic Fab Pricing**: **$29.99 Personal** / **$119.99 Professional**
- **Companion Unity Editor UPM (`com.sealstudio.polyglotloc`)**: **$29.99** (distributed separately via Unity Asset Store)

## Key Capabilities

- **18 Localization & UMG Overflow Rules (`PGL-001` – `PGL-018`)**: Unkeyed Widget `FText`, user-facing `FString`, `{placeholder}` parity, `<RichText>` markup validation, German (+35%) / Russian (+30%) / CJK UMG overflow estimation (including `-nullrhi` deterministic fallback), locked IP glossary enforcement, composite font coverage, and `.po`/`.csv` hazard detection.
- **4 Atomic Undoable Auto-Fixes**: Executed inside a single outer `FScopedTransaction` with Source Control checkout guards and `REINST`/`SKEL` safety.
- **Deterministic Pseudo-Localization Generator**: Produces accented, expanded `.po` and StringTable `.csv` test assets while preserving `{placeholders}` and `<RichText>` tags.
- **BYOK Glossary-Locked LLM Refiner**: Uses your own `POLYGLOT_API_KEY` environment variable (zero stored secrets) with offline dry-run verification and strict corrupted-output rejection.
- **Headless CI Commandlet (`-run=PolyglotLocAudit`)**: Generates HTML, JSON, GitHub Code Scanning SARIF 2.1.0, and PseudoPO reports with deterministic CI exit codes (`0`, `1`, `2`).

## Need Help or Found a Bug?

Please open an issue in our [Issue Tracker](https://github.com/richdaddycruise/polyglot-game-loc-studio-docs/issues) with your Unreal Engine version, OS, reproduction steps, and relevant log excerpt.

*Note: This repository hosts public documentation and issue tracking only. Commercial plugin source code is distributed exclusively through Epic Fab and Unity Asset Store.*