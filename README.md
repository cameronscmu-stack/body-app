# Body App

A modern body metrics and health tracking web application built with **Next.js 15**, **TypeScript**, **Tailwind CSS**, and **Supabase**.

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Next.js 15](https://nextjs.org) (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS |
| Database & Auth | [Supabase](https://supabase.com) |
| Deployment | Vercel (recommended) |

## 📁 Project Structure

```
src/
├── app/              # Next.js App Router pages & layouts
├── components/
│   ├── ui/           # Reusable UI primitives
│   └── layout/       # Page-level layout components
├── hooks/            # Custom React hooks
├── lib/
│   └── supabase/     # Supabase client (browser + server)
├── types/            # TypeScript type definitions
└── utils/            # Shared utility functions
```

## 🛠️ Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/cameronscmu-stack/body-app.git
cd body-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Copy the example env file and fill in your Supabase credentials:

```bash
cp .env.local.example .env.local
```

Then edit `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

> You can find these in your [Supabase dashboard](https://app.supabase.com) under **Project Settings → API**.

### 4. Run the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## 🔐 Supabase Setup

1. Create a new project at [supabase.com](https://supabase.com)
2. Copy the Project URL and anon key into `.env.local`
3. Run any database migrations from `supabase/migrations/` (coming soon)

## 📜 Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |

## 📄 License

MIT
