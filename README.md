# App Press Store

Free Windows apps, ready in one press: focused tools with a soft, pressed-button design.

**Website:** https://apppress-store.github.io

## Apps

| App | What it does | Download |
|---|---|---|
| **Dual Wallpaper** v1.0 | A different wallpaper on every monitor, the same image on all, or one image spanned across. Follows Windows light/dark mode. | [`downloads/DualWallpaperSoft.exe`](downloads/DualWallpaperSoft.exe) (64 KB) |
| **Pavement Design** v1.2 (formerly PavePress) | IRC:37-2018 flexible pavement design with built-in IITPAVE-style analysis, code checks and PDF/Excel submission reports. An engineering design aid: a qualified engineer must verify and sign off the design. | [`downloads/Pavement-Design.exe`](downloads/Pavement-Design.exe) (360 KB) |
| **FWD Analysis** v2.0 (formerly DeflectPress) | FWD analysis software: falling weight deflectometer back calculation, homogeneous sections, remaining life and IRC:115-2014 overlay design. Page: [`/deflectpress/`](deflectpress/index.html). An engineering design aid. | [`downloads/FWD-Analysis.exe`](downloads/FWD-Analysis.exe) (818 KB) |
| **Traffic Analysis** v1.1 | Traffic survey analysis to IRC: TVC with ADT/AADT, TMC with junction flow diagrams, OD survey, axle load VDF, speed and delay, and design traffic in msa (exports to Pavement Design). Page: [`/traffic-analysis/`](traffic-analysis/index.html). An engineering aid. | [`downloads/Traffic-Analysis.exe`](downloads/Traffic-Analysis.exe) (722 KB) |
| **Axle Load Analysis** v1.1 | Axle load survey analysis to IRC:37-2018: VDF by class and direction (Eq 4.1–4.4), AADT-weighted VDF, axle load spectrum, legal axle load (overloading) check and IRC:SP:19 data checks, with Excel import. Page: [`/axle-load-analysis/`](axle-load-analysis/index.html). An engineering aid. | [`downloads/Axle-Load-Analysis.exe`](downloads/Axle-Load-Analysis.exe) (187 KB) |
| **Score the Alignments** v1.1 | Alignment option study to IRC:SP:19-2020 Appendix-8: scoring matrix, weighted scores, ranking and weight sensitivity, with optional land acquisition (RFCTLARR), R&R, cost and geometric checks. Page: [`/score-the-alignments/`](score-the-alignments/index.html). An engineering aid. | [`downloads/Score-the-Alignments.exe`](downloads/Score-the-Alignments.exe) (314 KB) |
| **LA Plan & Cost Calculation App** v2.0 (formerly Land Acquisition Calculator) | LA plan from the road plan DWG (LA = PROW − EROW by village and side, survey-number-wise statement, A3 plan sheets, LC-39 LA cost workbook), then land acquisition compensation under the RFCTLARR Act 2013 (Sec 26 market value, First Schedule factor, solatium, 12 %, R&R) and NH Act 1956 3A / 3D schedules, imported from any Excel layout. Page: [`/land-acquisition-calculator/`](land-acquisition-calculator/index.html). An estimate for checking. | [`downloads/LA-Plan-Cost.exe`](downloads/LA-Plan-Cost.exe) (67.9 MB, Python built in) |
| **FWD Reverse Calculation** v2.1 (replaces FWD Target) | Overlay planning without FWD files, checks of original KUAB .fwd files, and IRC:115-2014 design targets and FWD survey planning. **Only a reverse calculation, not an original FWD run**: calculated values are estimates, not field readings. Makes no .fwd files; simulated drops are saved only as marked CSV files. Page: [`/fwd-reverse-calculation/`](fwd-reverse-calculation/index.html). | [`downloads/FWD-Reverse-Calculation.exe`](downloads/FWD-Reverse-Calculation.exe) (589 KB) |
| **JMC Sheet Maker** v1.0 | JMC sketch DWGs for land acquisition to true-scale A3 (or A2 / A1 / A0) sheets and one bookmarked PDF per village, with or without AutoCAD. Needs ODA File Converter (free) and the Nudi fonts. Page: [`/jmc-sheet-maker/`](jmc-sheet-maker/index.html). | [`downloads/JMC-Sheet-Maker.exe`](downloads/JMC-Sheet-Maker.exe) (51.5 MB) |

The apps work on Windows 10 and 11, with no installer and no extra runtimes. The first time you run one, Windows SmartScreen may show
"Windows protected your PC". Click **More info → Run anyway**.

SHA-256:
- `DualWallpaperSoft.exe`: `052EF9118CF12EC91DCE9071B8E9ECBF26F999B18371FDF8688AAA798C92F775`
- `Pavement-Design.exe`: `E09B9E855ACCEA3E8F017FBFEA2B5D0B4589EE724EFCED9346A4E143D93A03DA`
- `FWD-Analysis.exe`: `C9E2398D53557F814CB4EA0C4251C6213B0BDDA59178A860781A96E1B53CF584`
- `FWD-Reverse-Calculation.exe`: `0212574C6BA58BC7ED6B1E87D5DA65651671F6A672DA3279293E2486CA0D758B`
- `Traffic-Analysis.exe`: `608C434B6DC83C440A5087B58DE211E0D6674B797C920A9008BF20CB2D0E4593`
- `Axle-Load-Analysis.exe`: `2A3F6D9FCBCBB12EF4E82922ADCF1DB397D02EBFA8925CCE791882237708F59F`
- `JMC-Sheet-Maker.exe`: `CFD9D56EA0224EFE6DD79C0A83CCC64160BF0E6D94434FCF9CBDCEBCF3C036AB`
- `LA-Plan-Cost.exe`: `A8D5683BB4428F0C67D692DDA75A4DF0D531FFF7616DDC52841A93DBF887C453`

Pavement Design ships without the IRC:37-2018 catalogue plates, which are IRC copyright. Pavement Design is not affiliated with IRC.

## Site

Plain HTML, CSS and JavaScript (`index.html`, `styles.css`, `app.js`), with no build step. It's served by GitHub Pages from the `main` branch.
