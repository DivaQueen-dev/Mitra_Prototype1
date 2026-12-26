<div align="center">

# MITRA

**A student wellness and academic support companion**

*One space for checking in, staying organized, and finding support.*

[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Build](https://github.com/DivaQueen-dev/Mitra_Prototype1/actions/workflows/build.yml/badge.svg)](https://github.com/DivaQueen-dev/Mitra_Prototype1/actions/workflows/build.yml)

[**Explore the web prototype**](https://mitra-ten.vercel.app)

<img src="src/assets/hero-image.jpg" alt="MITRA student wellness visual" width="640" />

</div>

> **Prototype notice:** MITRA is a student project demonstrating wellness and academic workflows. It is not a clinical or crisis-response service. Authentication, chat responses, counselor listings and admin analytics are demonstration features. Do not enter real passwords, identifiable student records or sensitive health information.

## The problem

Students often have to navigate separate tools for managing coursework, reflecting on their wellbeing, locating campus resources and connecting with peers. MITRA explores a unified student experience that brings these workflows together, alongside a separate administrative view.

## The solution

MITRA is a frontend-first web prototype with two experiences: a student workspace focused on everyday organization and self-reflection, and an admin workspace for exploring campus support operations using demonstration data.

### Student experience

| Feature | Current implementation |
| --- | --- |
| Mood check-in | Daily mood selection and a locally stored entry. |
| Journaling | Journal components for recording reflections; the Notion-style journal component includes local persistence. |
| Personal companion | Keyword-based chat with predefined supportive responses and locally saved chat history. |
| Academic mentor | Rule-based study guidance with actions that can create academic tasks. |
| Academic dashboard | Assignments, task tracking, demo projects and exams, and mentor/counselor tabs. |
| Community and groups | Sample posts, voting, post creation and group interactions using frontend state. |
| Counselor and volunteer area | Demonstration directory and volunteer application form; no real appointment scheduling or counselor verification. |
| Gamification | Local XP, progress and badges. |
| Resources | Browsable support and study resource interface, including sample links. |

### Admin experience

| Feature | Current implementation |
| --- | --- |
| Dashboard | Sample summary metrics and charts. |
| Student management | Browser-local student data and basic management operations. |
| Resource management | Resource lists and simulated engagement information. |
| Community forum | Moderation-oriented demonstration interface. |
| Reports | Mock analytics, reports and CSV export. |
| Notifications and settings | Local demonstration services for notifications and institution settings. |

## Architecture

```mermaid
flowchart TD
    A[Landing page] --> B[Student demo sign-in]
    A --> C[Admin demo sign-in]
    B --> D[Student workspace]
    C --> E[Admin workspace]
    D --> F[Mood, journal and planner]
    D --> G[Rule-based personal and mentor chat]
    D --> H[Community and resources]
    E --> I[Students, forum and resources]
    E --> J[Mock reports and settings]
    F --> K[(Browser localStorage)]
    G --> K
    I --> K
    J --> K
```

The frontend uses React Router to navigate between the student and admin layouts. React components and hooks manage interactive behavior. Local storage persists selected demo data, while some views use in-memory state or hard-coded sample records.

There is no connected backend, verified clinical workflow or live LLM inference in this repository.

### Academic task flow

```mermaid
flowchart LR
    A[Student asks mentor for study guidance] --> B[Keyword matching]
    B --> C[Predefined study plan or response]
    C --> D[Optional create-task action]
    D --> E[Local academic task list]
```

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite |
| Styling and components | Tailwind CSS, shadcn/ui, Radix UI |
| Navigation | React Router |
| Animation | Framer Motion |
| Charts and icons | Recharts, Lucide React |
| Prototype persistence | Browser localStorage |

## Run locally

Use Node.js 22 and npm.

```bash
git clone https://github.com/DivaQueen-dev/Mitra_Prototype1.git mitra
cd mitra
npm ci
npm run dev
```

Open the URL printed by Vite (port 8080 by default).

### Production build

```bash
npm run build
npm run preview
```

The generated production bundle is written to `dist/`. GitHub Actions runs a clean install and build on pushes and pull requests.

### Prototype routes

| Route | Experience |
| --- | --- |
| `/` | Public landing page |
| `/signin` | Student demonstration sign-in |
| `/app/home` | Student home and wellness dashboard |
| `/app/academic` | Academic dashboard, mentor and counselor tabs |
| `/app/community` | Community |
| `/app/resources` | Resources |
| `/admin/signin` | Admin demonstration sign-in |
| `/admin/overview` | Admin overview |
| `/admin/students` | Student management UI |
| `/admin/reports` | Demonstration reports |

Use fictional details when exploring sign-in or any form.

## Project structure

```text
mitra/
├── .github/workflows/build.yml
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── app/        # Student tools and chat components
│   │   ├── admin/      # Admin layout and navigation
│   │   └── ui/         # Shared UI primitives
│   ├── hooks/          # Demo authentication, gamification, theme
│   ├── pages/
│   │   ├── app/        # Student-facing pages
│   │   └── admin/      # Admin-facing pages
│   ├── services/       # Browser-local demo data operations
│   └── App.tsx         # Route definitions
├── package.json
└── vite.config.ts
```

## Current limitations and roadmap

### Phase 1 — frontend prototype (current)

- Student and admin interfaces, rule-based chat, journal and task workflows.
- Some home-page shortcuts point to routes not registered in the router. The mentor and counselor components are available within the academic dashboard.
- Authentication and role selection are frontend demonstrations, not secure access control. Local browser data is not isolated across users and is not encrypted by the app.
- Several resources, reports and community views use mock data. Deployment of the frontend does not make these workflows production-ready.

### Future phases

1. Add a backend, verified authentication, server-side role enforcement, user-isolated data storage and secure data handling.
2. Develop and evaluate an LLM-based mentor, with appropriate safeguards and clear limitations.
3. Build genuine campus resource integrations, accessible booking, multilingual and mobile experiences.
4. Validate privacy, consent, moderation, clinical safety and appropriate crisis-support workflows before any real-world deployment.

## Responsible use

MITRA is not a substitute for professional mental health care. The prototype does not diagnose conditions, detect crises reliably or contact emergency services. Do not use it to store real student records, health information, private journals or production credentials. A real deployment would require appropriate security, institutional review and qualified human support.

---

<div align="center">

*Built to explore a more supportive student experience.*

</div>
