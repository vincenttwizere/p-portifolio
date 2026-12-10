# Vincent Twizere - Personal Portfolio

A modern, responsive personal portfolio showcasing Vincent Twizere's profile, technical skills, featured work, and contact information.

## Overview

The portfolio is built as a single-page application with smooth navigation, animated interfaces, a persistent light/dark theme, an interactive technology showcase, and downloadable CV.

## Features

- Responsive layout for mobile, tablet, and desktop devices
- Light and dark themes with automatic system preference detection
- Scroll-aware navigation and mobile menu
- Animated hero introduction and rotating professional roles
- Orbiting frontend, backend, and development-tool showcases
- Flip-style project cards with code and demo links
- Paginated featured-project gallery
- Direct email, phone, GitHub, and LinkedIn contact actions
- Downloadable CV

## Tech Stack

- React 19
- Vite 8
- React Router
- Tailwind CSS
- Framer Motion
- React Three Fiber and Drei
- Three.js
- Heroicons
- D3
- React Globe
- EmailJS

## Project Structure

```text
src/
├── assets/          # Images, icons, and CV
├── components/
│   ├── about/       # About and orbiting technology components
│   ├── contact/     # Contact methods
│   ├── hero/        # Hero introduction
│   ├── projects/    # Project gallery and project cards
│   └── skills/      # Skills and orbiting technology display
├── context/         # Theme context and provider
├── App.jsx          # Application composition
└── main.jsx         # React entry point
```

## Getting Started

### Prerequisites

- Node.js 20.19 or newer
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/vincenttwizere/p-portifolio.git
cd p-portifolio
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed by Vite, usually `http://localhost:5173`.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Configuration

The project uses standard Vite environment handling. If EmailJS or other external services are added, define their credentials in a local `.env.local` file and expose only public Vite variables through the `VITE_` prefix.

Environment files are excluded by Git; never commit private credentials or API secrets.

## Production Build

```bash
npm run build
npm run preview
```

The production-ready files are generated in the `dist` directory.

## Deployment

The project can be deployed to Vercel, Netlify, or any static hosting provider that supports Vite applications. Configure the build command as `npm run build` and the output directory as `dist`.

## Contact

- **Email:** [v.twizere12@gmail.com](mailto:v.twizere12@gmail.com)
- **Phone:** [+250 786 618 907](tel:+250786618907)
- **GitHub:** [github.com/vincenttwizere](https://github.com/vincenttwizere)
- **LinkedIn:** [Vincent Twizere](https://www.linkedin.com/in/vincent-twizere-35595326a)
