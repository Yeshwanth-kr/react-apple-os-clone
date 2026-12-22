# macOS Big Sur Clone (`react-apple-os-clone`)

An interactive, browser-based **macOS Big Sur** desktop environment built with **React**, **TypeScript**, **Vite**, **Zustand**, **Styled Components**, and **Framer Motion**. Replicates core macOS desktop interactions including a dynamic scaling dock, top menu bar, light/dark theme switching, and customizable system accent colors.

**Live Demo:** [https://macos.yeshwanth.net](https://macos.yeshwanth.net)

![macOS Big Sur Clone — Interactive Web Desktop Environment](public/og-preview.png)

---

## Features

- **Dynamic Scaling Dock:** Physics-inspired dock hover and selection animations powered by **Framer Motion**.
- **Interactive Menu Bar:** Functional macOS-style top navbar with menus, selections, and click-away handling.
- **Light & Dark Mode:** Instant switching between light and dark desktop appearances via the System Settings modal.
- **Custom Wallpapers & Background Colors:** Tailor the desktop workspace with custom wallpaper and background options.
- **System Accent Color Preferences:** Customize active UI highlight colors across system controls.
- **Centralized UI State:** Lightweight, predictable desktop, wallpaper, selection, and theme state managed with **Zustand**.
- **SEO & Agent Ready:** Includes Open Graph/Twitter Card previews, JSON-LD structured data, `robots.txt`, `sitemap.xml`, `llms.txt`, and an ARD v0.91 manifest (`/.well-known/ard.json`).

---

## Tech Stack

- **Core:** React 18, TypeScript, Vite (`v8.x`)
- **State Management:** Zustand
- **Styling & Animation:** Styled Components, Framer Motion, React Icons
- **Code Quality:** ESLint (`v10.x`, Flat Config System with `--max-warnings 0`)
- **Containerization:** Docker & Docker Compose
- **CI/CD & Security:** GitHub Actions, Trivy, Dependabot
- **Hosting:** Vercel (`https://macos.yeshwanth.net`)

---

## Project Structure

```text
├── .github/
│   ├── workflows/
│   │   ├── dependabot-auto-merge.yml   # Auto-merge verified Dependabot PRs
│   │   ├── devops.yml                  # CI lint, build, and Trivy security scan
│   │   └── pipeline.yml                # Production Vercel CLI deploy pipeline
│   └── dependabot.yml                  # Automated npm, Docker & Actions updates
├── public/
│   ├── .well-known/
│   │   └── ard.json                    # Agentic Resource Discovery (ARD v0.91) manifest
│   ├── apple-touch-icon.png            # iOS home screen icon (180x180)
│   ├── favicon.ico                     # Multi-resolution favicon
│   ├── favicon-96x96.png               # High-resolution PNG favicon
│   ├── llms.txt                        # Machine-readable summary for AI agents
│   ├── og-preview.png                  # Social preview banner (1200x630)
│   ├── robots.txt                      # Crawler directives
│   ├── site.webmanifest                # Web app manifest
│   ├── sitemap.xml                     # XML sitemap for search engine indexing
│   ├── web-app-manifest-192x192.png    # PWA icon (192x192)
│   └── web-app-manifest-512x512.png    # PWA icon (512x512)
├── src/
│   ├── components/
│   │   ├── Dock/                       # Dynamic dock & app icon components
│   │   ├── Navbar/                     # Top menu bar & selection menus
│   │   ├── Setting/                    # System Settings modal (theme, wallpaper, accents)
│   │   └── index.ts                    # Component exports
│   ├── library/
│   │   ├── constant.ts                 # Dock items, wallpapers & accent color configs
│   │   ├── services.ts                 # Utility services
│   │   ├── types.ts                    # TypeScript type definitions
│   │   ├── useSelectionStore.ts        # Zustand store for active selections
│   │   ├── useSettingStore.ts          # Zustand store for settings modal state
│   │   ├── useThemeStore.ts            # Zustand store for light/dark theme
│   │   └── useWallpaperStore.ts        # Zustand store for desktop wallpaper
│   ├── App.tsx                         # Root desktop layout
│   ├── GlobalStyle.tsx                 # Styled Components global styles
│   └── main.tsx                        # Vite React entry point
├── index.html                          # Entry HTML with SEO, OG & JSON-LD metadata
├── eslint.config.js                    # ESLint v10 flat configuration
├── package.json                        # Dependencies and scripts (Node >=22)
├── tsconfig.json                       # TypeScript configuration
├── vite.config.ts                      # Vite bundler configuration
├── vercel.json                         # Vercel routing, rewrites & security headers
├── Dockerfile                          # Multi-stage production container build
├── docker-compose.yml                  # Local container runner
├── .dockerignore                       # Docker build context exclusions
├── .npmrc                              # npm configuration (legacy-peer-deps=true)
├── LICENSE                             # MIT License
└── README.md                           # Project documentation
```

---

## Local Development

### Prerequisites
- **Node.js** `>= 22.0.0`
- **npm**

### Option 1: Run with Vite
```bash
# 1. Clone the repository
git clone https://github.com/Yeshwanth-kr/react-apple-os-clone.git
cd react-apple-os-clone

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

Open `http://localhost:5173` in your browser to view the application.

### Option 2: Run with Docker Compose
Test the production container locally on port `8080`:

```bash
docker compose up --build -d
```

Then visit `http://localhost:8080`. To stop and remove the container:

```bash
docker compose down
```

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the Vite local development server |
| `npm run lint` | Runs ESLint v10 with `--max-warnings 0` |
| `npm run build` | Type-checks with `tsc` and builds the production bundle into `dist/` |
| `npm run preview` | Serves the production build locally for verification |

---

## Deployment & CI/CD

Hosted on **Vercel** at [https://macos.yeshwanth.net](https://macos.yeshwanth.net).

Git-based auto-deployments are disabled in `vercel.json` so deployments are controlled strictly through **GitHub Actions** on pushes to `main`:
- **Quality Gate:** Runs ESLint v10 (`--max-warnings 0`) and verifies the TypeScript + Vite production build.
- **Security Scanning:** Audits the repository with **Trivy** and keeps dependencies current via **Dependabot**.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

## Author

**V Yeshwanth Krishna**  
Portfolio: [https://yeshwanth.net](https://yeshwanth.net)  
GitHub: [@Yeshwanth-kr](https://github.com/Yeshwanth-kr)