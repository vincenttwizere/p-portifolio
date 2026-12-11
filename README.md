# 1. Vincent Twizere | The Digital Showcase

Personal portfolio showcasing my work, skills, and professional contact channels.

<p align="center">
  <a href="https://vincenttwizere-portifolio.vercel.app">
    <img src="https://img.shields.io/badge/Live_Site-3b82f6?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Live site">
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&amp;logo=react&amp;logoColor=20232A" alt="React 19">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&amp;logo=vite&amp;logoColor=white" alt="Vite 8">
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&amp;logo=tailwindcss&amp;logoColor=white" alt="Tailwind CSS 3.4">
  <img src="https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Deployed on Vercel">
  <img src="https://img.shields.io/badge/License-not_yet_declared-lightgrey?style=for-the-badge" alt="License not yet declared">
</p>

## Project Description

I built this portfolio as a responsive personal website for presenting my profile, technical expertise, projects, CV, and contact options. Its interface combines a fixed navigation experience with scrollable sections for the hero, skills, projects, and contact details.

The site is designed for recruiters, prospective clients, and collaborators who want to quickly understand how I work and how to reach me. Visitors can switch between light and dark themes, explore the skills and project sections, download my CV, and open direct email, phone, GitHub, or LinkedIn links.

The live portfolio is available at [vincenttwizere-portifolio.vercel.app](https://vincenttwizere-portifolio.vercel.app).

## Project Preview

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Home / Hero</strong><br>
      <img src="docs/screenshots/home.png" alt="Portfolio home and hero section">
    </td>
    <td align="center" width="50%">
      <strong>Projects</strong><br>
      <img src="docs/screenshots/projects.png" alt="Portfolio projects section">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>About / Experience</strong><br>
      <img src="docs/screenshots/about.png" alt="Portfolio about and experience section">
    </td>
    <td align="center" width="50%">
      <strong>Contact</strong><br>
      <img src="docs/screenshots/contact.png" alt="Portfolio contact section">
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <strong>Mobile View</strong><br>
      <img src="docs/screenshots/mobile.png" alt="Portfolio mobile view" width="393">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Light Theme</strong><br>
      <img src="docs/screenshots/light-theme.png" alt="Portfolio in light theme">
    </td>
    <td align="center" width="50%">
      <strong>Dark Theme</strong><br>
      <img src="docs/screenshots/dark-theme.png" alt="Portfolio in dark theme">
    </td>
  </tr>
</table>

## Visual Identity

I use a clean, technology-focused interface with responsive spacing, compact typography, blue accents, and neutral card surfaces. Tailwind's `class` dark-mode strategy switches the interface between light and dark themes; the selected preference is stored in browser local storage.

Roboto is the declared font, and the interface is structured around Tailwind CSS utilities with a consistent system of transitions and rounded surfaces.

| Element | Value |
| --- | --- |
| Primary | `#3b82f6` |
| Primary light | `#60a5fa` |
| Primary dark | `#2563eb` |
| Secondary | `#10b981` |
| Secondary light | `#34d399` |
| Secondary dark | `#059669` |
| Typography | Roboto, sans-serif |
| Background | Light gray / dark gray |

Framer Motion provides section entrances, hover effects, page transitions, and animated project cards. Orbiting technology and skill icons use continuously rotating Framer Motion elements rather than an active React Three Fiber or Three.js scene.

## Why I Built It

I built a custom portfolio because I wanted a single professional space that demonstrates both my frontend and full-stack skills. The project gave me a practical environment for experimenting with motion, responsive layouts, theme persistence, and interactive presentation patterns. It also lets me control how recruiters, clients, and collaborators discover my experience and current work.

## Technology

| Area | Technology |
| --- | --- |
| Framework | React 19, React DOM 19 |
| Build tool | Vite 8 |
| Styling | Tailwind CSS 3.4, PostCSS 8.4, Autoprefixer 10.4 |
| Routing | React Router DOM 7.5 |
| Animation | Framer Motion 12.6 |
| 3D libraries | Three.js 0.175, React Three Fiber 9.1, Drei 10.0 |
| Forms / Email | No form is implemented. `@emailjs/browser` is installed, but contact actions currently use email, phone, GitHub, and LinkedIn links |
| Icons | Heroicons 2.2, inline SVG assets |
| Data visualization | D3 7.9 |
| PWA | Web app manifest and service worker |
| Hosting | Vercel |
| Analytics | Vercel Speed Insights 2.0 |
| Linting | ESLint 9 with React Hooks and React Refresh plugins |

## Project Structure

```text
.
├── public/
│   ├── icons/                  # PWA icon assets
│   ├── manifest.json           # Installable web app metadata
│   ├── offline.html            # Offline fallback page
│   └── sw.js                   # Service worker and caching behavior
├── src/
│   ├── assets/                 # Profile image, CV PDF, and icon definitions
│   ├── components/
│   │   ├── about/              # About content and orbiting technology UI
│   │   ├── contact/            # Direct contact methods
│   │   ├── hero/               # Hero content and orbiting profile UI
│   │   ├── projects/           # Project data and flip-card showcase
│   │   ├── skills/             # Skills section and orbiting skill UI
│   │   ├── Navbar.jsx          # Desktop and mobile navigation
│   │   └── showcase/           # Additional showcase components
│   ├── context/
│   │   └── ThemeContext.jsx    # Persistent light/dark theme state
│   ├── App.jsx                 # Main section composition
│   ├── App.css                 # Legacy and presentation styles
│   ├── index.css               # Global Tailwind styles and animation rules
│   └── main.jsx                # React entry point
├── eslint.config.js            # ESLint configuration
├── postcss.config.js           # PostCSS configuration
├── tailwind.config.js          # Theme, typography, and animation configuration
├── vite.config.js              # Vite React and PDF asset configuration
├── index.html                  # HTML entry point, metadata, font, and PWA setup
└── package.json                # Dependencies and npm scripts
```

## Requirements

- Node.js `^20.19.0` or `>=22.12.0`
- npm
- A modern browser
- Optional EmailJS account only if EmailJS integration is added later

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/vincenttwizere/p-portifolio.git
   cd p-portifolio
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Configure the environment:

   ```bash
   # No environment variables are currently required.
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL shown by Vite, normally [http://localhost:5173](http://localhost:5173).

## Configuration / Environment Variables

The project currently has no environment variables referenced by the source code. There is no `.env.local` configuration required to run the existing site.

## Data and Storage

I keep section content and project entries inside their React components, primarily in `src/components/projects/Projects.jsx`, with profile, CV, and visual assets in `src/assets`. Navigation, theme state, skill display, and contact methods are also implemented directly in their component files.

The theme preference is stored in browser local storage under the `theme` key. The site has no backend or database; it is a static frontend application built with React and Vite.

Some project cards currently contain in-component placeholder project entries and placeholder GitHub/demo URLs. I update those entries and their links in `Projects.jsx` before presenting them as real work.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates an optimized production build in `dist/` |
| `npm run lint` | Runs ESLint across the project |
| `npm run preview` | Previews the production build locally |

## Testing

No automated test framework or test files are currently set up.

Before deploying, I run:

```bash
npm run lint
npm run build
npm run preview
```

I also verify the live experience at desktop and mobile widths, including navigation, theme switching, CV download, project-card interactions, and contact links.

## License

A license has not been declared in this repository yet. Until I add one, the source should not be treated as permission to reuse, publish, or distribute it.

**Contact:** [Live portfolio](https://vincenttwizere-portifolio.vercel.app) | [GitHub](https://github.com/vincenttwizere) | [LinkedIn](https://www.linkedin.com/in/vincent-twizere-35595326a)
