<div align="center">

# VoxaMeet AI

**Enterprise AI meeting intelligence platform: transcription, speaker diarization, summaries and searchable meeting knowledge.**

![Status](https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge)

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

</div>

---
Enterprise, multi-tenant AI Meeting Intelligence platform powered by Next.js, Node.js/Express, MySQL, Redis, ChromaDB, WhisperX (`whisper-large-v3`), `pyannote.audio`, and Ollama (`Qwen3.5` + `nomic-embed-text`).

## Brand Identity
- Primary Burgundy: `#762F48`
- Deep Burgundy: `#542033`
- Midnight Blue: `#17243C`
- Warm Background: `#F5F1EE`
- Light Gray: `#F1F3F5`
- Text: `#263247`

## Current Implementation Status: Phase 1 Complete
- **Architecture & Complete 22-Table MySQL Schema** (`backend/src/db/migrations/001_initial_schema.sql`)
- **Authentication & Security**: Registration, Login, Logout, Refresh Token Sessions, Email Verification, Forgot/Reset Password, Profile & Password Management, Rate Limiting, Audit Logs.
- **Organization Management & RBAC**: Multi-organization workspaces, Organization Creation, Team Invitations, Role-Based Access (`super_admin`, `org_admin`, `manager`, `member`), strict Organization Data Isolation.
- **Dashboard**: Real MySQL-backed KPIs, Meeting Activity & Duration charts, Recent/Upcoming Meetings, Processing Status, Quick Actions.
- **Meetings Module**: Searchable/filterable table & card views, Create/Edit/Archive/Duplicate/Delete/Share meetings, Dedicated Meeting Detail Workspace.
- **Enterprise UI Shell**: Collapsible 11-item Sidebar, Top Navigation with Global Search, Notifications, Organization Switcher, Profile Menu, Light & Dark Themes.

See [docs/SETUP.md](./docs/SETUP.md) for step-by-step installation and testing instructions, [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) for system architecture, and [docs/API.md](./docs/API.md) for API documentation.

---

## 👩‍💻 Author

**Riham Awol**: Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-Riham--Awol-181717?style=flat-square&logo=github)](https://github.com/Riham-Awol) [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-E11D48?style=flat-square&logo=googlechrome&logoColor=white)](https://portfolio-psi-five-pybfliaesh.vercel.app)
