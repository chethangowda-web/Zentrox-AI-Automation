<div align="center">

<!-- LOGO PLACEHOLDER -->
<!-- Replace with your actual logo -->
<img src="https://via.placeholder.com/120x120/1a1f36/4A90E2?text=Z" alt="Zentrox AI Logo" width="120" height="120" style="border-radius: 16px;" />

<br />

# Zentrox AI

### Automate Smarter. Scale Faster.

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vercel.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](./LICENSE)

<br />

[🌐 Live Site](#-demo) · [📖 Docs](#-getting-started) · [🐛 Report Bug](https://github.com/your-username/zentrox-ai/issues) · [✨ Request Feature](https://github.com/your-username/zentrox-ai/issues)

</div>

---

## 📌 Overview

**Zentrox AI** is an AI automation and growth systems company that helps businesses eliminate repetitive tasks, streamline operations, qualify leads, and scale efficiently using intelligent workflows.

This repository contains the source code for the **official Zentrox AI website** — a high-performance, visually rich marketing and portfolio platform built to convert visitors into clients. It showcases Zentrox AI's services, interactive workflow demos, and automation systems — serving as both a brand presence and a live proof of capability.

> Built for potential clients, startup founders, and developers who want to see AI automation done right.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎨 **Responsive Design** | Fully optimized for mobile, tablet, and desktop across all viewports |
| ⚡ **Interactive Workflow Visualizations** | Live animated demos of Lead Qualification, Support Automation, and Content Pipeline systems |
| 🌑 **Dark Mode First** | Premium dark UI with carefully tuned contrast and color hierarchy |
| 🔍 **SEO Optimized** | Metadata, Open Graph tags, sitemap, and robots.txt configured out of the box |
| 🎬 **Smooth Animations** | Framer Motion and GSAP-powered transitions and scroll effects |
| ♿ **Accessibility Support** | ARIA-compliant components, keyboard navigation, and semantic HTML |
| 📬 **Contact Form** | Integrated contact form for lead capture and client inquiries |
| 🤖 **Demo Automation Systems** | Interactive maps showing real AI workflow architectures |
| 🚀 **Performance Optimized** | Next.js App Router with server components and optimized asset loading |

---

## 🖥️ Demo

> **Live Website:** [https://zentrox-ai.vercel.app](https://zentrox-ai.vercel.app) ← _Replace with your actual URL_

### Screenshots

<div align="center">

| Hero Section | Automation in Action |
|:---:|:---:|
| ![Hero](./public/screenshots/hero.png) | ![Demo](./public/screenshots/demo.png) |

| Services | Tech Stack |
|:---:|:---:|
| ![Services](./public/screenshots/services.png) | ![Tech Stack](./public/screenshots/tech.png) |

</div>

> 📸 _Add screenshots to `/public/screenshots/` and update the paths above._

### Demo GIF

<!-- Add a demo GIF here -->
<!-- ![Zentrox AI Demo](./public/demo.gif) -->

> 🎥 _Record a walkthrough GIF and place it at `/public/demo.gif` to bring this section to life._

---

## 🛠️ Tech Stack

| Layer | Technology | Version | Purpose |
|---|---|---|---|
| **Framework** | [Next.js](https://nextjs.org/) | 15 | App Router, SSR, routing |
| **Language** | [TypeScript](https://www.typescriptlang.org/) | 5 | Type safety throughout |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) | 4 | Utility-first styling |
| **Animation** | [Framer Motion](https://www.framer.com/motion/) | latest | Page and component animations |
| **Animation** | [GSAP](https://gsap.com/) | latest | Advanced scroll and timeline animations |
| **3D / Canvas** | [React Three Fiber](https://docs.pmnd.rs/react-three-fiber) | latest | WebGL and 3D backgrounds |
| **Icons** | [Lucide React](https://lucide.dev/) | latest | Consistent icon system |
| **Deployment** | [Vercel](https://vercel.com/) | — | CI/CD and hosting |

---

## 📁 Project Structure

```
zentrox-ai/
├── app/                        # Next.js App Router
│   ├── layout.tsx              # Root layout with metadata
│   ├── page.tsx                # Home page
│   ├── globals.css             # Global styles
│   └── favicon.ico
├── components/                 # Reusable UI components
│   ├── ui/                     # Primitives (buttons, cards, inputs)
│   ├── sections/               # Page sections (Hero, Services, Demo...)
│   │   ├── HeroSection.tsx
│   │   ├── AutomationDemo.tsx
│   │   ├── ServicesGrid.tsx
│   │   ├── TechStack.tsx
│   │   ├── AboutSection.tsx
│   │   └── ContactSection.tsx
│   ├── layout/                 # Navbar, Footer
│   └── animations/             # GSAP and Framer Motion wrappers
├── lib/                        # Utility functions and helpers
│   ├── utils.ts
│   └── constants.ts
├── hooks/                      # Custom React hooks
├── types/                      # TypeScript type definitions
├── public/                     # Static assets
│   ├── screenshots/
│   └── icons/
├── .env.local                  # Local environment variables (gitignored)
├── .env.example                # Environment variable template
├── next.config.ts              # Next.js configuration
├── tailwind.config.ts          # Tailwind configuration
├── tsconfig.json               # TypeScript configuration
└── package.json
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:

- **Node.js** >= 18.17.0
- **npm** >= 9.x

```bash
node --version
npm --version
```

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/your-username/zentrox-ai.git
cd zentrox-ai
```

2. **Install dependencies**

```bash
npm install
```

3. **Set up environment variables**

```bash
cp .env.example .env.local
```

Then fill in the values in `.env.local` (see [Environment Variables](#-environment-variables) below).

### Running Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
npm run build
npm run start
```

### Other Commands

```bash
npm run lint          # Run ESLint
npm run type-check    # Run TypeScript type checking
```

---

## 🔐 Environment Variables

Create a `.env.local` file in the project root. Use the template below:

```env
# .env.example

# ─── Site ────────────────────────────────────────────────
NEXT_PUBLIC_SITE_URL=

# ─── Calendly Integration ────────────────────────────────
NEXT_PUBLIC_CALENDLY_URL=

# ─── Contact / Email ─────────────────────────────────────
CONTACT_EMAIL=

# ─── Analytics (optional) ────────────────────────────────
# NEXT_PUBLIC_GA_MEASUREMENT_ID=
```

> ⚠️ Never commit `.env.local` to version control. It is listed in `.gitignore` by default.

---

## ☁️ Deployment

Zentrox AI is deployed on **Vercel** for zero-config, production-grade hosting.

### Deploy to Vercel (Recommended)

1. **Push your code to GitHub**

```bash
git push origin main
```

2. **Import the repository on Vercel**

   Go to [vercel.com/new](https://vercel.com/new), select your repository, and click **Deploy**.

3. **Configure environment variables**

   In your Vercel project settings, go to **Settings → Environment Variables** and add all variables from `.env.example`.

4. **Set the framework preset**

   Vercel auto-detects Next.js. No additional configuration needed.

5. **Deploy**

   Every push to `main` triggers an automatic production deployment. Pull requests get preview deployments automatically.

### Manual Deploy via CLI

```bash
npm install -g vercel
vercel login
vercel --prod
```

---

## 📊 Performance & SEO

Zentrox AI is built with a performance-first mindset.

**Lighthouse Targets**

| Category | Score |
|---|---|
| Performance | 95+ |
| Accessibility | 95+ |
| Best Practices | 100 |
| SEO | 100 |

**SEO & Discoverability**

- ✅ Dynamic metadata via Next.js `generateMetadata`
- ✅ Open Graph and Twitter card tags
- ✅ Auto-generated `sitemap.xml` via `next-sitemap`
- ✅ `robots.txt` configured for search crawlers
- ✅ Canonical URLs on all pages
- ✅ Semantic HTML5 structure

**Core Web Vitals**

- Images served with `next/image` for automatic optimization and lazy loading
- Fonts loaded via `next/font` to eliminate layout shift
- Server Components used by default to minimize client-side JavaScript

---

## 🗺️ Roadmap

Planned improvements for future releases:

- [ ] **CMS Integration** — Headless CMS (Sanity or Contentlayer) for managing content without code
- [ ] **Blog** — Technical articles on AI automation, workflow design, and growth systems
- [ ] **Case Studies** — In-depth client success stories with measurable outcomes
- [ ] **Analytics Dashboard** — Internal dashboard for tracking site performance and lead metrics
- [ ] **Multi-Language Support** — i18n support for global audiences
- [ ] **Pricing Page** — Transparent, tiered pricing for automation packages
- [ ] **Client Portal** — Authenticated portal for active clients to track project progress

---

## 🤝 Contributing

Contributions are welcome and appreciated. Here's how to get involved:

1. **Fork** the repository
2. **Create** a feature branch

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Commit** your changes with a clear message

   ```bash
   git commit -m "feat: add your feature description"
   ```

4. **Push** to your fork

   ```bash
   git push origin feature/your-feature-name
   ```

5. **Open a Pull Request** against the `main` branch

### Guidelines

- Follow the existing code style (ESLint + Prettier configured)
- Write meaningful commit messages following [Conventional Commits](https://www.conventionalcommits.org/)
- Keep PRs focused — one feature or fix per PR
- Update documentation if you're changing behavior

> For major changes, please open an issue first to discuss the approach.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## 📬 Contact

Have a project in mind, or want to collaborate?

**Chethan Gowda** — Founder & Builder, Zentrox AI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/your-handle)
[![Email](https://img.shields.io/badge/Email-founder.zentrox%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:founder.zentrox@gmail.com)

---

<div align="center">

Built by [Zentrox AI](https://zentrox-ai.vercel.app) · Automate Smarter. Scale Faster.

</div>
