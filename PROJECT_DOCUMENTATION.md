# IEEE-IICT Project Documentation

Comprehensive technical documentation and architectural reference for the **IEEE Student Branch at IICT, MGM University** web application (`IEEE Connect`).

---

## 1. Executive Summary

**IEEE Connect** is a full-stack web application designed for the IEEE Student Branch at IICT (Institute of Information and Communication Technology), MGM University. The platform serves as a hub for student engagement, event registrations, team directory showcases, photo galleries, member recruitment, and admin-assisted content creation using AI.

---

## 2. Technology Stack

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Framework** | Next.js 15.3.3 (App Router) | React server/client architecture with Turbopack support |
| **Language** | TypeScript 5 | Type-safe front-end and back-end integration |
| **Styling** | Tailwind CSS 3.4 + `tailwindcss-animate` | Custom design system using IEEE Blue (`#1f5582`) and MGM accents |
| **UI Components** | Radix UI primitives / Shadcn UI | Accessible dialogs, accordions, carousels, tabs, drop-downs, toasts |
| **Icons & Media** | Lucide React, Embla Carousel | Modern iconography and interactive image carousels |
| **Authentication** | Firebase Authentication (Client + Admin SDK) | Email/Password & Google Sign-In with 5-day HttpOnly session cookies |
| **Database** | Cloud Firestore | Real-time collections for events, team members, gallery, contact messages |
| **AI Integration** | Google Genkit 1.20 + Gemini 2.5 Flash | AI-assisted content suggestions for event titles and bios |
| **Form Validation** | Zod + React Hook Form | Schema validation for contact messages, auth, and admin actions |

---

## 3. Directory Architecture

```
IEEE-IICT/
├── docs/
│   ├── backend.json               # Backend entity schemas and relations
│   └── blueprint.md               # Core feature specs and branding guidelines
├── firestore.rules                # Firestore security policies
├── apphosting.yaml                # Firebase App Hosting deployment config
├── next.config.ts                 # Next.js image domain configuration
├── tailwind.config.ts             # Custom palette (#1f5582) and keyframe animations
├── package.json                   # Dependencies and npm scripts
└── src/
    ├── ai/                        # Genkit AI Flows & Configuration
    │   ├── dev.ts                 # Local Genkit development server runner
    │   ├── genkit.ts              # Genkit instance configured with Gemini 2.5 Flash
    │   └── flows/
    │       └── admin-assisted-content-creation.ts # AI flow for title/description suggestions
    ├── app/                       # Next.js App Router Routes & Actions
    │   ├── layout.tsx             # Root layout wrapping Firebase & Toaster context
    │   ├── page.tsx               # Main SPA Landing Page with smooth scrolling sections
    │   ├── globals.css            # Custom CSS animations & Tailwind utilities
    │   ├── admin/                 # Admin Dashboard & Forms
    │   │   ├── page.tsx           # Protected Admin route
    │   │   ├── actions.ts         # Server actions to insert Firestore events/team members
    │   │   ├── admin-form.tsx     # Form component for event and team creation
    │   │   └── admin-content-form.tsx # Form component with Genkit AI integration
    │   ├── api/
    │   │   └── auth/
    │   │       ├── login/route.ts  # Session cookie creation API
    │   │       └── logout/route.ts # Session cookie clearance API
    │   ├── contact/
    │   │   ├── actions.ts         # Contact form submission Server Action
    │   │   └── contact-form.tsx   # Interactive contact form component
    │   ├── join/
    │   │   └── page.tsx           # Member recruitment page & Google Form CTA
    │   └── login/
    │       └── page.tsx           # Login page (Firebase Auth / Google Auth)
    ├── components/                # React UI Components
    │   ├── logo.tsx               # IEEE IICT Brand SVG Logo
    │   ├── FirebaseErrorListener.tsx # Global Firestore permission error handler
    │   ├── layout/
    │   │   ├── header.tsx         # Responsive navbar with section tracking & auth state
    │   │   └── footer.tsx         # Page footer with quick links and social icons
    │   ├── sections/
    │   │   ├── about-section.tsx  # Mission, history, faculty guidance, stats
    │   │   ├── admin-section.tsx  # Admin access entry point section
    │   │   ├── contact-section.tsx# Contact form & location information
    │   │   ├── events-section.tsx # Upcoming/Past events with category badges & links
    │   │   ├── gallery-section.tsx# Event image carousels
    │   │   └── team-section.tsx   # Leadership, Core Committee, & Heads grid
    │   └── ui/                    # 35+ Shadcn UI primitives (accordion, button, etc.)
    ├── firebase/                  # Firebase SDK Integration & Hooks
    │   ├── config.ts              # Firebase web client config keys
    │   ├── client-provider.tsx    # Client-side Firebase instance manager
    │   ├── provider.tsx           # React Context for Auth & Firestore hooks
    │   ├── admin.ts               # Server-side Firebase Admin SDK initialization
    │   ├── error-emitter.ts       # Global error pub/sub event bus
    │   ├── errors.ts              # Custom Firestore Permission Error definitions
    │   ├── auth/
    │   │   └── use-user.tsx       # Auth state observer hook
    │   └── firestore/
    │       ├── use-collection.tsx # Real-time collection listener hook
    │       └── use-doc.tsx        # Real-time document listener hook
    └── lib/                       # Helpers & Fallback Data
        ├── mock-data.ts           # Fallback datasets for Events, Team, Gallery
        ├── placeholder-images.ts  # Static image registry
        ├── types.ts               # TypeScript data models (`Event`, `TeamMember`, `GalleryAlbum`)
        └── utils.ts               # Tailwind class merge helper `cn()`
```

---

## 4. Key Functional Modules

### 4.1 Single-Page Landing Experience (`src/app/page.tsx`)
- Smooth scroll navigation connected to header anchors (`/#home`, `/#about`, `/#events`, `/#gallery`, `/#team`, `/#contact`).
- Scroll-triggered animations via `IntersectionObserver` in `AnimatedSection`.
- Dynamic hero banner with IEEE Student Branch call-to-action.

### 4.2 Events Management (`src/components/sections/events-section.tsx`)
- Tabbed interface separating **Upcoming Events** and **Past Events**.
- Displays event details, categories (Workshop, Seminar, Competition, Webinar, Recruitment), formatted dates, and direct registration links.
- Falls back to `mockEvents` when Firestore collections are empty or loading.

### 4.3 Team Directory (`src/components/sections/team-section.tsx`)
- Categorized team view: **Leadership**, **Core Committee**, and **Department Heads**.
- Interactive member cards featuring photo, role, bio on hover, and LinkedIn profile link.

### 4.4 Gallery Carousel (`src/components/sections/gallery-section.tsx`)
- Album carousel powered by `embla-carousel-react` and `embla-carousel-autoplay`.
- Displays photos with hover captions and category badges.

### 4.5 AI Content Generation (`src/ai/flows/admin-assisted-content-creation.ts`)
- Powered by Google Genkit and Gemini 2.5 Flash model.
- Admins can input raw topic details to generate tailored titles and descriptions adhering to IEEE's professional tone and brand style.
- Admins maintain full control to review and edit AI outputs before saving to Firestore.

### 4.6 Firebase Authentication & Session Cookies
- Supports Email/Password authentication and Google Provider login.
- Next.js API route `/api/auth/login` uses Firebase Admin SDK (`auth.createSessionCookie`) to set an `HttpOnly` `__session` cookie valid for 5 days.
- `/api/auth/logout` clears the session cookie and updates client context.

### 4.7 Contact Form & Server Actions (`src/app/contact/actions.ts`)
- Zod schema validation for name, email, subject, and message length.
- Directly posts validated messages to Firestore `/contact_messages` with a server timestamp.

---

## 5. Data Models & Database Schemas

### 5.1 Event Object Schema
```typescript
type Event = {
  id: string;
  title: string;
  date: string; // ISO date string or 'TBD'
  category: 'Workshop' | 'Seminar' | 'Competition' | 'Webinar' | 'Recruitment';
  description: string;
  imageUrl: string;
  imageHint: string;
  status: 'upcoming' | 'past';
  registrationLink?: string;
};
```

### 5.2 Team Member Schema
```typescript
type TeamMember = {
  id: string;
  name: string;
  role: string;
  bio: string;
  imageUrl: string;
  imageHint: string;
  linkedin: string;
};
```

### 5.3 Gallery Album Schema
```typescript
type GalleryAlbum = {
  id: string;
  title: string;
  category: string;
  description: string;
  imageUrl: string;
  imageHint: string;
  imageCount: number;
};
```

---

## 6. Security & Authorization Rules (`firestore.rules`)

| Collection Path | Read Access | Write Access (Create/Update/Delete) |
| :--- | :--- | :--- |
| `/events/{eventId}` | **Public** (`allow get, list: if true`) | **Authenticated Users** (`request.auth != null`) |
| `/gallery_albums/{albumId}` | **Public** (`allow get, list: if true`) | **Authenticated Users** (`request.auth != null`) |
| `/team_members/{memberId}` | **Public** (`allow get, list: if true`) | **Authenticated Users** (`request.auth != null`) |
| `/contact_messages/{messageId}` | **Public** (`allow get, list: if true`) | **Authenticated Users** (`request.auth != null`) |

---

## 7. Development & Deployment Scripts

### Environment Variables
Configure the following in `.env.local`:
```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
FIREBASE_SERVICE_ACCOUNT_KEY={"type":"service_account",...}
GEMINI_API_KEY=your_gemini_api_key
```

### Available NPM Scripts
- `npm run dev`: Runs Next.js development server with Turbopack on port `9002`.
- `npm run build`: Compiles production Next.js build.
- `npm run start`: Starts Next.js production server.
- `npm run genkit:dev`: Launches Genkit developer UI (`genkit start -- tsx src/ai/dev.ts`).
- `npm run genkit:watch`: Runs Genkit developer UI in watch mode.
- `npm run lint`: Runs ESLint check.
- `npm run typecheck`: Validates TypeScript build without emitting outputs.
