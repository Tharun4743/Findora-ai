<div align="center">

<img src="frontend/public/findora_logo.jpg" alt="FINDORA AI Logo" width="105" style="border-radius: 16px;" />

# 🛡️ FINDORA AI

**Autonomous Campus Lost & Found Visual Correlation, Blind Verification & Recovery Engine** *(🥉 Neural Minds AI/ML Hackathon — 3rd Prize)*

[![Live Demo](https://img.shields.io/badge/Live_Demo-findoravsbec.vercel.app-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://findoravsbec.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Tharun4743%2FFindora--ai-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tharun4743/Findora-ai)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5.2-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Google Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![Telegram Bot](https://img.shields.io/badge/Telegram-@findoravsb__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/findoravsb_bot)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=for-the-badge)](LICENSE.md)

[Live Portal](https://findoravsbec.vercel.app) • [Telegram Bot](https://t.me/findoravsb_bot) • [Architecture Spec](docs/architecture.md) • [IEEE Research Report](docs/findora_ieee_report.pdf)

</div>

---

## 📸 Visual Preview

<div align="center">
  <img src="docs/assets/dashboard_incident_analyzer.png" alt="FINDORA AI Incident Analyzer & Dashboard" width="90%" style="border-radius: 10px;" />
</div>

---

## Existing Solutions & Critical Gaps

- **Unstructured Campus Channels:** Traditional lost-and-found workflows rely on scattered WhatsApp groups, physical notice boards, and manual spreadsheets, causing high-volume posts to bury time-sensitive reports.
- **Zero Visual & Spatial Correlation:** Generic portals lack multi-signal matching across item attributes, brand conflicts, building/floor proximity, and temporal decay, forcing students to manually scan hundreds of listings.
- **Public Detail Leakage & Fraudulent Claims:** Posting full item descriptions or serial numbers publicly enables bad actors to impersonate owners; existing systems lack blind-match verification quizzes or claimant risk scoring.
- **No Audited Custody Trail:** Physical handovers rarely track chain-of-custody, pickup tokens, or officer sign-off, leaving disputes unresolved.

---

## Proposed Solution

**FINDORA AI** is an autonomous campus lost-and-found correlation, blind verification, and recovery platform built for V.S.B. Engineering College (VSBEC):

- **6-Signal Weighted Matching:** Automatically correlates opposite-status (`LOST`/`FOUND`) reports across visual metadata, text similarity, 2D campus spatial decay, temporal decay, category compatibility, and attribute scoring.
- **Blind-Match Ownership Protocol & Fraud Shield:** Isolates confidential identifiers (`serial_number`, `unique_marks`, `damage_details`, `hidden_features`) in `item_private_attributes`, generates non-leaking verification quizzes, and scores claimant velocity and rejection history.
- **Multi-Channel Recovery & Audited Handover:** Combines a React 19 web portal, GPS-watermarked WebRTC camera capture, a Gemini 2.5 Flash search assistant (with deterministic NLP fallback), Brevo SMTP alerts, and the `@findoravsb_bot` Telegram bot to issue `FND-XX###` pickup tokens and close `FR-YYYY-#####` recovery cases.

---

## Technical Approach & System Architecture

FINDORA AI follows a decoupled client-server architecture deployed on Vercel Services, backed by dual SQLite (`better-sqlite3`) and Supabase PostgreSQL persistence across 15 relational tables, Cloudinary CDN for GPS-watermarked evidence, and Brevo SMTP / Telegram Bot APIs for real-time notifications.

```mermaid
flowchart TD
    subgraph Client ["React 19 + TypeScript + Vite 8 SPA"]
        SPA["Portal Views (Dashboard, Matches, Explore, Report, Campus, Admin)"]
        Cam["LiveCameraCapture.tsx (WebRTC + HTML5 GPS Canvas Watermark)"]
        Cam --> SPA
    end

    subgraph Backend ["Express 5.2 REST API (Vercel Services)"]
        Auth["JWT (7d) + bcryptjs RBAC (student, verification_officer, admin)"]
        Match["6-Signal Matching Engine (services/matching.js)"]
        Verify["Blind Verification (verification.js) & Fraud Shield (fraud.js)"]
        Assistant["Gemini 2.5 Flash Assistant + Regex NLP Fallback"]
        BotSvc["Telegram Bot Service (@findoravsb_bot)"]
    end

    subgraph Data ["Persistence, CDN & Messaging"]
        DB[("SQLite (better-sqlite3) + Supabase PostgreSQL — 15 Tables")]
        Media["Cloudinary CDN (findora_items)"]
        Email["Brevo SMTP Relay (Alerts, Handover Codes, OTP)"]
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

---

## Impact

- **Faster Campus Item Recovery:** Replaces manual chat-group scrolling with automated 6-signal `LOST`/`FOUND` correlation and instant Telegram/email alerts.
- **Fraud-Resistant Ownership Verification:** Protects high-value electronics, IDs, and personal items by keeping private attributes hidden behind quiz-based verification and claimant risk analysis.
- **End-to-End Accountability:** Provides campus verification officers and admins with an audited `FR-YYYY-#####` case ledger, `FND-XX###` pickup codes, and GPS-watermarked photo evidence.

---

## ✨ Key Features

- **6-Signal Weighted Matching Engine (`backend/services/matching.js`)**: Executes two-stage candidate retrieval across opposite-status (`LOST`/`FOUND`) reports using weighted visual metadata (`0.30`), term-frequency cosine + token overlap text similarity (`0.25`), 2D campus spatial decay with floor penalties (`0.15`), exponential temporal decay (`0.10`), category compatibility (`0.10`), and attribute scoring (`0.10`), protected by a `-0.35` brand-conflict penalty.
- **Blind-Match Ownership Protocol & Fraud Shield (`services/verification.js`, `services/fraud.js`)**: Isolates confidential identifiers (`serial_number`, `unique_marks`, `damage_details`, `hidden_features`) inside `item_private_attributes`, generates non-leaking verification quizzes graded via recall, Jaccard similarity, and Levenshtein typo tolerance (`<= 1`), and evaluates claimant velocity and rejection history (`analyzeClaimantRisk()`).
- **GPS-Watermarked Live Camera Capture (`LiveCameraCapture.tsx`)**: Captures evidence directly from WebRTC device cameras and burns real-time HTML5 Geolocation coordinates and UTC timestamps onto canvas-rendered images backed by Cloudinary CDN storage.
- **Google Gemini 2.5 Flash Search Assistant (`services/gemini.js`, `services/nlp.js`)**: Translates natural-language lost-item queries into structured category, color, building, and keyword filters at `POST /api/assistant/query`, automatically falling back to deterministic keyword extraction if the LLM API is unavailable.
- **Native Telegram Bot & Audited Custody Handover (`services/telegramBot.js`, `services/recovery.js`)**: Broadcasts campus discoveries via `@findoravsb_bot` with DM pickup lookups (`/code`, `/myreports`) and officer handover closure (`/close`), while tracking `FR-YYYY-#####` recovery cases and `FND-XX###` pickup tokens across a 15-table dual SQLite/PostgreSQL ledger.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React `19.2`, TypeScript `7.0`, Vite `8.3`, Tailwind CSS `4.3`, Recharts `3.10`, `lucide-react` |
| **Backend API** | Node.js (CommonJS), Express `5.2`, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `multer` |
| **Database** | Dual persistence: SQLite (`better-sqlite3`) & Supabase PostgreSQL (`pg`) — 15 relational tables |
| **AI & NLP** | Google Gemini `gemini-2.5-flash` REST integration + rule-based NLP fallback (`nlp.js`) |
| **Media & Email** | Cloudinary CDN (`cloudinary`), Brevo SMTP Relay (`nodemailer`) |
| **Bot & Deployment** | Telegram Bot API (`@findoravsb_bot` via native `fetch`), Vercel Services (`vercel.json`) |

---

## 👨‍💻 Author & Links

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

## 🔒 License

Governed by the [Proprietary and Strictly Restricted Software License](LICENSE.md) (*Copyright © 2024–2026 Tharunkumar K. All Rights Reserved.*).

<!-- =========================================================================
   SEO & RECRUITER METADATA
   Project: Findora-ai — Campus Lost & Found Visual Correlation Engine
   Canonical URL: https://github.com/Tharun4743/Findora-ai
   Live Portal: https://findoravsbec.vercel.app
   Award: 3rd Prize — Neural Minds AI/ML Hackathon
   Author: Tharunkumar K (Tharun4743)
   Institution: V.S.B. Engineering College, Karur (VSBEC)
   Keywords: Lost and Found, Google Gemini, Express 5, React 19, TypeScript, SQLite, PostgreSQL, Telegram Bot, Blind Verification, Fraud Detection, Campus Intelligence
========================================================================= -->