# Enterprise DPIA Tool

A client-side **Data Protection Impact Assessment (DPIA)** screening, risk-scoring, and reporting web application built for **GDPR** compliance (**Regulation (EU) 2016/679, Article 35** and **EDPB / WP29 Guidelines WP248 rev.01**).

Privacy, legal, and product teams can evaluate personal data processing activities in real time, determine whether a full DPIA is mandatory, manage an interactive portfolio registry, and export audit-ready A4 PDF, JSON, and Markdown reports directly from the browser.

**Also available:** [Brazilian Portuguese edition](https://github.com/profmatheuspassos/DPIA_TOOL_PT_BR).

<!--
## Screenshot

![DPIA screening interface](docs/screenshots/dpia-tool-en.png)
-->

---

## Key Features

### 1. Guided DPIA Assessment & Real-Time Screening
- **Structured 4-Section Form**:
  1. **Processing Identification & Legal Basis** — Project/process name, responsible department, manager/data owner, GDPR Art. 6(1)(a)–(f) legal basis, declared purpose/data flow, and retention period.
  2. **Data Categories & Data Subjects** — Registration, financial, behavioral/location/telemetry, Art. 9 sensitive data, and Art. 10 criminal convictions; general users, employees/candidates, patients, and children/minors (Art. 8).
  3. **Scale, WP29 Criteria & International Flow** — Processing scale (`Small`, `Medium`, `Large`), automated decision-making (Art. 22), systematic monitoring (Art. 35(3)(c)), innovative technologies (AI, biometrics, IoT), dataset matching/combining, rights/service access prevention, and Chapter V international transfer mechanisms (Adequacy Decision Art. 45, SCC Art. 46, BCR Art. 47, or Unspecified).
  4. **Existing Mitigation Controls (Art. 25 & Art. 32)** — Strong encryption at rest/in transit, pseudonymization/anonymization, RBAC with MFA, automated retention purging, and prior DPO consultation.
- **Live Risk Preview Sidebar** — Updates inherent score, mitigation credits, residual score, risk level, and active WP248 criteria (`0/9` to `9/9`) as you fill out the form.
- **GDPR Scenario Templates & JSON Import** — Includes 3 built-in templates (*AI Credit Engine*, *HR Portal & Biometric Timekeeping*, *B2B Events Portal*) and JSON import (`parseImportedDpiaJson`) to load or reassess previously exported DPIA files.
- **Draft Auto-Save** — Automatically saves in-progress form drafts to `localStorage` every 3 seconds and before page unload.

### 2. Automated Risk Scoring & WP248 Engine
Implemented in [`utils/riskLogic.ts`](utils/riskLogic.ts), the screening engine calculates both **inherent risk** and **residual risk**:

- **Inherent Risk Factors**:
  - **+3 pts each**: Sensitive data (Art. 9), Children/minors, Patients
  - **+2 pts each**: Criminal convictions/offenses (Art. 10), Large-scale processing, Automated decision-making (Art. 22), Systematic monitoring, Dataset matching/combining, Prevention of rights/service access, International transfer without a defined safeguard
  - **+1 pt each**: Medium-scale processing, Financial data, Location/behavioral data, Employees, Innovative/new technologies, International transfer with a defined safeguard
- **Mitigation Credits**: `-1 pt` per implemented control (up to `-5 pts` total across encryption, pseudonymization, RBAC + MFA, automated purging, and prior DPO consultation), with `residualScore = Math.max(0, inherentScore - mitigationCredits)`.
- **Risk Thresholds**:
  - **0–3 pts**: `Low Risk`
  - **4–8 pts**: `Medium Risk`
  - **9+ pts** (or critical combination override): `High Risk`
  - *Critical Combination Rule*: Processing involving sensitive data, children, or patients combined with large scale, automated decision-making, or systematic monitoring forces `High` inherent risk; residual risk remains `High` unless encryption, RBAC + MFA, and prior DPO consultation are all active.
- **Mandatory DPIA Determination**: Evaluates all **9 EDPB / WP248 rev.01 high-risk criteria** and flags a DPIA as mandatory when an explicit Art. 35(3) trigger is present or when **2 or more** WP248 criteria are triggered simultaneously.
- **Dynamic Action Plan**: Generates prioritized remediation tasks (`Critical`, `High`, `Moderate`) across Governance, Technical Security, Data Subject Rights, and International Transfer, complete with GDPR article citations.

### 3. DPIA Registry & Portfolio Analytics
- **Summary Dashboard (`RegistrySummaryDashboard`)** — Displays KPIs for total assessments, Art. 35 mandatory scope, average inherent/residual scores, high-risk project count, and overall mitigation completion percentage.
- **Interactive Distribution & Risk History Chart (`RiskHistoryChart`)** — Clickable risk distribution bar/legend and a chronological Recharts area/line chart plotting residual vs. inherent scores with Medium (`4+`) and High (`9+`) reference thresholds; clicking any data point opens its full report.
- **Search, Filter & Record Actions** — Filter by risk level (`All`, `High`, `Medium`, `Low`), search by project, department, or owner, and view, edit/reassess, or delete records.
- **Bulk Portfolio Exports** — Export the entire inventory as a structured JSON bundle (`Export All (JSON)`) or a multi-page A4 PDF dossier (`Export All (PDF)`) containing a KPI cover sheet, summary table, and detailed pages for each assessment.

### 4. Audit-Ready Individual Reports & Exports
- **Interactive Action Plan Checklist** — Track completed mitigation items per assessment.
- **A4 PDF Export** (`jsPDF`) — Generates formatted individual DPIA reports with a DPO / Privacy Committee sign-off block.
- **Print / Browser PDF** — Print-optimized stylesheet (`@media print`) in [`index.css`](index.css).
- **JSON & Markdown Export** — Download the complete record as `.json` or copy a formatted Markdown summary to the clipboard.

### 5. Built-In GDPR Art. 35 Reference
- Dedicated **GDPR Art. 35 Criteria** view documenting the scoring thresholds, all 9 WP248 rev.01 criteria, and GDPR Art. 6(1) legal bases.

---

## Tech Stack

- **Framework**: [React](https://react.dev/) `^19.2.1` + [TypeScript](https://www.typescriptlang.org/) `~5.8.2`
- **Build Tool**: [Vite](https://vite.dev/) `^6.2.0` (`@vitejs/plugin-react`)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) `^4.3.5` (`@tailwindcss/vite`)
- **Charts**: [Recharts](https://recharts.org/) `^3.11.0`
- **PDF Generation**: [jsPDF](https://parall.ax/products/jspdf) `^4.2.1`
- **Icons**: [Lucide React](https://lucide.dev/) `^0.560.0`

---

## Project Structure

```text
.
├── App.tsx                                 # Root application state, navigation, and localStorage persistence
├── index.html                              # HTML entry point and Google Fonts setup
├── index.tsx                               # React root mount
├── index.css                               # Tailwind CSS v4 theme tokens and print styles
├── types.ts                                # TypeScript interfaces and enums (DPIAFormData, DPIARecord, etc.)
├── metadata.json                           # Application metadata
├── package.json                            # Dependencies and Vite scripts
├── tsconfig.json                           # TypeScript compiler configuration
├── vite.config.ts                          # Vite configuration (dev server on port 3000)
├── utils/
│   ├── riskLogic.ts                        # WP248 evaluation, risk scoring, templates, and JSON import parser
│   └── pdfExport.ts                        # Single DPIA and full registry A4 PDF generators (jsPDF)
└── components/
    ├── AssessmentForm.tsx                  # 4-section DPIA form, JSON import, templates, and live preview
    ├── InputGroup.tsx                      # Reusable form section grouping component
    ├── MethodologyView.tsx                 # GDPR Art. 35 & WP248 rev.01 methodology reference page
    ├── RegistrySummaryDashboard.tsx        # Portfolio KPIs, risk distribution bar, and action plan progress
    ├── RegistryView.tsx                    # DPIA inventory table, filters, search, and bulk exports
    ├── Report.tsx                          # Individual DPIA report, checklist, Markdown/JSON/PDF/Print exports
    ├── RiskHistoryChart.tsx                # Chronological Recharts visualization of residual & inherent scores
    └── WelcomeBanner.tsx                   # Dismissible first-time onboarding banner
```

---

## Getting Started

### Prerequisites

Install either [Bun](https://bun.sh/) (lockfile `bun.lock` is included) or [Node.js](https://nodejs.org/) (v18+ recommended) with `npm`.

### Installation

Using Bun:
```bash
bun install
```

Or using npm:
```bash
npm install
```

### Development Server

Vite is configured in [`vite.config.ts`](vite.config.ts) to serve on `http://localhost:3000` (`host: '0.0.0.0'`).

```bash
bun run dev
# or
npm run dev
```

### Production Build & Preview

```bash
bun run build
bun run preview
# or
npm run build
npm run preview
```

---

## Data Persistence & Privacy

This application runs **100% client-side** in the browser with no external backend or database. Assessments, in-progress drafts, and UI preferences are stored locally via `localStorage`:
- `enterprise_dpia_records_v1` — Saved DPIA registry records (pre-seeded with 3 sample templates on first load)
- `enterprise_dpia_draft_v1` — Auto-saved form draft
- `enterprise_dpia_welcome_dismissed_v1` — Welcome banner dismissal state

---

## Disclaimer

This tool provides a preliminary structured screening under **Article 35 of Regulation (EU) 2016/679 (GDPR)** and **EDPB WP248 rev.01** guidelines to support corporate privacy governance. Generated assessments and recommendations do not constitute formal legal advice and should be reviewed with a qualified Data Protection Officer (DPO) or legal counsel.

## License

The code is available under the [MIT License](LICENSE).
