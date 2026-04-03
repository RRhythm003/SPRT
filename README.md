# SPRT Dashboard
### SME Portfolio Review Tool — IDLC Finance PLC

A fully client-side, single-file web dashboard for weekly SME portfolio review meetings. No server, no database — all Excel parsing happens in the browser.

**Live:** https://RRhythm003.github.io/sprt-dashboard

---

## Features

- **Portfolio Health** — ISP vs NPL, budget vs actual vs projection by HoRB
- **Regional View** — 34 branches mapped to 3 regional heads (AR · KMM · MSA) with per-branch health scoring
- **Collection vs Dues** — Branch / RM / BDM / STM / SAM drilldown with progress bars and gap-to-100%
- **Dishonor Tracker** — Branch dishonor rate, month-on-month trend, zero-collection accounts
- **Disbursement vs Target** — ND%, sanction pipeline, prospect funnel. Team subtotals separated from branch KPIs
- **Settlement Progress** — ISP decrease and NPL release vs projection by RM
- **Chase List** — Auto-surfaced bottom performers across all modules with region tagging
- **Dark mode toggle** — Full theme switch, charts recolor automatically
- **Region filter pills** — Filter any module to AR / KMM / MSA instantly

## How to Use

1. Open the URL on any device
2. Click **Load Files** (top right)
3. Select your weekly SPRT Excel files — any order, filenames don't matter
4. The app auto-detects each file by column structure
5. Navigate modules from the sidebar

## Supported File Types

| Type | Detection Signature |
|---|---|
| Dishonor Collection | Columns: `Honor/Dishonor`, `Actual Dishonor` |
| ISP/NPL Dashboard | Columns: `ISP Budget`, `NPL` |
| Settlement | Columns: `ISP Decreased`, `NPL Release`, `Achieved` |
| Collection vs Dues | Columns: `Overdue`, `Current Month Due`, `Collection Ratio` |
| Disbursement | Columns: `Disbursement`, `Projection`, `Sanction` |

## Regional Hierarchy (built-in, updated Apr 2026)

| HoRB | Key | Branches |
|---|---|---|
| Ashaqur Rahman | AR | Barisal, Faridpur, Jessore, Khulna, Kushtia, Mirpur, Satkhira, Tongi, Gulshan, Imamganj, Keranigonj |
| Khandoker Maruf Momin | KMM | Agrabad, Chowmuhani, Elephant Road, Feni, Gazipur, Mymensingh, Nandankanon, Savar |
| Mohammad Samiul Alam | MSA | Bogra, Dinajpur, Naogaon, Natore, Pabna, Rajshahi, Rangpur, Bhulta, Brahmanbaria, Comilla, Dilkusha, Hobiganj, Narayangonj, Narsingdi, Sylhet |

## Data Privacy

All Excel files are parsed locally in your browser using [SheetJS](https://sheetjs.com/). No data is uploaded to any server.

---

*Built for IDLC Finance PLC SME Banking — SPRT Weekly Meeting*
