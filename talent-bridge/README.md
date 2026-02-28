# 🏛️ Talent Bridge

> A job portal that brings listings into one clean, filterable dashboard.

---

## Quick Start

```bash
npm install
npm run dev
```

App runs at `http://localhost:5173`

---

## Tech Stack

- **React 19** + **TypeScript**
- **Vite** (build tool)
- **React Router v6** (routing)
- **pdfjs-dist** + **mammoth** (resume parsing)
- **localStorage** (persistence)

---





Set your backend URL in `.env`:
```env
VITE_API_BASE_URL=https://your-api.com/api
```

> Note: Filtering jobs uses **no API** — it runs locally against cached data.

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server |
| `npm run build` | Production build |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |
