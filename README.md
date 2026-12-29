# Sabletess

**Sabletess** is a 100% offline, single-file forensic lifetime diary visualizer and analytical workspace combining investigative methodology, visual art, mathematics, software engineering, and spreadsheet workflows.

## Key Capabilities

1. **Cloned Diary Aspect-Ratio Black-Void Matrix (`16:9`, `4:3`, `1:1`):**
   - Maps a cloned diary from oldest to latest entry date ($N$ days) onto an aspect-ratio-preserved grid ($R = \lceil \sqrt{N / a} \rceil$, $C = \lceil N / R \rceil$).
   - Renders unrecorded/blank days and filtered-out entries in pure black (`#000000`) so negative-space silence gaps stand out visually.
   - Displays a read-only SHA-256 clone integrity digest.
2. **8-State Traffic-Light Permutation Toggles (3-Bit Mask):**
   - Encodes every entry across **Red** (Human Interaction), **Yellow** (Environment / Objects), and **Green** (Introspection) into all $2^3 = 8$ exact states (`R`, `Y`, `G`, `R+Y`, `R+G`, `Y+G`, `R+Y+G`, and `Void`).
   - Includes `Show All`, `Hide All`, `Invert Selection`, and `Isolate Triple Hotspots (R+Y+G)` controls.
3. **Interactive Cell Inspector & AI Keyword Tag/Link Explorer:**
   - Click any colored cell to inspect its verbatim cloned diary entry, `R:C` grid coordinate, 3-bit code, AI categorization rationale, confidence score, and clickable `#keyword` tag/links.
   - Click any blank black cell to inspect its consecutive silence-gap streak (`start date -> end date`).
   - Click any `#keyword` tag/link to cross-highlight all matching dates across the matrix and jump chronologically with `Prev Linked Date` / `Next Linked Date`.
4. **6 Offline Cross-Disciplinary Forensic Graphs:**
   - Silence-Gap & Black-Void Histogram (Mathematician + Detective)
   - Traffic-Light Markov Transition Matrix (Mathematician)
   - CUSUM Change-Point Anomaly Curve (Forensic Auditor)
   - Interactive AI Keyword Co-Occurrence Network (Software Engineer)
   - Day-of-Week x Traffic-Light Heatmap (Corporate Excel Analyst)
   - Quarterly Multi-Theme Convergence Timeline (Art + Detective)
5. **Custom Diary Import & Offline Excel / CSV Export:**
   - Import dated `.json` or `.csv` diary clones (with sample template download and automatic fallback categorization).
   - Export a native 3-sheet colored Excel workbook (`sabletess-grid-*.xls`: `Life_Grid`, `AI_Index`, `Raw_Clone`) or filtered CSV ledger (`sabletess-ledger.csv`).
6. **High-Contrast Monochrome UI & Accessibility:**
   - Alphabetically sorted menu bar (`Edit`, `File`, `Help`, `Settings`, `View`), `Settings -> Switch Light/Dark modes` (`Auto mode`, `Light mode`, `Dark mode`), rounded monochrome buttons with dynamic `✓ ` active prefixes, and isolated in-page `Help` dialogs.

## Quick Start

1. Open `index.html` directly in any modern desktop or mobile browser (Chrome, Safari, Firefox, or Edge). No server or internet connection is required.
2. Toggle the 8 traffic-light permutation buttons to filter the black-void matrix.
3. Click any colored or blank cell to open the **Cell Inspector**, or click any `#keyword` tag or Graph 4 network node to trace recurring clues.
4. Use **Import Diary (.json/.csv)** to map your own dated dataset or **Export Excel Grid (.xls)** to open the colored aspect-ratio matrix in Microsoft Excel, LibreOffice Calc, or Apple Numbers.

## Project Contents

- `index.html` — Complete standalone offline Sabletess web application.
- `docs/conversation-history.md` — Zero-PII scrubbed design and development transcript (Markdown).
- `docs/conversation-history.pdf` — Zero-PII scrubbed design and development transcript (PDF).
- `LICENSE` — MIT License.

## Website & Support

- **Overview:** https://www.crispvanelabs.com/sabletess
- **Documentation:** https://www.crispvanelabs.com/sabletess/docs
- **Privacy Policy:** https://www.crispvanelabs.com/sabletess/privacy
- **Terms of Service:** https://www.crispvanelabs.com/sabletess/terms
- **Support:** https://www.crispvanelabs.com/sabletess/support (support@crispvanelabs.com)
