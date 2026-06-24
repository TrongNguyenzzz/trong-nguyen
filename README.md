# Trong Nguyen - Personal Portfolio Website

A modern, responsive personal portfolio website built with React.js showcasing my projects, technical skills, and professional background.

**Live Site:** Deployed on [Vercel](https://vercel.com)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Pages](#pages)
- [Projects Showcased](#projects-showcased)
- [Deployment](#deployment)
- [Contact](#contact)

---

## Overview

This is the personal portfolio website of **Do Phu Trong Nguyen**, an alumni of The University of Arizona with majors in Computer Science, Data Science, and Statistics. The site features an interactive particle background, typewriter animations, and a clean multi-page layout to present professional information and projects.

---

## Features

- **Interactive Particle Backgrounds** - Animated particle effects using tsparticles on each page
- **Typewriter Effect** - Dynamic text animation on the home page cycling through roles
- **Responsive Design** - Mobile-friendly layout using React Bootstrap's grid system
- **Multi-Page Routing** - Client-side routing with React Router v6
- **Project Showcase** - Cards displaying project details with links to GitHub repos and live demos
- **Resume Download** - Quick access to downloadable resume
- **Social Links** - Direct links to LinkedIn, GitHub, and email

---

## Tech Stack

### Core

| Technology | Purpose |
|---|---|
| [React 18](https://reactjs.org/) | UI framework |
| [React Router v6](https://reactrouter.com/) | Client-side routing |
| [React Bootstrap](https://react-bootstrap.github.io/) | UI component library |
| [Bootstrap 5](https://getbootstrap.com/) | CSS framework |

### Libraries & Utilities

| Library | Purpose |
|---|---|
| [tsparticles](https://particles.js.org/) | Animated particle backgrounds |
| [react-tsparticles](https://www.npmjs.com/package/react-tsparticles) | React wrapper for tsparticles |
| [typewriter-effect](https://www.npmjs.com/package/typewriter-effect) | Typewriter text animation |
| [react-icons](https://react-icons.github.io/react-icons/) | Icon components (FontAwesome, DevIcons, etc.) |
| [react-pdf](https://www.npmjs.com/package/react-pdf) | PDF rendering |

### Development & Build

| Tool | Purpose |
|---|---|
| [Create React App](https://create-react-app.dev/) | Project scaffolding & build tooling |
| [Vercel](https://vercel.com) | Hosting & deployment |

---

## Project Structure

```
trong-nguyen/
├── public/
│   ├── index.html              # HTML template
│   ├── favicon.ico             # Site favicon
│   ├── manifest.json           # PWA manifest
│   └── robots.txt              # Search engine crawling rules
├── src/
│   ├── App.js                  # Main app with routing configuration
│   ├── App.css                 # Global app styles
│   ├── index.js                # React entry point
│   ├── assets/                 # Images, PDFs, and static assets
│   │   ├── trong_nguyen.jpg    # Profile photo
│   │   ├── vietnam.png         # Vietnam flag icon
│   │   ├── uofa.png            # University of Arizona logo
│   │   ├── graduation.jpg     # Graduation photo
│   │   └── ...                 # Project screenshots & icons
│   └── components/
│       ├── Navbar.js           # Navigation bar component
│       ├── Navbar.css          # Navigation styles
│       ├── Home/
│       │   ├── Home.js         # Home page (intro, social links, resume)
│       │   ├── Home.css        # Home page styles
│       │   ├── Resume.css      # Resume button styles
│       │   └── Type.js         # Typewriter animation component
│       ├── About/
│       │   ├── About.js        # About page (bio, skills)
│       │   ├── About.css       # About page styles
│       │   ├── TechStack.js    # Programming languages section
│       │   ├── Familiar.js     # Familiar technologies section
│       │   └── ToolStack.js    # Development tools section
│       ├── Project/
│       │   ├── Project.js      # Projects listing page
│       │   ├── Project.css     # Projects page styles
│       │   └── ProjectCard.js  # Individual project card component
│       └── Particle/
│           ├── Particle.js     # Particle background (Home)
│           ├── Particle.css
│           ├── Particle1.js    # Particle background (About)
│           ├── Particle1.css
│           ├── Particle2.js    # Particle background (Projects)
│           └── Particle2.css
├── .env.production             # Production environment variables
├── .gitignore                  # Git ignore rules
├── package.json                # Dependencies & scripts
├── package-lock.json           # Dependency lock file
└── pnpm-lock.yaml              # pnpm lock file
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16 or higher recommended)
- [npm](https://www.npmjs.com/) or [pnpm](https://pnpm.io/)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/TrongNguyenzzz/trong-nguyen.git
   cd trong-nguyen
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or
   pnpm install
   ```

3. **Start the development server**

   ```bash
   npm start
   ```

4. **Open in browser**

   Navigate to [http://localhost:3000](http://localhost:3000)

---

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Runs the app in development mode at `localhost:3000` |
| `npm run build` | Builds the app for production to the `build/` folder |
| `npm test` | Launches the test runner in interactive watch mode |
| `npm run eject` | Ejects from Create React App (one-way operation) |

---

## Pages

### Home (`/Home`)

The landing page featuring:
- Profile photo and greeting
- University of Arizona affiliation
- Typewriter animation cycling through: "Software Developer", "Sport Enthusiast", "League of Legends Gamer"
- Resume download button
- Social media links (LinkedIn, GitHub, Email)

### About (`/About`)

Personal biography and technical skills organized into:
- **Coding Languages** - Java, Python, C++, C
- **Familiar With** - SQL, JavaScript, Git, React, CSS, HTML, Assembly, RStudio, Ruby
- **Tools** - AWS, GitHub, VS Code, Slack, Linux, LaTeX

### Projects (`/Project`)

A showcase of notable projects displayed as cards, each with descriptions, tech stacks, and links to source code and demos.

---

## Projects Showcased

| Project | Description | Tech Stack |
|---|---|---|
| **Hotel Management** | Full-stack hotel booking system with REST APIs deployed on AWS | Java, JavaScript, React, Spring Boot |
| **Spotify Simulation** | Podcast player with GUI, playback controls, and download features | Java, JavaFX |
| **COVID-19 Severity Prediction** | ML research analyzing 5200+ proteins across 500 patients | RStudio, Python, Regression Models |
| **Campus Health Simulation** | Multi-user appointment scheduling with 3NF/BCNF database design | Java, SQL |
| **Nearest Restroom Navigation** | Location-based restroom finder with ratings and reviews | Java, Python, Google APIs, Android Studio |
| **Connect 4 Game** | Classic Connect 4 with player vs computer and player vs player modes | Java |

---

## Deployment

This project is configured for deployment on **Vercel** with zero configuration.

### Deploy to Vercel

1. Push your code to GitHub
2. Import the repository on [Vercel](https://vercel.com/new)
3. Vercel auto-detects the Create React App framework and configures the build

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/TrongNguyenzzz/trong-nguyen)

### Environment Variables

| Variable | Description |
|---|---|
| `REACT_APP_VERCEL_ANALYTICS_ID` | Vercel Web Analytics ID (auto-injected on Vercel) |

---

## Contact

- **LinkedIn:** [linkedin.com/in/trongnguyen197](https://www.linkedin.com/in/trongnguyen197/)
- **GitHub:** [github.com/TrongNguyenzzz](https://github.com/TrongNguyenzzz)
- **Email:** [trongnguyen190701@gmail.com](mailto:trongnguyen190701@gmail.com)

---

## License

This project is private and not licensed for redistribution.
