<div align="center">

# FIGGO® — Vinyl Street Figures

**Interactive designer-toy lookbook, real-time WebGL chroma-keyed 360° turntables, split-flap series typography & full collectible drop storefront — in one zero-dependency HTML file.**

<p>
  <a href="https://github.com/AHMEDALIGHORI"><img src="https://img.shields.io/github/followers/AHMEDALIGHORI?label=Follow%20%40AHMEDALIGHORI&style=for-the-badge&logo=github&logoColor=white&labelColor=111111&color=F03700" alt="Follow AHMEDALIGHORI" /></a>
  <img src="https://img.shields.io/badge/WebGL-Chroma--Key%20360%C2%B0-7A35E0?style=for-the-badge" alt="WebGL Chroma Key" />
  <img src="https://img.shields.io/badge/Stack-HTML%20%C2%B7%20CSS%20%C2%B7%20Vanilla%20JS-111111?style=for-the-badge" alt="Vanilla Stack" />
  <img src="https://img.shields.io/badge/License-MIT-4FB81C?style=for-the-badge" alt="MIT License" />
</p>

<img src="assets/figgo-showcase.gif" alt="FIGGO Vinyl Street Figures animated showcase" width="100%" />

</div>

---

## Highlights & Motion Choreography

| Feature | Implementation |
| :--- | :--- |
| **8-Figure Lookbook Crowd** | Exact `1600×900` stage with depth-weighted camera drift parallax across 8 vinyl street figures + softly blurred far crowd (`rAF` CSS `translate` compositor-only). |
| **Split-Flap Series Word** | `Archivo` 900 Italic variable-width word binary-searched (`62%–125%`) to match `STREET` cap width; letters roll vertically with staggered delays (`+140ms` after flood). |
| **Compositor Colour Flood** | WAAPI `scale()` circle expanding from the clicked figure's exact centre across the farthest viewport corner (`750ms`, zero full-screen `clip-path`). |
| **Live WebGL 360° Turntables** | Dual-video green (`g1`) & magenta (`g2`) chroma-key GLSL shaders with spill suppression, 1.5% edge feathering, `2D` fallback, and a **72-slot `ImageBitmap` drag-scrub cache** with inertia coasting. |
| **Torn-Paper Drop Receipt** | Zig-zag CSS gradient receipt dropping from top right with automated `10%` Whole Drop discount, barcode, and one-click bundle add. |
| **Staggered `SETS` Grid** | Vertical `FIGURES / SETS` pill animates all 8 figures into a jittered `4×2` (`2×4` mobile) grid with scale-compensated labels. |
| **Hover-Only `VIEW` Cursor** | Black circular `VIEW` pill follows mouse hover, updates the bottom bar with rolling names & zoomed circular item chips, and prefetches turntable video on idle. |

---

## Upgraded Full Storefront Modules

1. **24-Item Drop Store (`COLLECTIBLES`)** — Filter by category (`FIGURES`, `APPAREL`, `GEAR`), filter by series (`CANDY`..`SUNNY`), live search, price sort, direct `360°` launch, and add-to-bag.
2. **Mystery Blind-Box Capsule Machine (`BLIND BOX`)** — Single Capsule (`$54`) or 3-Pack Crate (`$148`) with WAAPI foil shake & flash unboxing, `12%` Holographic Chrome Chase odds, and persistent `localStorage` unlocks.
3. **Collector Vault & NFC Authenticity Pass (`VAULT` / QR)** — Dynamic QR vector certificate per figure (`#FG-2026-<ID>`), `X / 8` unlock grid, vinyl specs (`72A Soft PVC`, height, weight, sculptor), lore, drop alerts, and brand footer.
4. **Shopping Bag & Simulated Checkout (`BAG`)** — Free insured shipping meter (`$150`), automatic `WHOLE DROP −10%` bundle detection, promo codes (`FIGGO10`, `STREET15`), quantity controls, and torn-paper confirmation receipt (`#FG-XXXX`, demo only — no real payment).
5. **Tactile Web Audio SFX Toggle (`SFX`)** — Optional zero-dependency synth cues for hover ticks, colour flood bass sweep, bag pops, and foil tear.

---

## The 8 Drops

| # | Figure | Series | Accent | Turntable Key | Items |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 01 | **BUBBLE** | CANDY | `#F2479B` | `g1` Green | Bubble Figure `$58` · Pink Bomber `$88` · Cloud Sneakers `$64` |
| 02 | **KAI** | STREET | `#F03700` | `g1` Green | Kai Figure `$58` · Mini Deck `$24` · Orange Cap `$36` |
| 03 | **VOLT** | WIRED | `#4FB81C` | `g2` Magenta | Volt Figure `$58` · Lime Hoodie `$72` · Bolt Sneakers `$64` |
| 04 | **PIXEL** | GLITCH | `#7A35E0` | `g1` Green | Pixel Figure `$58` · Glitch Hoodie `$78` · Void Kicks `$64` |
| 05 | **RIN** | RAIN | `#6E8A2C` | `g2` Magenta | Rin Figure `$58` · Frog Plush `$29` · Rain Parka `$84` |
| 06 | **ORBIT** | ORBIT | `#1F64E0` | `g2` Magenta | Orbit Figure `$58` · Orbit Puffer `$96` · Moon Boots `$68` |
| 07 | **ONI** | SPIRIT | `#D61F2C` | `g1` Green | Oni Figure `$58` · Red Hoodie `$72` · War Kicks `$64` |
| 08 | **DRIP** | SUNNY | `#F2A900` | `g2` Magenta | Drip Figure `$58` · Rain Slicker `$74` · Yellow Boots `$54` |

> **Asset Note:** `assets/volt-cutout.webp` was extracted and chroma-keyed directly from frame `0` of the `g2` magenta turntable video because the original CloudFront PNG URL for `VOLT` returned HTTP `403`.

---

## Quick Start

No build step or dependencies required — serve the directory locally for WebGL video textures:

```bash
git clone https://github.com/AHMEDALIGHORI/figgo.git
cd figgo
python -m http.server 8797
# Open http://localhost:8797
```

---

## License

Released under the [MIT License](LICENSE) © 2026 [Ahmed Ali Ghori](https://github.com/AHMEDALIGHORI).
