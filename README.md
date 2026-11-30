# AI Resume Builder

**React + Vite app to draft, preview, and share resumes — Clerk sign-in, Gemini writing help, and a Strapi API.**

<p align="center">
  <img src="https://img.shields.io/badge/React-18-00ffc6?style=for-the-badge&logo=react&logoColor=00ffc6&labelColor=0d1117" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-5-00ffc6?style=for-the-badge&logo=vite&logoColor=00ffc6&labelColor=0d1117" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Clerk-Auth-00ffc6?style=for-the-badge&logo=clerk&logoColor=00ffc6&labelColor=0d1117" alt="Clerk" />
  <img src="https://img.shields.io/badge/Gemini-1.5%20Flash-00ffc6?style=for-the-badge&logo=googlegemini&logoColor=00ffc6&labelColor=0d1117" alt="Gemini" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-00ffc6?style=for-the-badge&logo=tailwindcss&logoColor=00ffc6&labelColor=0d1117" alt="Tailwind CSS 3" />
</p>

## Overview

This repository is the **frontend** for a resume builder. It is a Vite + React SPA with React Router. Sign-in is handled by Clerk. Resume documents are stored on an external Strapi API (`user-resumes` collection). Gemini 1.5 Flash is used to generate JSON for writing assistance. There is no backend or Strapi project in this repo — you point the client at your own API base URL. The sibling repo `AI-Resume-Builder-Admin` is empty.

## Features

- **Landing and dashboard** — home page, a signed-in dashboard of your resumes, and a button to create a new one
- **Editor** (`/dashboard/resume/:resumeId/edit`) — forms for personal details, summary, experience, education, and skills, plus a live preview and theme color picker
- **AI help** — Gemini chat session (`service/AIModal.js`) returns JSON used by the editor forms
- **View, PDF, and share** — `/my-resume/:resumeId/view` renders the resume, can export with `react-to-pdf`, and can share the public view URL
- **Auth** — `/auth/sign-in` via Clerk; unauthenticated users hitting the dashboard shell are redirected to sign-in

The Strapi client (`service/GlobalApi.js`) supports create, list (filter by user email), update, get-by-id, and delete.

## Tech stack

| Area | Technology |
|------|------------|
| UI | React 18, Vite 5, Tailwind CSS 3, Radix/shadcn-style components, Lucide |
| Routing | React Router 6 |
| Auth | Clerk (`@clerk/clerk-react`) |
| AI | `@google/generative-ai` (Gemini 1.5 Flash) |
| API | Axios → Strapi REST (`/api/user-resumes`) |
| Export | `react-to-pdf`, `react-web-share`, `react-simple-wysiwyg` |

## Project structure

```
├── index.html
├── vite.config.js
├── service/
│   ├── AIModal.js             # Gemini client
│   └── GlobalApi.js           # Strapi resume CRUD
└── src/
    ├── main.jsx               # ClerkProvider + routes
    ├── App.jsx                # Signed-in shell
    ├── home/
    ├── auth/sign-in/
    ├── dashboard/             # Resume list + editor
    ├── my-resume/             # Public/view + PDF
    ├── context/               # ResumeInfoContext
    └── components/            # Header + UI primitives
```

## Getting started

Requires **Node.js 18+**, a Clerk application, a Google AI API key, and a Strapi instance with a `user-resumes` collection.

```bash
npm install
# Create a .env file with the variables below
npm run dev
```

Then open the Vite dev server. Build with `npm run build` and preview with `npm run preview`.

## Environment variables

There is no `.env.example` in the repo. Vite reads these names from a local `.env`. **Do not put secrets in the repo.**

| Name | Used for |
|------|----------|
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `VITE_GOOGLE_AI_API_KEY` | Gemini API key |
| `VITE_API_BASE_URL` | Strapi origin (the client calls `{VITE_API_BASE_URL}/api/`) |
| `VITE_STRAPI_API_KEY` | Bearer token sent to Strapi |
| `VITE_BASE_URL` | Public site origin used when sharing a resume view link |

## Author

**Moaz Munawar**

- Portfolio: [moazmalik.com](https://moazmalik.com)
- GitHub: [@Moaz007Malik](https://github.com/Moaz007Malik)
- LinkedIn: [linkedin.com/in/moaz-munawar](https://www.linkedin.com/in/moaz-munawar/)
