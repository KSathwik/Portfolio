# Sathwik Katkam — AI & Software Engineer Portfolio

[![CI](https://github.com/KSathwik/portfolio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/KSathwik/portfolio/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-black?style=flat-square&logo=next.js)
![React 19](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Tailwind CSS v4](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=flat-square&logo=tailwind-css)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)

Production-grade developer portfolio built with **Next.js 16 (App Router)**, **React 19**, **Tailwind CSS v4**, **Framer Motion**, and **TypeScript**. 

Designed around the "Monsoon Ink" theme (warm paper, deep teal ink, a terracotta mark, in light and dark) with fluid typography, command palette search (`Cmd+K`), semantic accessibility (a11y), and all content kept in one typed data file.

---

## 🌟 Key Features

- 🎨 **Monsoon Ink Design System**: Warm paper light theme (`#FBFAF7`) and near-black dark theme (`#121211`), with design tokens in `app/tokens.css` and font pairing (Fraunces, Geist, Geist Mono, Caveat).
- 🔍 **Command Palette Search (`Ctrl + K` / `Cmd + K`)**: Sitewide instant search across all projects, skills, certifications, and experience items.
- ⚡ **Production Architecture**: Modular separation of concerns (`types/portfolio.ts`, `data/portfolio-data.ts`, `app/api/contact/route.ts`).
- 💬 **Site Assistant**: A chat widget that answers questions about my work by searching the site's own content in the browser (`lib/site-search.ts`); no external AI service is called.
- 🤖 **GenAI & RAG Focus**: Deep dives into Hybrid RAG (FAISS + BM25), Reciprocal Rank Fusion (RRF), Multi-Agent ReAct workflows, and Salesforce API integrations.
- ♿ **WCAG Accessibility Compliance**: Semantic `<article>` project cards, keyboard navigation (`tabIndex`, `onKeyDown`), `Escape` key dialog dismissals, and focus indicators.
- 🛡️ **Security**: Content Security Policy and security headers (`next.config.ts`); a contact API route with a same-origin check, rate limiting, a honeypot bot trap and strict payload validation.
- 📄 **Verified Resume Assets**: Direct PDF download and inline preview integration.

---

## 🛠️ Tech Stack

| Domain | Technologies |
| :--- | :--- |
| **Framework & Core** | Next.js 16 (App Router), React 19, TypeScript 5 |
| **Styling & Motion** | Tailwind CSS v4, Framer Motion, next-themes, Lucide Icons |
| **Generative AI & LLMs** | LangChain, FAISS Vector DB, BM25, OpenAI API, Gemini, Ollama, ReAct Agents |
| **Backend & Cloud** | Python, FastAPI, Flask, AWS Lambda, Azure App Services, Docker |
| **Databases & Infra** | PostgreSQL, FAISS, Amazon DynamoDB, SQLite |

---

## 📁 Repository Structure

```
portfolio/
├── app/
│   ├── api/
│   │   └── contact/
│   │       └── route.ts         # Contact form API route (origin check, rate limit, honeypot)
│   ├── tokens.css               # Monsoon Ink design tokens (light & dark)
│   ├── base.css                 # Base element styles
│   ├── globals.css              # Tailwind setup, shared classes & animations
│   ├── layout.tsx               # Root layout with fonts, SEO metadata & Schema.org JSON-LD
│   ├── page.tsx                 # Main page: composes every section
│   ├── robots.ts / sitemap.ts   # Search-engine files
│   └── opengraph-image.png      # Social preview image
├── components/
│   ├── command-palette.tsx      # Cmd+K sitewide search modal
│   ├── navigation.tsx           # Accessible sticky header with theme toggle
│   ├── resume-viewer.tsx        # Inline résumé preview & download
│   ├── ai/
│   │   ├── portfolio-chatbot.tsx   # Site assistant chat widget
│   │   ├── ai-systems-lab.tsx      # Interactive AI systems section
│   │   ├── rag-visualizer.tsx      # Hybrid retrieval walkthrough
│   │   └── agent-orchestrator.tsx  # Multi-agent workflow demo
│   └── sections/
│       ├── hero.tsx             # Introduction
│       ├── projects.tsx         # Project cards with detail dialogs
│       ├── experience.tsx       # Work experience
│       ├── skills.tsx           # Categorized technology stack
│       ├── education.tsx        # Academic history
│       ├── certifications.tsx   # Credentials
│       ├── off-the-clock.tsx    # Music & photos
│       └── contact.tsx          # API-backed contact form
├── data/
│   └── portfolio-data.ts        # All portfolio content in one place
├── lib/
│   ├── site-search.ts           # Search index used by the palette & chat
│   ├── motion.ts                # Shared animation settings
│   └── utils.ts                 # Class-name helper
├── types/
│   └── portfolio.ts             # TypeScript interfaces for the content model
└── public/
    ├── images/ & logos/         # Photos and company / certification logos
    └── resume.pdf               # Résumé
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js**: `v20.9.0` or higher (required by Next.js 16)
- **Package Manager**: `npm`, `pnpm`, or `yarn`

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/KSathwik/portfolio.git
   cd portfolio
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the development server:**
   ```bash
   npm run dev
   ```

4. **Open in browser:**
   Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

---

## 🧪 Quality & CI/CD

The same checks run in GitHub Actions on every push and pull request to `main` (`.github/workflows/ci.yml`); pushes to `main` then deploy to Vercel. To run them locally:

```bash
# Type check TypeScript definitions
npx tsc --noEmit

# Run ESLint
npm run lint

# Build production bundle
npm run build
```

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

**Developed with ❤️ by [Sathwik Katkam](https://github.com/KSathwik)**
