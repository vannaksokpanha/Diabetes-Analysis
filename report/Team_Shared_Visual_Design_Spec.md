# Diabetes Healthcare Analytics (Group 5) — Shared Visual Design Specification

Use this specification together with **`report/Diabetes_Shared_Theme.json`** (`View → Themes → Browse for themes`) so all five dashboard pages share one cohesive, executive healthcare analytics aesthetic.

---

## 1. Exact Color Palette & Typography
- **Font Family:** `Segoe UI` (body/axes) · `Segoe UI Semibold` (titles, KPI values, headers)
- **Primary Navy:** `#142B49` *(Header bar, active menu pill, primary KPI values, chart titles)*
- **Secondary Blue:** `#245B86` *(Non-diabetes / baseline bars & lines, hover states, secondary KPI accent bars)*
- **Alert Red:** `#C94C4C` *(Diagnosed KPI highlight, high-risk / Hypertension = 1 series)*
- **Canvas Background:** `#F3F5F8` (`0%` transparency)
- **Card Surface:** `#FFFFFF` (`10 px` corner radius, `1 px` `#E2E8F0` border, soft outer shadow `#CBD5E1` at `78%` transparency)
- **Muted Label Grey:** `#64748B` *(KPI labels, sidebar section headers, axis titles)*

---

## 2. Standard 1920 × 1080 Page Grid (Reusable Coordinates)

| Region | Position (`X, Y`) | Size (`W × H`) | Key Styling Notes |
| :--- | :--- | :--- | :--- |
| **Top Header Bar** | `0, 0` | `1920 × 64` | Fill `#142B49`; centered title `20 pt` Semibold `#FFFFFF` |
| **Back to Home Button** | `20, 12` | `170 × 40` | Fill `#1D3C63` (`#245B86` hover), `1 px` `#3B628F` outline, `← Back to Home` (`10 pt` Bold `#FFFFFF`) |
| **Project Label (Right)** | `1480, 18` | `420 × 28` | `GROUP 5 \| HEALTHCARE ANALYTICS` (`9.5 pt` Bold `#94B4D1`, right-aligned) |
| **Sidebar Navigation Card** | `20, 82` | `288 × 278` | `#FFFFFF` card (`10 px` radius), `NAVIGATION` (`9 pt` `#64748B`); 6 borderless `264 × 34` menu buttons (`y = 120..310`, `38 px` pitch), active item `#142B49` fill + `#FFFFFF` bold text |
| **Sidebar Filter Panel** | `20, 378` | `288 × 682` | `#FFFFFF` card (`10 px` radius), `FILTERS` (`9 pt` `#64748B`); dropdown slicers `260 × 76` at `x = 34` (`84 px` pitch, `9.5 pt` `#475569` headers); **`↺ Reset Filters`** (`260 × 42` at `y = 998`, `#142B49` fill / `#245B86` hover) |
| **Top Row — 4 KPI Cards** | `x = 328, 725, 1122, 1519`<br>`y = 82` | `381 × 132` each | `16 px` gaps; subtle `3 px` top accent stripe; small `#64748B` `10 pt` label + large `32 pt` Bold value (`#142B49`, or `#C94C4C` for Diagnosed); padding `16 / 18 / 10 / 20 px` |
| **Main 2×2 Chart Grid** | Row 1: `y = 232` (`h = 406`)<br>Row 2: `y = 656` (`h = 404`)<br>Col 1: `x = 328` · Col 2: `x = 1123` | `777 × 406`<br>`777 × 404` | `18 px` gutters; flush right edge (`1900 px`) & bottom edge (`1060 px`); `#E2E8F0` `1 px` border, `10 px` radius, padding `14 / 18 / 12 / 18 px`, `13 pt` Semibold `#142B49` chart titles |

---

## 3. How Other Team Members Apply This Standard
1. Import **`report/Diabetes_Shared_Theme.json`** via **`View → Themes → Browse for themes`**.
2. Copy the Header + Sidebar (`Navigation` + `Filters` + `Reset Filters`) from **`Overview`** onto your page, switching the `#142B49` active pill to your page name.
3. Align your KPI cards to `y = 82, h = 132` and your chart containers to `x = 328..1900, y = 232..1060` with `18 px` gutters, `#E2E8F0` `1 px` borders, and `10 px` corner radius.
