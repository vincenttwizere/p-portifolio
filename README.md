# Vincent Twizere - Personal Portfolio

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;height=220&amp;text=Vincent%20Twizere&amp;fontSize=48&amp;fontAlignY=38&amp;desc=Full-Stack%20Software%20Engineer%20%C2%B7%20Portfolio&amp;descAlignY=60&amp;descAlign=50&amp;animation=fadeIn&amp;color=0:111827,100:1f2937&amp;fontColor=ffffff">
    <img src="https://capsule-render.vercel.app/api?type=waving&amp;height=220&amp;text=Vincent%20Twizere&amp;fontSize=48&amp;fontAlignY=38&amp;desc=Full-Stack%20Software%20Engineer%20%C2%B7%20Portfolio&amp;descAlignY=60&amp;descAlign=50&amp;animation=fadeIn&amp;color=0:3b82f6,100:60a5fa&amp;fontColor=ffffff" alt="Vincent Twizere - Full-Stack Software Engineer Portfolio">
  </picture>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;weight=600&amp;size=24&amp;pause=1200&amp;color=3B82F6&amp;center=true&amp;vCenter=true&amp;width=700&amp;lines=Full-Stack+Developer;React+%26+Three.js+Enthusiast" alt="Typing animation displaying Vincent Twizere's roles">
</p>

<p align="center">
  <a href="https://vincenttwizere-portifolio.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-3b82f6?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Live portfolio demo">
  </a>
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/vincenttwizere/p-portifolio">
    <img src="https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Deployed on Vercel">
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=20232A" alt="React 19">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&amp;logo=vite&amp;logoColor=white" alt="Vite 8">
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS 3.4">
  <img src="https://img.shields.io/badge/Framer_Motion-12.6-BB4B96?style=for-the-badge&amp;logo=framer&amp;logoColor=white" alt="Framer Motion 12.6">
  <img src="https://img.shields.io/badge/Three.js-0.175-000000?style=for-the-badge&amp;logo=threedotjs&amp;logoColor=white" alt="Three.js 0.175">
  <img src="https://img.shields.io/github/last-commit/vincenttwizere/p-portifolio?style=for-the-badge&amp;color=3b82f6" alt="Last GitHub commit">
  <img src="https://img.shields.io/github/stars/vincenttwizere/p-portifolio?style=for-the-badge&amp;color=3b82f6&amp;logo=github" alt="GitHub repository stars">
</p>

<p align="center">
  <a href="https://vincenttwizere-portifolio.vercel.app"><strong>Live Demo</strong></a>
  ·
  <a href="#features"><strong>Features</strong></a>
  ·
  <a href="#tech-stack"><strong>Tech Stack</strong></a>
  ·
  <a href="#getting-started"><strong>Getting Started</strong></a>
  ·
  <a href="#contact"><strong>Contact</strong></a>
</p>

## Preview

### Light Theme

<p align="center">
  <img src="src/assets/white%20theme.png" alt="Portfolio homepage in light theme" width="960">
</p>

### Dark Theme

<p align="center">
  <img src="src/assets/dark%20theme%20%282%29.png" alt="Portfolio homepage in dark theme" width="960">
</p>

### Mobile View

<p align="center">
  <img src="src/assets/mobile%20view.png" alt="Portfolio homepage on an iPhone 14 Pro" width="393">
</p>

## About the Project

This is my personal developer portfolio: a responsive single-page experience for presenting my profile, technical skills, featured work, CV, and professional contact channels.

The interface combines React 19, Tailwind CSS, Framer Motion, and Three.js-based visual elements to create a polished experience across desktop, tablet, and mobile devices. It also includes persistent theme preferences and a mobile-friendly navigation experience.

## Features

- **Responsive interface** — Optimized layouts for desktop, tablet, and mobile screens
- **Light and dark themes** — Theme preference is stored locally for a consistent experience
- **Interactive presentation** — Smooth animations, rotating roles, orbiting technologies, and project interactions
- **Project showcase** — Dedicated project cards for featured work
- **CV access** — Downloadable PDF curriculum vitae
- **Professional contact links** — Quick access to email, LinkedIn, GitHub, and the live portfolio

[Back to top ↑](#vincent-twizere---personal-portfolio)

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind,threejs,js,html,css,vercel" alt="Technology stack icons for React, Vite, Tailwind CSS, Three.js, JavaScript, HTML, CSS, and Vercel">
</p>

| Category | Technologies |
| --- | --- |
| Core | React 19.0, React DOM 19.0 |
| Build | Vite 8.0 |
| Styling | Tailwind CSS 3.4, PostCSS 8.4, Autoprefixer 10.4 |
| Animation | Framer Motion 12.6 |
| 3D and Graphics | Three.js 0.175, React Three Fiber 9.1, Drei 10.0 |
| Data and UI | D3 7.9, Heroicons 2.2, React Router DOM 7.5 |
| Deployment | Vercel, Vercel Speed Insights 2.0 |

[Back to top ↑](#vincent-twizere---personal-portfolio)

## Project Structure

```text
.
├── public/                     # PWA assets and offline page
│   ├── icons/
│   ├── manifest.json
│   ├── offline.html
│   └── sw.js
├── src/
│   ├── assets/                 # Profile image, icons, and CV PDF
│   ├── components/
│   │   ├── about/              # About and orbiting technology components
│   │   ├── contact/            # Contact information
│   │   ├── hero/               # Hero and profile presentation
│   │   ├── projects/           # Project carousel and project cards
│   │   ├── showcase/           # Alternate project showcase components
│   │   └── skills/             # Skills and orbiting skill display
│   ├── context/
│   │   └── ThemeContext.jsx    # Persistent light/dark theme state
│   ├── App.jsx                 # Page composition
│   ├── App.css                 # Component-level styles
│   ├── index.css               # Global styles and Tailwind directives
│   └── main.jsx                # React entry point
├── index.html                  # HTML entry point
├── package.json                # Dependencies and npm scripts
├── tailwind.config.js          # Tailwind content, theme, and dark-mode config
└── vite.config.js              # Vite plugins and asset configuration
```

[Back to top ↑](#vincent-twizere---personal-portfolio)

## Getting Started

### Prerequisites

- Node.js `^20.19.0` or `>=22.12.0`
- npm

### 1. Clone the repository

```bash
git clone https://github.com/vincenttwizere/p-portifolio.git
cd p-portifolio
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

Open the local URL shown by Vite, typically `http://localhost:5173`.

### 4. Create a production build

```bash
npm run build
```

The optimized build is generated in `dist/`.

[Back to top ↑](#vincent-twizere---personal-portfolio)

## Available Scripts

| Script | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates a production build in `dist/` |
| `npm run lint` | Runs ESLint across the project |
| `npm run preview` | Previews the production build locally |

## Deployment

### Vercel

<p align="center">
  <a href="https://vercel.com/new/clone?repository-url=https://github.com/vincenttwizere/p-portifolio">
    <img src="https://vercel.com/button" alt="Deploy this portfolio to Vercel">
  </a>
</p>

### Netlify

Deploy by selecting the repository in Netlify, using `npm run build` as the build command and `dist` as the publish directory.

## Contact

<p align="center">
  <a href="mailto:v.twizere12@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email Vincent Twizere">
  </a>
  <a href="https://www.linkedin.com/in/vincent-twizere-35595326a">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="Vincent Twizere on LinkedIn">
  </a>
  <a href="https://github.com/vincenttwizere">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Vincent Twizere on GitHub">
  </a>
  <a href="https://vincenttwizere-portifolio.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-3b82f6?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Vincent Twizere portfolio">
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;height=100&amp;section=footer&amp;color=0:111827,100:1f2937">
    <img src="https://capsule-render.vercel.app/api?type=waving&amp;height=100&amp;section=footer&amp;color=0:3b82f6,100:60a5fa" alt="Decorative blue wave footer">
  </picture>
</p>

<p align="center">
  If you like this project, give it a ⭐
</p>
