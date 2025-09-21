# CraftConnect

AI-powered digital marketplace assistant for local artisans. Built with Next.js, Tailwind CSS, MongoDB (Mongoose), JWT auth, and OpenAI stubs.

## Tech Stack
- Frontend: Next.js (App Router) + React + Tailwind CSS
- Backend: Next.js API routes (Node.js/Express-like)
- Database: MongoDB via Mongoose
- Auth: JWT (access token stored in localStorage for simplicity)
- AI: OpenAI API (optional) with safe fallbacks

## Getting Started

### 1) Prerequisites
- Node.js 18+
- A MongoDB connection string (MongoDB Atlas or local)

### 2) Clone and install
```bash
npm install
```

### 3) Configure environment
Copy `.env.example` to `.env.local` and fill values:
```
MONGODB_URI=mongodb+srv://...
JWT_SECRET=some-long-random-secret
OPENAI_API_KEY=sk-... # optional
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### 4) Run the dev server
```bash
npm run dev
```
Visit http://localhost:3000

## App Structure
- `src/app/` pages
  - `/` Landing page
  - `/login`, `/signup` Auth pages
  - `/artisan` Artisan dashboard (create products, AI description/pricing)
  - `/customer` Customer dashboard (search & browse)
  - `/marketplace` Public marketplace feed
  - `/stories` Storytelling section (static placeholder)
- `src/app/api/` API routes
  - `auth/signup`, `auth/login`
  - `products` (GET with filters, POST to create)
  - `ai/describe`, `ai/price` (OpenAI-backed with fallbacks)
- `src/models/` Mongoose models (`User`, `Product`)
- `src/lib/` DB and auth utilities

## Notes on Auth
- On successful login/signup, a JWT is returned and stored in `localStorage` as `cc_token` by the client pages.
- API endpoints that require auth expect `Authorization: Bearer <token>` header.
- For production, consider HTTP-only secure cookies and CSRF protection.

## AI Integration
- If `OPENAI_API_KEY` is set, the app will use OpenAI for description and pricing suggestions.
- If not set or an error occurs, the endpoints return heuristic fallbacks so development still works.

## Next Steps
- Add file uploads for product photos (e.g., Next.js + S3 or Cloudinary)
- Replace localStorage token with secure cookies
- Build analytics (views/sales) and follow system
- Improve search facets and recommendation engine
- Add multi-language UI and i18n

## Scripts
- `npm run dev` - start dev server
- `npm run build` - production build
- `npm start` - start production server
- `npm run lint` - lint code
