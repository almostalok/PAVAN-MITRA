<div align="center">

# 🌫️ PAVAN MITRA

### *Clearing The Smoke With Data*

**An interactive air quality dashboard for major Indian cities — built to make pollution data accessible, beautiful, and actionable.**

[![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=nextdotjs)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?style=for-the-badge&logo=framer&logoColor=white)](https://www.framer.com/motion/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

</div>

---

## 📖 Overview

**PAVAN MITRA** (पवन मित्र — *Friend of Air*) is a modern web application that tracks and visualises the **Air Quality Index (AQI)** for major Indian cities. With a sleek dark theme, scroll-driven animations, and an Apple-style city-card carousel, it transforms raw pollution data into an engaging and informative experience.

> 🇮🇳 Covering cities including **Delhi**, **Mumbai**, **Bengaluru**, **Kolkata**, **Chennai**, and **Hyderabad**.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🏙️ **City Cards Carousel** | Horizontally scrollable, Apple-inspired cards for each city with AQI at a glance |
| 📊 **AQI Dashboard** | Per-city detail pages with granular air-quality metrics |
| 🎞️ **Scroll Animations** | Framer Motion–powered entrance effects triggered as you scroll |
| ✍️ **Typewriter & Text-Generate Effects** | Dynamic headline animations for an immersive hero section |
| 🌫️ **Smoke Overlay** | Atmospheric smoke visual in the hero banner to reinforce the theme |
| 🌑 **Dark Theme** | High-contrast dark palette optimised for readability |
| 📱 **Responsive Layout** | Mobile-first design that adapts seamlessly from phones to desktops |

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Framework** | [Next.js 14](https://nextjs.org/) (App Router) |
| **UI Library** | [React 18](https://react.dev/) |
| **Styling** | [Tailwind CSS 3](https://tailwindcss.com/) + [tailwindcss-animate](https://www.npmjs.com/package/tailwindcss-animate) |
| **Animations** | [Framer Motion 11](https://www.framer.com/motion/) |
| **Icons** | [@tabler/icons-react](https://tabler.io/icons) · [lucide-react](https://lucide.dev/) |
| **Fonts** | Poppins · Yatra One · Protest Guerrilla (Google Fonts) |
| **Component Variants** | [Class Variance Authority](https://github.com/joe-bell/cva) · [clsx](https://github.com/lukeed/clsx) · [tailwind-merge](https://github.com/dcastil/tailwind-merge) |

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** v18 or later ([download](https://nodejs.org/))
- **npm** v9+ (bundled with Node.js)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/almostalok/PAVAN-MITRA.git
cd PAVAN-MITRA

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the app.

### Available Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the development server with hot-reload |
| `npm run build` | Create an optimised production build |
| `npm start` | Serve the production build locally |
| `npm run lint` | Run Next.js ESLint checks |

---

## 📁 Project Structure

```
PAVAN-MITRA/
├── public/                  # Static assets (city images, smoke overlay)
│   ├── delhi.png
│   └── smoke.png
└── src/
    ├── app/                 # Next.js App Router
    │   ├── (cities)/        # Route group for city detail pages
    │   │   ├── delhi/       # /delhi route
    │   │   └── mumbai/      # /mumbai route
    │   ├── layout.js        # Root layout (fonts, metadata)
    │   ├── page.js          # Home page
    │   └── globals.css      # Global CSS & Tailwind directives
    ├── components/
    │   ├── Header.jsx       # Animated hero section
    │   ├── CityCard.jsx     # City card data & carousel wrapper
    │   └── ui/              # Reusable UI primitives
    │       ├── apple-cards-carousel.jsx
    │       ├── text-generate-effect.jsx
    │       └── typewriter-effect.jsx
    ├── hooks/
    │   └── use-outside-click.js  # Detect clicks outside a ref
    └── lib/
        └── utils.js         # Tailwind class merging utilities
```

---

## 🗺️ Roadmap

- [ ] Integrate a live AQI data API (e.g., AQICN, OpenWeatherMap Air Pollution)
- [ ] Add more Indian cities
- [ ] Historical AQI trend charts
- [ ] Pollutant breakdown (PM2.5, PM10, NO₂, O₃, CO, SO₂)
- [ ] Health advisory cards based on AQI level
- [ ] PWA support for offline access and push notifications

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m "feat: add your feature"`
4. **Push** to your fork: `git push origin feature/your-feature-name`
5. **Open a Pull Request** and describe your changes

Please follow the existing code style and keep PRs focused on a single feature or fix.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ to promote air-quality awareness across India.

</div>
