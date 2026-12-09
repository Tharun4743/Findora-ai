<div align="center">

<img src="frontend/public/findora_logo.jpg" alt="FINDORA AI Logo" width="110" style="border-radius: 16px;" />

# 🛡️ FINDORA AI — Autonomous Campus Lost & Found Intelligence Network

### *Privacy-First 6-Signal Matching Engine, Blind Verification Quizzes, GPS-Watermarked Capture & Telegram Bot*

[![Production Portal](https://img.shields.io/badge/Production%20Portal-ONLINE-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://findoravsbec.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Tharun4743%2Ffindora--ai-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tharun4743/findora-ai)
[![React](https://img.shields.io/badge/Frontend-React_19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Backend-Express_5.2-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/Database-SQLite_%2B_Supabase_PG-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![Gemini](https://img.shields.io/badge/Assistant-Google_Gemini_2.5_Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Telegram Bot](https://img.shields.io/badge/Telegram_Bot-@findoravsb__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/findoravsb_bot)

[Live Portal](https://findoravsbec.vercel.app) • [Telegram Bot](https://t.me/findoravsb_bot) • [IEEE Research Report](docs/findora_ieee_report.pdf) • [Architecture Spec](docs/architecture.md)

</div>

---

## 1. 📌 Problem Statement & Context

University campuses lose hundreds of laptops, ID cards, chargers, wallets, and keys each semester, yet traditional Lost & Found registers fail all three stakeholders:

1. **Fragmented WhatsApp & Physical Logs**: Disconnected group posts bury reports within hours, forcing students to visit multiple campus offices manually.
2. **Claim Impostors & Public Trait Exposure**: Posting full photos or detailed item traits (serial numbers, wallpaper contents, exact bag contents) lets impostors mimic ownership convincingly.
3. **Manual Custody Verification Bottlenecks**: Security officers lack structured verification trails, time-limited handover tokens, or automated campus broadcasts across chat groups.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Evaluation Dimension | Paper Campus Registers | Informal WhatsApp / Telegram Groups | **FINDORA AI Network** |
| :--- | :--- | :--- | :--- |
| **Match Discovery** | ❌ Manual chronological folder flips | ⚠️ Keyword scroll fatigue | ✅ **Automated 6-signal weighted ranking (`rankCandidates()`) with brand-conflict penalty** |
| **Ownership Verification** | ❌ Visual claimer inspection only | ❌ Exposes item secrets publicly | ✅ **Dynamic blind challenge quizzes from hidden `item_private_attributes` + fraud risk scoring** |
| **Evidence Tampering Defense** | ❌ None | ⚠️ Gallery screenshots accepted | ✅ **WebRTC live camera capture (`LiveCameraCapture.tsx`) burning live GPS + UTC watermark on canvas** |
| **Custody Transfer & Broadcast** | ❌ Verbal desk handovers | ❌ Manual copy-pasted posts | ✅ **Officer approval -> `FR-YYYY-#####` cases -> 8-char `FND-XX###` pickup codes + `@findoravsb_bot`** |

### ⚠️ Critical Limitations of Existing Alternatives:

- **Zero Quantitative Candidate Ranking**: Free-text campus announcements cannot prioritize candidate pairs using category, attribute, textual overlap, 2D building distance, and elapsed time simultaneously.
- **No Claim Risk Auditing**: Existing campus systems omit behavioral fraud heuristics (Levenshtein typo tolerance, duplicate claimant velocity, or mismatch scoring) before physical handover.

---

## 3. 💡 Proposed Solution & Architectural Innovation

**FINDORA AI (`findora-ai` / Findora Vault)** combines a **React 19 + Vite 8 + Recharts** web portal (`dashboard`, `matches`, `explore`, `report`, `campus`, `admin`) with an **Express 5 REST API**, **15-table dual SQLite + Supabase PostgreSQL persistence**, **Brevo SMTP**, **Cloudinary**, **Gemini 2.5 Flash Assistant**, and a native **Telegram Bot (`@findoravsb_bot`)**:

- **6-Signal Matching Engine (`backend/services/matching.js`)**: Ranks opposite-status candidate reports using a weighted 6-component score with a brand conflict safeguard:
  $$\Phi = 0.30 S_{\text{image}} + 0.25 S_{\text{text}} + 0.15 S_{\text{loc}} + 0.10 S_{\text{time}} + 0.10 S_{\text{category}} + 0.10 S_{\text{attr}} - P_{\text{brand}}$$
  where:
  - **$S_{\text{image}}$ (`0.30`)**: Category, color, brand, and model structured metadata similarity (`computeVisualSimilarity()`).
  - **$S_{\text{text}}$ (`0.25`)**: Raw term-frequency cosine similarity combined with token overlap bonus (`computeTextSimilarity()`).
  - **$S_{\text{loc}}$ (`0.15`)**: 2D `(x, y)` campus map coordinate decay with additive floor penalty (`effectiveDistance = d + 15 * floorDelta`, `computeLocationScore()`):
    $$S_{\text{loc}} = \frac{1}{1 + ((d + 15 \cdot \Delta_{\text{floor}}) / 250)^{1.6}}$$
  - **$S_{\text{time}}$ (`0.10`), $S_{\text{category}}$ (`0.10`), $S_{\text{attr}}$ (`0.10`)**, minus **`0.35` brand conflict penalty** (`$P_{\text{brand}}$`), saving matches above `0.70` (lost) and `0.80` (found).
- **Blind Verification & Fraud Risk (`services/verification.js`, `services/fraud.js`)**: Keeps `item_private_attributes` hidden from public browse APIs, synthesizes dynamic blind verification questions, grades answers with keyword recall + Jaccard similarity + Levenshtein distance (`<= 1`), and scores claimant risk (`analyzeClaimantRisk()`).
- **Authenticated Custody Handover (`services/recovery.js`)**: Upon `verification_officer` or `admin` approval (`POST /api/admin/claims/:id/approve`), generates recovery cases (`FR-YYYY-#####`) and 8-character pickup tokens (`FND-XX###`) closed via `/api/recovery/:caseId/handover` or Telegram `/close`.
- **Natural-Language Assistant & Live Capture**: Combines Gemini (`gemini-2.5-flash` with regex `nlp.js` fallback) at `POST /api/assistant/query` with WebRTC + HTML5 Geolocation canvas watermarking (`LiveCameraCapture.tsx`).

---

## 4. ⚙️ Technical Approach & System Architecture

### 📐 High-Level Architectural Flowchart:

```mermaid
graph TD
    subgraph Client ["React 19 + Vite 8 + Tailwind v4 SPA (frontend/)"]
        SPA["Portal Views (dashboard, matches, explore, report, campus, admin)"]
        Cam["Live Camera Capture (LiveCameraCapture.tsx: WebRTC + GPS Watermark)"]
        Cam --> SPA
    end

    subgraph Backend ["Express 5.2 API (backend/server.js, Vercel Services)"]
        Auth["JWT (7d) + bcryptjs RBAC (student, verification_officer, admin)"]
        Match["Matching Service (services/matching.js, 6-Signal Ranking)"]
        Verify["Blind Verification (verification.js) & Fraud Engine (fraud.js)"]
        Assistant["Gemini 2.5 Flash Assistant + Regex nlp.js Fallback"]
        BotSvc["Telegram Bot Service (Native fetch Webhook/Poll)"]
    end

    subgraph Data ["Dual Persistence, Media & Email (backend/database/schemaDefinition.js)"]
        DB[("SQLite (better-sqlite3) + Supabase PostgreSQL (pg) — 15 Tables")]
        Media["Cloudinary CDN (findora_items / Local uploads/ Fallback)"]
        Email["Brevo SMTP Relay (Match Alerts, Recovery Codes, 6-Digit Reset OTP)"]
    end

    SPA --> Auth
    Auth --> Match
    Auth --> Verify
    Auth --> Assistant
    Match --> DB
    Verify --> DB
    Auth --> Media
    Match --> Email
    Match --> BotSvc
```

| Layer | Verified Stack & Codebase Details |
| :--- | :--- |
| **Frontend UI** | React `^19.2.8`, TypeScript `^7.0.2`, Vite `^8.3.0`, Tailwind CSS `^4.3.3`, Recharts `^3.10.1`, `lucide-react` |
| **Backend API** | Node.js CommonJS, Express `^5.2.1`, JWT (`7d`), `bcryptjs`, `multer` (`10 MB` memory buffer), `cors`, Vercel Services [`vercel.json`](vercel.json) |
| **Database** | Dual persistence across SQLite (`better-sqlite3 ^13.0.3`), Supabase PostgreSQL (`pg ^8.23.0`), and in-memory Vercel fallback — **15 tables** (`schemaDefinition.js`) |
| **API Modules** | `/api/health`, `/api/auth/*`, `/api/items/*`, `/api/matches/*`, `/api/claims/*`, `/api/admin/*`, `/api/recovery/*`, `/api/analytics`, `/api/assistant/query`, `/api/notifications/*`, `/api/telegram/*` |
| **Assistant & Alerts** | Google Gemini `gemini-2.5-flash` + regex fallback (`nlp.js`), Brevo SMTP (`services/email.js`), Cloudinary (`cloudinary ^2.11.0`) |

### 🤖 Verified Telegram Bot Commands (`@findoravsb_bot` via `services/telegramBot.js`):

| Command / Alias | Purpose | Scope |
| :--- | :--- | :---: |
| **`/start`**, **`/help`** | Bot onboarding & command help | Group & DM |
| **`/summary`**, **`/campus`** | Campus active lost & found snapshot summary | Group & DM |
| **`/search`**, **`/find`**, **`/recent`**, **`/latest`** | Search reports or view newest filings | Group & DM |
| **`/lost`**, **`/found`**, **`/categories`**, **`/cat`**, **`/zones`**, **`/hotspots`** | Browse active feeds, categories & campus zones | Group & DM |
| **`/stats`**, **`/metrics`**, **`/matches`**, **`/aimatches`**, **`/status`** | Recovery analytics, match lists & item status | Group & DM |
| **`/report`**, **`/claim`** | Report items or initiate claim instructions | Group & DM |
| **`/code`**, **`/myreports`** | View confidential `FND-XX###` pickup code & personal reports | **Private DM Only** |
| **`/close`**, **`/verify`** | Security Officer verification & case handover closure | **Officers / Admins** |

### 🔄 End-to-End Operational Lifecycle Workflow:

```mermaid
flowchart LR
    Report["1. Report Lost/Found Item + Live Watermarked Photo"] --> Match["2. Compute 6-Signal Match Score (rankCandidates)"]
    Match --> Quiz["3. Blind Verification Quiz + Fraud Risk Check"]
    Quiz --> Custody["4. Officer Approval (FND-XX###) & Physical Closure"]
```

### ⚡ Quickstart & Local Setup:

```bash
# Windows 1-Click Launch (Backend :5000 + Frontend :3000 with /api proxy)
run.bat
# Clean stop: stop.bat

# Manual Startup
cd backend && npm install && npm start
cd ../frontend && npm install && npm run dev

# Configure backend/.env using backend/.env.example
# Includes PORT, JWT_SECRET, ADMIN_*, SMTP_*, BREVO_API_KEY, DATABASE_URL, CLOUDINARY_*, GEMINI_API_KEY, TELEGRAM_BOT_TOKEN
```

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **Multi-Dimensional Match Precision**: Combines 6 independent scoring signals plus a explicit `-0.35` conflicting brand penalty (`services/matching.js`) rather than naive keyword substring search.
- **Anti-Impostor Information Hiding**: Isolates confidential traits inside `item_private_attributes` (`schemaDefinition.js`), grading blind quizzes with fuzzy typo tolerance (`Levenshtein <= 1`, Jaccard + recall) and velocity fraud heuristics (`analyzeClaimantRisk()`).
- **Tamper-Resistant Capture Workflow**: `LiveCameraCapture.tsx` stamps live HTML5 Geolocation coordinates and UTC timestamps onto canvas-rendered evidence photos.
- **Hybrid Resilience Across Environments**: Runs seamlessly locally with persistent `better-sqlite3`, on Vercel serverless via `vercel.json` Services routing + Supabase PostgreSQL pooler, and across mobile/campus Telegram groups via native `fetch` webhooks.

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Dual-Database Resilience**: Synchronizes SQLite locally for zero-latency reads alongside Supabase PostgreSQL (`DATABASE_URL`) for hosted Vercel serverless deployment (`api/index.js`).
- **Role-Segregated Governance**: Separates `student`, `verification_officer`, and `admin` workflows, restricting claim approvals and handover token closure (`/api/admin/claims/:id/approve`, Telegram `/close`) to authorized officers.
- **Documented Institutional Specification**: Complete research formulation and architectural layout preserved in [`docs/findora_ieee_report.pdf`](docs/findora_ieee_report.pdf) and [`docs/architecture.md`](docs/architecture.md).

---

## 7. 👨‍💻 Engineering Author

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 8. 🔒 License

Governed by the [Proprietary & Strictly Restricted Software License](LICENSE.md) (*Copyright © 2024–2026 Tharunkumar K — All Rights Reserved*). Official Institutional Repo: [`VSBECIT/findora-ai`](https://github.com/VSBECIT/findora-ai) & Primary Repo: [`Tharun4743/findora-ai`](https://github.com/Tharun4743/findora-ai).

<!-- =========================================================================
   SEO & RECRUITER METADATA
   Project: FINDORA AI — Autonomous Campus Lost & Found Intelligence Network
   Canonical URL: https://github.com/Tharun4743/findora-ai
   Author: Tharunkumar K (Tharun4743)
   Institution: V.S.B. Engineering College, Karur (VSBEC)
========================================================================= -->
