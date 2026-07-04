# 🪐 Studio

[![Next.js Version](https://img.shields.io/badge/Next.js-v15.3.4-black?style=flat-square&logo=nextdotjs)](https://nextjs.org/)
[![React Version](https://img.shields.io/badge/React-v19.0.0-61dafb?style=flat-square&logo=react)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-v4.0-38bdf8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase-v11.9.1-ffca28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

An ultra-modern, high-performance web platform crafted by **[Alok345](https://github.com/Alok345)**. **Studio** leverages the cutting-edge capabilities of **Next.js 15 (App Router)**, **React 19**, **Tailwind CSS v4**, and **Firebase v11** to deliver a seamless, reactive digital workspace experience. Built with modularity, scalability, and design excellence at its core.

---

## ✨ Features

*   **🚀 Next.js 15 & Turbopack Ready:** Powered by the latest Next.js features, Server Components, and blazing-fast local compilation with Turbopack.
*   **⚛️ React 19 Ecosystem:** Optimized render cycles and leverages the latest React 19 patterns under the hood.
*   **🎨 Next-Gen Tailwind CSS v4:** Experience fluid styling workflows with the upgraded CSS-first Tailwind compiler, ensuring ultra-light production bundles and modern utility features.
*   **🔥 Real-time Firebase Core:** Seamlessly integrated Firebase engine (`v11.9.1`) facilitating robust serverless database pipelines, reactive storage, or authentication flows.
*   **🧩 Radix UI & Shadcn-Ready Architecture:** Accessible, raw, and unstyled primitives (Dialogs, Dropdowns, Tooltips, Collapsibles) configured beautifully to offer premium UX.
*   **🛠️ Type-Safe Engineering:** End-to-end static typing provided by TypeScript, ensuring fewer runtime bugs and a superior developer experience.

---

## 🛠️ Tech Stack

### Frontend & Core
| Technology | Description | Badge |
| :--- | :--- | :--- |
| **Next.js 15** | App Router, Server Actions, & Hydration | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) |
| **React 19** | Concurrent rendering and state optimization | ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) |
| **TypeScript** | Strict-type safety and intelligent autocompletion | ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) |

### Styling & UI Primitives
| Technology | Description | Badge |
| :--- | :--- | :--- |
| **Tailwind v4** | CSS utility-first layout rendering engine | ![Tailwind](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) |
| **Radix UI** | Accessible primitive web UI components | ![Radix](https://img.shields.io/badge/Radix_UI-151718?style=for-the-badge&logo=radix-ui&logoColor=white) |
| **Lucide Icons** | Beautiful, clean, vector-based SVG iconography | ![Lucide](https://img.shields.io/badge/Lucide_React-F59E0B?style=for-the-badge&logo=lucide&logoColor=white) |

### Backend & Infrastructure
| Technology | Description | Badge |
| :--- | :--- | :--- |
| **Firebase 11** | Scalable authentication & reactive database layer | ![Firebase](https://img.shields.io/badge/Firebase_11-FFCA28?style=for-the-badge&logo=firebase&logoColor=black) |

---

## 📂 Project Structure

The project emphasizes separation of concerns by cleanly grouping assets, page hierarchies, utilities, and components:

```bash
studio/
├── app/                  # Next.js App Router (Layouts, Pages, Routes)
├── components/           # Reusable UI & Layout Components (Radix + Tailwind)
├── context/              # React Context Providers (Auth, Themes, Firebase States)
├── hooks/                # Custom React Hooks (State logic, Firestore observers)
├── lib/                  # Third-party configurations (Firebase initialization, Utils)
├── public/               # Static assets (images, icons, fonts)
├── components.json       # Shadcn UI configuration file
├── eslint.config.mjs     # ESLint linting configurations
├── next.config.ts        # Next.js custom application configuration
├── package.json          # Dependencies & project metadata
├── postcss.config.mjs    # PostCSS pipeline settings
├── tsconfig.json         # TypeScript compiler configurations
└── README.md             # Project documentation
```

---

## ⚙️ Installation & Setup

Ensure you have **Node.js (>= 18.x)** and your preferred package manager installed.

### 1. Clone the Repository
```bash
git clone https://github.com/Alok345/studio.git
cd studio
```

### 2. Install Dependencies
```bash
npm install
# or
yarn install
# or
pnpm install
```

### 3. Setup Environment Variables
Create a `.env.local` file in the root directory to safely configure your Firebase Credentials:

```env
# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key_here
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain_here
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id_here
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket_here
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id_here
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id_here
```

---

## 🚀 Running the Project

### Local Development
Fire up the Next.js local server with the integrated **Turbopack** compiler for instant load times:

```bash
npm run dev
```
Your application will be live at: **[http://localhost:3000](http://localhost:3000)**

### Production Build
Build a highly optimized, static, and server-side ready bundle:

```bash
npm run build
```

### Run Production Server
Serve the compiled production-ready application locally:

```bash
npm run start
```

---

## 🔧 Linting & Code Quality

Keep the codebase clean, robust, and in line with React/Next.js best practices using the pre-configured ESLint rules:

```bash
npm run lint
```

---

## 🛡️ License

This project is licensed under the **MIT License**. Feel free to use, modify, and distribute it as you see fit.

---

<p align="center">
  Generated with 💜 by <strong>Alok345</strong>. Star this repository if you found it helpful!
</p>