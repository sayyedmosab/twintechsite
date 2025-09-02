# AI Twin Tech - Active Website

This is the separated active website project for AI Twin Tech, extracted from the monorepo.

## What's Included

This project contains only the active, functional parts of the website:

### Core Features
- **Homepage** with Rubik's cube animation
- **About Page** (Josoor Vision)
- **Roadmap** with development phases
- **The Deep Forum** with chapters and episodes
- **Authentication** (Login/Register)
- **Architect Lessons**
- **3D Animation Page**

### Technology Stack
- React 19.1.1 + TypeScript
- Vite 6.3.5
- Tailwind CSS
- Supabase (Database & Auth)
- React Router DOM
- Lucide React icons

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set up environment variables:
   Create a `.env` file with:
   ```
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   VITE_GOOGLE_AI_API_KEY=your_google_ai_api_key
   ```

3. Start development server:
   ```bash
   npm run dev
   ```

## Project Structure

```
active-website/
├── src/
│   ├── components/     # Reusable UI components
│   ├── pages/         # Page components
│   ├── context/       # React context providers
│   ├── services/      # API and external service integrations
│   ├── utils/         # Utility functions
│   ├── assets/        # Static assets
│   ├── types.ts       # TypeScript type definitions
│   ├── App.tsx        # Main app component
│   ├── main.tsx       # App entry point
│   └── index.tsx      # React root render
├── public/            # Public assets (if any)
├── package.json       # Dependencies and scripts
├── vite.config.ts     # Vite configuration
├── tailwind.config.js # Tailwind CSS configuration
└── README.md          # This file
```

## Routes

- `/` - Homepage
- `/about` - About/Josoor Vision
- `/roadmap` - Development Roadmap
- `/forum` - The Deep Forum
- `/login` - User Login
- `/register` - User Registration
- `/architect` - Architect Lessons
- `/3danimation` - 3D Animation Demo

## Notes

This is a clean extraction of only the active website functionality. All test files, experimental features, and monorepo-specific configurations have been excluded.
