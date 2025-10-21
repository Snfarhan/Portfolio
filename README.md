# Muhammad Farhan's Portfolio

A modern, responsive personal portfolio website built with Next.js, showcasing my skills in full-stack development, AI/ML, and web technologies. This project demonstrates clean architecture, smooth animations, and interactive UI components, reflecting my passion for creating intuitive user experiences.

## 📖 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Project](#running-the-project)
- [Deployment](#deployment)
- [Contact](#contact)

## Overview

This portfolio serves as a dynamic showcase of my professional journey as a Computer Science Engineer specializing in AI/ML and web development. Key sections include:

- **Home**: Introduction with bio, skills summary, downloadable CV, and social links.
- **Projects**: Interactive slider featuring seven diverse projects (e.g., Java-based car rental systems, Flutterflow mobile apps, Python AI tools) with detailed descriptions, tech stacks, and visuals.
- **Profile**: Tabbed interface for About Me, Experience, Education, and Skills, with scrollable content and tooltips for enhanced usability.

The site emphasizes accessibility, performance, and visual appeal through Framer Motion animations and Tailwind CSS utilities, ensuring a seamless experience across devices.

🔗 **[Live Demo](https://your-portfolio-url.vercel.app)** (Deployed on Vercel – check it out!)

## Features

- **Responsive Design**: Fully mobile-first with Tailwind CSS, adapting seamlessly from desktop to mobile.
- **Smooth Animations**: Page transitions and stair effects using Framer Motion for engaging user interactions.
- **Interactive Components**: Swiper sliders for project galleries, tabbed navigation for profile sections, and tooltips for GitHub links.
- **Performance Optimized**: Next.js features like static generation and image optimization for fast load times.
- **Accessibility**: Semantic HTML, ARIA labels, and keyboard navigation support.
- **Downloadable Assets**: Direct CV download integrated into the UI.

## Tech Stack

| Category | Technologies/Tools |
|----------|-------------------|
| **Framework** | Next.js, React, TypeScript |
| **Styling** | Tailwind CSS, Shadcn/ui (custom components) |
| **Animations** | Framer Motion |
| **UI Libraries** | Swiper.js (sliders), Lucide React (icons), React Icons |
| **State/UI** | useState (React hooks), TooltipProvider |
| **Build Tools** | Google Fonts (Poppins), PostCSS |

## Project Structure

The project follows Next.js App Router conventions for modularity and scalability:

```
portfolio/
├── app/
│   ├── globals.css          # Global styles with Tailwind directives
│   ├── layout.jsx           # Root layout with fonts, header, and transitions
│   ├── page.jsx             # Home page (hero section with photo, stats, socials)
│   ├── profile/
│   │   └── page.jsx         # Profile page (tabs for about, experience, etc.)
│   └── projects/
│       └── page.jsx         # Projects page (swiper slider with project data)
├── components/
│   ├── ui/                  # Shadcn/ui components (Button, Tabs, Tooltip, etc.)
│   ├── Header.jsx           # Site header
│   ├── PageTransition.jsx   # Framer Motion page transitions
│   ├── StairTransition.jsx  # Custom stair-step animation
│   ├── Photo.jsx            # Profile photo component
│   ├── Social.jsx           # Social media icons
│   ├── Stats.jsx            # Home stats section
│   └── WorkSliderBtns.jsx   # Project slider navigation
├── public/                  # Static assets (images, PDF resume)
├── assets/                  # Project images
└── README.md                # This file
```

This structure separates concerns: `app/` for routing and pages, `components/` for reusable UI elements.

## Getting Started

### Prerequisites

- Node.js (v18+)
- npm or yarn
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/portfolio.git
cd portfolio
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

### Running the Project

1. Start the development server:
```bash
npm run dev
# or
yarn dev
```

2. Open [http://localhost:3000](http://localhost:3000) in your browser.

The site will auto-reload on code changes. For production builds:

```bash
npm run build
npm start
```

## Deployment

This project is deployed on **Vercel** for instant previews and custom domains. To deploy your fork:

1. Push to GitHub.
2. Connect to Vercel via CLI: `vercel --prod`.
3. Environment variables (if any) can be set in the Vercel dashboard.

## Contact

**Muhammad Farhan**

- 📧 Email: [snfarhan2014@gmail.com](mailto:snfarhan2014@gmail.com)
- 📱 Phone: (+971) 55 3438700
- 💼 LinkedIn: [linkedin.com/in/muhammad-farhan](https://linkedin.com/in/muhammad-farhan)
- 🐙 GitHub: [github.com/yourusername](https://github.com/yourusername)

Feel free to reach out for collaborations, feedback, or opportunities in web development/AI/ML!

---

Built with ❤️ using Next.js. Last updated: October 21, 2025
