<div align="center">

<!-- Animated Header via Capsule Render -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2563eb,100:6366f1&height=200&section=header&text=Career%20Track&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Your%20Premium%20Job%20Application%20Dashboard&descAlignY=60&descSize=18&animation=fadeIn" width="100%"/>

<!-- Animated Typing SVG -->
<a href="https://github.com/kanishka">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2563EB&center=true&vCenter=true&width=600&lines=Track+Every+Application.+Miss+Nothing.;Built+with+%E2%9D%A4%EF%B8%8F+by+Kanishka;Next.js+%7C+TypeScript+%7C+Tailwind+CSS;Framer+Motion+Powered+Animations" alt="Typing SVG" />
</a>

<br/>

<!-- Badges -->
<p>
  <img src="https://img.shields.io/badge/Next.js-16.x-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-19.x-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/Framer_Motion-12.x-f04b86?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"/>
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Made%20with-%E2%9D%A4%EF%B8%8F%20by%20Kanishka-ef4444?style=for-the-badge" alt="Made by Kanishka"/>
</p>

<!-- Live Demo Button -->
<br/>
<a href="https://career-track-gamma.vercel.app/" target="_blank">
  <img src="https://img.shields.io/badge/Live%20Demo-%F0%9F%9A%80%20career--track--gamma.vercel.app-2563eb?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo"/>
</a>

<br/><br/>

</div>

---

## 📸 Screenshots

<div align="center">

### 🌙 Dark Mode — Dashboard Overview
<img src="public/screenshots/dashboard-dark.png" alt="Career Track Dark Mode Dashboard" width="90%" style="border-radius: 12px; box-shadow: 0 20px 60px rgba(0,0,0,0.3);"/>

<br/><br/>

### ☀️ Light Mode — Analytics & Stats
<img src="public/screenshots/stats-light.png" alt="Career Track Stats Section" width="90%" style="border-radius: 12px;"/>

<br/><br/>

### ➕ Add New Application Modal
<img src="public/screenshots/modal-feature.png" alt="Career Track Add Job Modal" width="70%" style="border-radius: 12px;"/>

</div>

---

## 🚀 About Career Track

**Career Track** is a sleek, highly interactive, and visually stunning **job application tracking dashboard** designed to replace messy spreadsheets with a centralized, real-time pipeline.

Built as a full-featured SaaS-style product — complete with a polished landing page, live dashboard, and fluid Framer Motion animations — Career Track helps you stay on top of every application, interview, and follow-up.

> *"Never miss an interview follow-up or salary review again."*

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

**📊 Live Dashboard Overview**
Visualize your entire job search pipeline at a glance with animated statistics and real-time counters.

**🔍 Smart Search & Filters**
Filter by company, job title, location, type, or status. Sort by company name or salary instantly.

**🃏 Dynamic Job Cards**
Each card tracks company, role, location, salary, type, and status with smooth layout transitions.

</td>
<td width="50%">

**🌓 Dark / Light Mode**
Native OS theme detection with one-click toggle and persisted preference.

**💾 Browser Persistence**
All data is saved to `localStorage` — your pipeline survives page refreshes.

**⚡ Fluid Animations**
Every hover, click, and state transition is powered by Framer Motion for a buttery-smooth feel.

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

| Technology | Version | Role |
|:---:|:---:|:---|
| <img src="https://img.shields.io/badge/-Next.js-000?logo=next.js" height="20"/> | 16.x | React Framework — App Router, SSR, Optimization |
| <img src="https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black" height="20"/> | 19.x | Core UI Component Library |
| <img src="https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white" height="20"/> | 5.x | Type Safety & Developer Experience |
| <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white" height="20"/> | 4.x | Utility-First Styling |
| <img src="https://img.shields.io/badge/-Framer_Motion-f04b86?logo=framer&logoColor=white" height="20"/> | 12.x | Production-Grade Animations |
| <img src="https://img.shields.io/badge/-Lucide_React-f97316" height="20"/> | 1.x | Icon Toolkit |

</div>

---

## 🏗️ Project Structure

```
career-track/
├── 📁 public/
│   └── 📁 screenshots/          # UI preview images
├── 📁 src/
│   ├── 📁 app/
│   │   ├── layout.tsx            # Root layout, metadata, fonts
│   │   ├── page.tsx              # Main dashboard + state management hub
│   │   └── globals.css           # Global Tailwind directives
│   ├── 📁 components/
│   │   ├── Navbar.tsx            # Sticky nav with dark mode toggle
│   │   ├── HeroSection.tsx       # Dashboard hero with live stats badge
│   │   ├── FeaturesSection.tsx   # Feature highlight grid
│   │   ├── StatsSection.tsx      # Live pipeline analytics
│   │   ├── JobCard.tsx           # Individual job card with status logic
│   │   ├── JobModal.tsx          # Add new application modal form
│   │   ├── HowItWorksSection.tsx # Step-by-step visual guide
│   │   ├── PricingSection.tsx    # SaaS pricing tiers
│   │   ├── FAQSection.tsx        # Animated accordion FAQ
│   │   ├── NewsletterSection.tsx # Subscription banner
│   │   └── Footer.tsx            # Footer with glow effects
│   └── types.ts                  # Job & JobStatus TypeScript types
├── package.json
├── next.config.ts
└── tsconfig.json
```

---

## 💻 Getting Started

### Prerequisites
- **Node.js** v18.17.0 or higher
- **npm** / yarn / pnpm

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/kanishka735/Career-Track.git
cd career-track

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev

# 4. Open in browser
# Navigate to http://localhost:3000
```

### Available Scripts

```bash
npm run dev      # Start dev server with hot-reload
npm run build    # Build for production
npm run start    # Start production server
npm run lint     # Run ESLint
```

---

## 🗺️ Roadmap

```
✅ Phase 0   — Core Dashboard (Done)
🔲 Phase 1   — localStorage Persistence
🔲 Phase 2   — Zustand Global State Management
🔲 Phase 3   — NextAuth.js User Authentication
🔲 Phase 4   — Supabase / Prisma Cloud Database
🔲 Phase 5   — Advanced Analytics Graphs
🔲 Phase 6   — Kanban Drag-and-Drop (dnd-kit)
```

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

<!-- Animated Footer via Capsule Render -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:2563eb&height=120&section=footer&animation=fadeIn" width="100%"/>

**Built with ❤️ by [Kanishka](https://github.com/kanishka)**

*Level up your career journey — one application at a time.*

<br/>

<img src="https://komarev.com/ghpvc/?username=kanishka&label=Profile%20Views&color=2563eb&style=flat-square" alt="Profile views"/>

</div>
