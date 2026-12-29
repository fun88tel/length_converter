# LengthFlow

An all-in-one, responsive multi-unit length converter built for instant, simultaneous conversion across **11 length units**—from kilometers (`km`) and nautical miles (`nmi`) all the way down to micrometers (`μm`) and nanometers (`nm`). Designed as a lightweight single-file web application with zero build steps.

## Features
- **Simultaneous All-Unit Conversion:** Edit *any* unit field to instantly recalculate all 11 units (`km`, `mi`, `nmi`, `m`, `yd`, `ft`, `in`, `cm`, `mm`, `μm`, `nm`).
- **Smart Number Formatting:** Automatically uses clean decimals for everyday numbers and scientific notation for extremely small (`< 1e-6`) or large (`> 1e12`) values.
- **System Badges:** Clearly categorizes every unit as **Metric**, **Imperial**, or **Nautical** for effortless scanning.
- **Light & Dark Mode:** Smooth theme toggling persisted via `localStorage`.
- **Quick Presets & One-Click Copy:** Handy preset chips (`1 km`, `1 mi`, `1 nmi`, `100 m`, `6 ft`, `1 in`, `500 nm`) and per-unit copy buttons with toast notifications.
- **Persistent Conversion History:** Save conversion snapshots locally and reload them with a single click.
- **Formula Reference:** Built-in collapsible cheat sheet showing exact base factors relative to `1 meter`.

## Tech Stack
- HTML5
- CSS3 / [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- Vanilla JavaScript (ES6+)
- Google Fonts (`Inter` & `JetBrains Mono`)

## Getting Started
Open `lengthflow.html` (or rename it to `index.html`) in any modern browser, or deploy it directly with **GitHub Pages**.