# ITEL IESS-05K10N Power Tank — Interactive 3D Flow & Install Guide

Zero-dependency, mobile-first static web app built for deploying on **Vercel** and viewing on mobile (including **offline caching** via Service Worker while power/Wi-Fi is turned off during installation).

## Included Views
1. **🧊 3D Connection Flow:** Interactive WebGL 3D explorer (1-finger orbit, 2-finger pinch-zoom/pan, one-handed zoom buttons, guided presets, live breaker/sun/grid/surge simulation) matched to:
   - **ITEL Power Tank (`IESS-05K10N`)** (500W / 1000Wh LiFePO₄, `PV IN` 11–60V)
   - **Canadian Cells 420W Solar Panel** (`Voc: 47.51V`, `Imp: 10.25A`)
   - **SOMelec 4-Way White Enclosure**
   - **CHNT `NB1-63DC` (63A, 500VDC) 2-Pole Polarized DC Breaker**
   - **Posmith `PSM-1` (1000VDC) Red DC Surge Protector** + Copper Ground Rod
2. **📐 2D Diagram:** High-resolution color-coded wiring diagram + quick screw-terminal matrix.
3. **✅ Step-by-Step Checklist:** Persistent interactive installation checklist (`localStorage`), critical safety rules, startup/shutdown order, 500W load limits, and display fault codes.

## Deploy on Vercel
Import this repository in Vercel with default settings (**Framework Preset:** `Other`, no build command needed).
