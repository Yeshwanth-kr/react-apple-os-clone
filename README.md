# macOS Big Sur Clone (`react-apple-os-clone`)

An interactive, browser-based **macOS Big Sur** desktop environment built with **React**, **TypeScript**, **Vite**, **Zustand**, and **Framer Motion**. Replicates core macOS desktop interactions including a dynamic scaling dock, light/dark theme switching, and customizable system accent colors.

**Live Demo:** [https://macos.yeshwanth.net](https://macos.yeshwanth.net)

---

## Preview

<img src="https://github.com/mirayatech/macos-big-sur-clone/assets/71933266/94d7f9b9-ef18-4346-b90f-b92fbc12669a" width="100%" alt="macOS Big Sur Clone Desktop Preview" />

---

## Features

- **Dynamic Scaling Dock:** Physics-inspired dock hover and selection animations powered by **Framer Motion**.
- **Light & Dark Mode:** Instant switching between light and dark desktop appearances via the system settings modal.
- **Custom Wallpapers & Background Colors:** Tailor the desktop workspace with custom background color options.
- **System Accent Color Preferences:** Customize active UI highlight colors across system controls (blue, green, orange, and more).
- **Centralized UI State:** Lightweight, predictable desktop and theme state managed with **Zustand**.

---

## Tech Stack

- **Core:** React, TypeScript, Vite
- **State Management:** Zustand
- **Animation & UI:** Framer Motion

---

## Project Structure

```text
├── public/               # Static assets, apple.png icon, sitemap.xml, and robots.txt
├── src/
│   ├── components/       # Dock, top menu bar, settings modal, and desktop UI components
│   ├── constants/        # Dock items, wallpapers, and system accent color configurations
│   ├── store/            # Zustand state store for theme and desktop preferences
│   ├── App.tsx           # Root desktop layout
│   └── main.tsx          # Vite React entry point
├── index.html            # HTML entry template with SEO metadata and JSON-LD schema
├── vercel.json           # Vercel SPA client-side rewrite rules
└── vite.config.ts        # Vite bundler configuration
```

## Local Development

### Prerequisites
- Node.js 18+ and npm

### Setup & Run
```bash
# 1. Clone the repository
git clone [https://github.com/Yeshwanth-kr/react-apple-os-clone.git](https://github.com/Yeshwanth-kr/react-apple-os-clone.git)
cd react-apple-os-clone

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open http://localhost:5173 in your browser to view the application.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite local development server |
| `npm run build` | Builds the optimized production bundle into `dist/` |
| `npm run preview` | Serves the production build locally for verification |

---

## Deployment

Hosted on **Vercel** at [https://macos.yeshwanth.net](https://macos.yeshwanth.net) with automatic deployments triggered on pushes to `main`.

---

## Author

**V Yeshwanth Krishna**  
Portfolio: [https://yeshwanth.net](https://yeshwanth.net)  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)
