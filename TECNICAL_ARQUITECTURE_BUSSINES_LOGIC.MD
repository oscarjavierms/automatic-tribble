# Tu Academia Online - Technical Architecture Documentation

## 🎯 Project Overview

**Project:** Tu Academia Online - Yoga & Wellness Streaming Platform  
**Model:** MasterClass-style subscription platform for Spanish-speaking market  
**Timeline:** 3 weeks (MVP)  

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                        │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                     │
│    │   Desktop    │    │   Mobile     │    │   Tablet     │                     │
│    │   Browser    │    │   Browser    │    │   Browser    │                     │
│    └──────┬───────┘    └──────┬───────┘    └──────┬───────┘                     │
│           │                   │                   │                              │
│           └───────────────────┼───────────────────┘                              │
│                               │                                                  │
│                               ▼                                                  │
│                    ┌─────────────────────┐                                       │
│                    │    Next.js App      │                                       │
│                    │   (Frontend + API)  │                                       │
│                    │                     │                                       │
│                    │  • Pages/Routes     │                                       │
│                    │  • Components       │                                       │
│                    │  • API Routes       │                                       │
│                    │  • SSR/SSG          │                                       │
│                    └──────────┬──────────┘                                       │
│                               │                                                  │
└───────────────────────────────┼──────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              API LAYER                                           │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│    ┌─────────────────────────────────────────────────────────────────────┐      │
│    │                     Next.js API Routes                               │      │
│    ├─────────────────────────────────────────────────────────────────────┤      │
│    │                                                                      │      │
│    │  /api/auth/*          Authentication endpoints                       │      │
│    │  /api/programs/*      Course/Program CRUD                           │      │
│    │  /api/instructors/*   Instructor management                         │      │
│    │  /api/user/*          User profile & progress                       │      │
│    │  /api/subscription/*  Payment & subscription                        │      │
│    │  /api/webhooks/*      Payment provider callbacks                    │      │
│    │  /api/admin/*         Admin operations (Phase 2)                    │      │
│    │                                                                      │      │
│    └─────────────────────────────────────────────────────────────────────┘      │
│                                                                                  │
└───────────────────────────────┬──────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           SERVICE LAYER                                          │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│    ┌────────────────┐   ┌────────────────┐   ┌────────────────┐                 │
│    │   Supabase     │   │     Vimeo      │   │    Payment     │                 │
│    │   Backend      │   │   Streaming    │   │   Providers    │                 │
│    ├────────────────┤   ├────────────────┤   ├────────────────┤                 │
│    │                │   │                │   │                │                 │
│    │ • Auth         │   │ • Video Host   │   │ • Wompi        │                 │
│    │ • Database     │   │ • HLS Stream   │   │ • Mercado Pago │                 │
│    │ • Storage      │   │ • Analytics    │   │ • Stripe       │                 │
│    │ • Realtime     │   │ • Privacy      │   │   (optional)   │                 │
│    │                │   │                │   │                │                 │
│    └───────┬────────┘   └───────┬────────┘   └───────┬────────┘                 │
│            │                    │                    │                           │
│            └────────────────────┼────────────────────┘                           │
│                                 │                                                │
└─────────────────────────────────┼────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                            DATA LAYER                                            │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│                    ┌─────────────────────────────┐                               │
│                    │   Supabase PostgreSQL       │                               │
│                    ├─────────────────────────────┤                               │
│                    │                             │                               │
│                    │  ┌─────────┐ ┌───────────┐  │                               │
│                    │  │  users  │ │instructors│  │                               │
│                    │  └────┬────┘ └─────┬─────┘  │                               │
│                    │       │            │        │                               │
│                    │       ▼            ▼        │                               │
│                    │  ┌─────────────────────┐    │                               │
│                    │  │      programs       │    │                               │
│                    │  └──────────┬──────────┘    │                               │
│                    │             │               │                               │
│                    │             ▼               │                               │
│                    │  ┌─────────────────────┐    │                               │
│                    │  │      classes        │    │                               │
│                    │  └─────────────────────┘    │                               │
│                    │                             │                               │
│                    │  ┌─────────┐ ┌───────────┐  │                               │
│                    │  │favorites│ │user_progress│ │                               │
│                    │  └─────────┘ └───────────┘  │                               │
│                    │                             │                               │
│                    │  ┌─────────┐ ┌───────────┐  │                               │
│                    │  │payments │ │subscriptions│ │                               │
│                    │  └─────────┘ └───────────┘  │                               │
│                    │                             │                               │
│                    │  ┌─────────────────────┐    │                               │
│                    │  │      waitlist       │    │                               │
│                    │  └─────────────────────┘    │                               │
│                    │                             │                               │
│                    └─────────────────────────────┘                               │
│                                                                                  │
└──────────────────────────────────────────────────────────────────────────────────┘
```

---

## 📂 Project Structure

```
tu-academia-online/
│
├── 📁 app/                          # Next.js App Router
│   ├── 📁 (public)/                 # Public routes (no auth)
│   │   ├── 📄 page.tsx              # Landing page
│   │   ├── 📁 yoga/
│   │   │   └── 📄 page.tsx          # Yoga catalog
│   │   ├── 📁 fitness/
│   │   │   └── 📄 page.tsx          # Fitness catalog
│   │   ├── 📁 respiracion/
│   │   │   └── 📄 page.tsx          # Breathing catalog
│   │   ├── 📁 programa/[id]/
│   │   │   └── 📄 page.tsx          # Program detail (preview)
│   │   └── 📁 instructores/
│   │       └── 📄 page.tsx          # Instructors page
│   │
│   ├── 📁 (auth)/                   # Auth routes
│   │   ├── 📁 login/
│   │   │   └── 📄 page.tsx
│   │   ├── 📁 registro/
│   │   │   └── 📄 page.tsx
│   │   └── 📁 recuperar/
│   │       └── 📄 page.tsx
│   │
│   ├── 📁 (dashboard)/              # Protected routes
│   │   ├── 📁 mi-cuenta/
│   │   │   └── 📄 page.tsx          # User dashboard
│   │   ├── 📁 ver/[programId]/
│   │   │   └── 📁 clase/[classId]/
│   │   │       └── 📄 page.tsx      # Video player page
│   │   ├── 📁 favoritos/
│   │   │   └── 📄 page.tsx
│   │   └── 📁 suscripcion/
│   │       └── 📄 page.tsx          # Manage subscription
│   │
│   ├── 📁 api/                      # API Routes
│   │   ├── 📁 auth/
│   │   │   ├── 📄 signup/route.ts
│   │   │   ├── 📄 login/route.ts
│   │   │   ├── 📄 logout/route.ts
│   │   │   └── 📄 forgot-password/route.ts
│   │   │
│   │   ├── 📁 programs/
│   │   │   ├── 📄 route.ts          # GET all programs
│   │   │   └── 📁 [id]/
│   │   │       ├── 📄 route.ts      # GET program detail
│   │   │       └── 📁 classes/
│   │   │           └── 📄 route.ts  # GET program classes
│   │   │
│   │   ├── 📁 instructors/
│   │   │   ├── 📄 route.ts
│   │   │   └── 📁 [id]/
│   │   │       └── 📄 route.ts
│   │   │
│   │   ├── 📁 user/
│   │   │   ├── 📄 profile/route.ts
│   │   │   ├── 📄 progress/route.ts
│   │   │   ├── 📄 favorites/route.ts
│   │   │   └── 📄 continue-watching/route.ts
│   │   │
│   │   ├── 📁 subscription/
│   │   │   ├── 📄 create-checkout/route.ts
│   │   │   ├── 📄 status/route.ts
│   │   │   └── 📄 cancel/route.ts
│   │   │
│   │   ├── 📁 webhooks/
│   │   │   ├── 📄 wompi/route.ts
│   │   │   └── 📄 mercado-pago/route.ts
│   │   │
│   │   └── 📁 waitlist/
│   │       └── 📄 route.ts
│   │
│   ├── 📄 layout.tsx
│   ├── 📄 loading.tsx
│   └── 📄 error.tsx
│
├── 📁 components/
│   ├── 📁 ui/                       # Base UI components
│   │   ├── 📄 Button.tsx
│   │   ├── 📄 Card.tsx
│   │   ├── 📄 Modal.tsx
│   │   ├── 📄 Accordion.tsx
│   │   ├── 📄 Input.tsx
│   │   └── 📄 Badge.tsx
│   │
│   ├── 📁 layout/
│   │   ├── 📄 Header.tsx
│   │   ├── 📄 Footer.tsx
│   │   ├── 📄 Navigation.tsx
│   │   └── 📄 Sidebar.tsx
│   │
│   ├── 📁 landing/
│   │   ├── 📄 HeroSection.tsx
│   │   ├── 📄 CategoryNav.tsx
│   │   ├── 📄 ProgramCarousel.tsx
│   │   ├── 📄 InstructorGrid.tsx
│   │   └── 📄 FAQAccordion.tsx
│   │
│   ├── 📁 programs/
│   │   ├── 📄 ProgramCard.tsx
│   │   ├── 📄 ProgramGrid.tsx
│   │   ├── 📄 ProgramFilters.tsx
│   │   └── 📄 ClassList.tsx
│   │
│   ├── 📁 video/
│   │   ├── 📄 VimeoPlayer.tsx
│   │   ├── 📄 VideoMetadata.tsx
│   │   └── 📄 ProgressTracker.tsx
│   │
│   ├── 📁 auth/
│   │   ├── 📄 LoginForm.tsx
│   │   ├── 📄 RegisterForm.tsx
│   │   └── 📄 AuthGuard.tsx
│   │
│   ├── 📁 dashboard/
│   │   ├── 📄 MembershipCard.tsx
│   │   ├── 📄 ProgressOverview.tsx
│   │   ├── 📄 ContinueWatching.tsx
│   │   └── 📄 FavoritesList.tsx
│   │
│   └── 📁 modals/
│       ├── 📄 ComingSoonModal.tsx
│       ├── 📄 PaywallModal.tsx
│       └── 📄 SubscribeModal.tsx
│
├── 📁 lib/
│   ├── 📄 supabase.ts               # Supabase client
│   ├── 📄 vimeo.ts                  # Vimeo integration
│   ├── 📄 wompi.ts                  # Wompi payment
│   ├── 📄 mercadopago.ts            # Mercado Pago
│   └── 📄 utils.ts                  # Helper functions
│
├── 📁 hooks/
│   ├── 📄 useAuth.ts
│   ├── 📄 usePrograms.ts
│   ├── 📄 useProgress.ts
│   ├── 📄 useSubscription.ts
│   └── 📄 useFavorites.ts
│
├── 📁 types/
│   ├── 📄 database.ts               # Supabase types
│   ├── 📄 api.ts                    # API response types
│   └── 📄 index.ts
│
├── 📁 styles/
│   ├── 📄 globals.css
│   └── 📄 variables.css
│
├── 📁 public/
│   ├── 📁 images/
│   ├── 📁 icons/
│   └── 📄 favicon.ico
│
├── 📄 .env.local                    # Environment variables
├── 📄 next.config.js
├── 📄 tailwind.config.js
├── 📄 tsconfig.json
└── 📄 package.json
```

---

## 🔄 User Flow Diagrams

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION FLOW                           │
└─────────────────────────────────────────────────────────────────┘

                         ┌─────────────┐
                         │   Landing   │
                         │    Page     │
                         └──────┬──────┘
                                │
                    ┌───────────┴───────────┐
                    │                       │
                    ▼                       ▼
           ┌─────────────┐         ┌─────────────┐
           │   Sign Up   │         │    Login    │
           │    Page     │         │    Page     │
           └──────┬──────┘         └──────┬──────┘
                  │                       │
                  ▼                       ▼
         ┌────────────────┐      ┌────────────────┐
         │ Supabase Auth  │      │ Supabase Auth  │
         │   signUp()     │      │   signIn()     │
         └───────┬────────┘      └───────┬────────┘
                 │                       │
                 └───────────┬───────────┘
                             │
                             ▼
                    ┌────────────────┐
                    │  Create/Get    │
                    │  User Record   │
                    │  in users DB   │
                    └───────┬────────┘
                            │
                            ▼
                   ┌─────────────────┐
                   │  Set Session    │
                   │  Cookie/Token   │
                   └────────┬────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
     ┌─────────────────┐        ┌─────────────────┐
     │  Has Active     │   NO   │  Subscription   │
     │  Subscription?  │───────▶│     Page        │
     └────────┬────────┘        └─────────────────┘
              │ YES
              ▼
     ┌─────────────────┐
     │    Dashboard    │
     │   (Mi Cuenta)   │
     └─────────────────┘
```

### Video Playback & Progress Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                  VIDEO PLAYBACK FLOW                             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────┐
│  User Clicks │
│   on Class   │
└──────┬──────┘
       │
       ▼
┌─────────────────┐     NO     ┌─────────────────┐
│  Is User        │───────────▶│  Show Paywall   │
│  Subscribed?    │            │  Modal          │
└───────┬─────────┘            └────────┬────────┘
        │ YES                           │
        │                               ▼
        │                      ┌─────────────────┐
        │                      │  Redirect to    │
        │                      │  Subscription   │
        │                      │  Checkout       │
        │                      └─────────────────┘
        ▼
┌─────────────────┐
│  Fetch Class    │
│  Details + Vimeo│
│  Video ID       │
└───────┬─────────┘
        │
        ▼
┌─────────────────┐
│  Load Vimeo     │
│  Player Embed   │
└───────┬─────────┘
        │
        ▼
┌─────────────────┐
│  Check Previous │
│  Progress       │
│  (user_progress)│
└───────┬─────────┘
        │
        ├──────────────────────────────┐
        │ Has Previous Progress        │ No Previous Progress
        ▼                              ▼
┌─────────────────┐            ┌─────────────────┐
│  Resume from    │            │  Start from     │
│  Last Position  │            │  Beginning      │
└───────┬─────────┘            └───────┬─────────┘
        │                              │
        └──────────────┬───────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   User Watches  │
              │     Video       │
              └───────┬─────────┘
                      │
         ┌────────────┴────────────┐
         │  Every 30 seconds OR    │
         │  on pause/exit          │
         ▼                         │
┌─────────────────┐               │
│  POST /api/     │               │
│  user/progress  │               │
│                 │               │
│  Save:          │               │
│  • watch_time   │               │
│  • position     │               │
│  • completed?   │               │
└───────┬─────────┘               │
        │                         │
        └─────────────────────────┘
                      │
                      ▼
          ┌──────────────────────┐
          │  Video Completed?    │
          │  (>90% watched)      │
          └──────────┬───────────┘
                     │
          ┌──────────┴──────────┐
          │ YES                 │ NO
          ▼                     ▼
  ┌─────────────────┐   ┌─────────────────┐
  │ Mark class as   │   │ Save progress   │
  │ completed=true  │   │ for resume      │
  │                 │   │ later           │
  │ Update UI       │   └─────────────────┘
  │ checkbox ✓      │
  └─────────────────┘
```

### Subscription & Payment Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                   SUBSCRIPTION FLOW                              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────┐
│  User Clicks    │
│  "Subscribe"    │
└───────┬─────────┘
        │
        ▼
┌─────────────────┐
│  Select Plan    │
│                 │
│  □ Monthly $X   │
│  □ Annual $Y    │
└───────┬─────────┘
        │
        ▼
┌─────────────────┐
│  Select Payment │
│  Method         │
│                 │
│  ○ Wompi        │ (Colombia)
│  ○ Mercado Pago │ (LATAM)
│  ○ Stripe       │ (Optional)
└───────┬─────────┘
        │
        ▼
┌─────────────────────────────────┐
│  POST /api/subscription/        │
│       create-checkout           │
│                                 │
│  Input: { planId, paymentMethod }│
│  Output: { checkoutUrl }        │
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Redirect to Payment Provider   │
│  (Wompi / Mercado Pago hosted)  │
└───────────────┬─────────────────┘
                │
       ┌────────┴────────┐
       │                 │
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│  Payment    │   │  Payment    │
│  SUCCESS    │   │  FAILED     │
└──────┬──────┘   └──────┬──────┘
       │                 │
       │                 ▼
       │         ┌─────────────────┐
       │         │  Show Error     │
       │         │  Retry Option   │
       │         └─────────────────┘
       ▼
┌─────────────────────────────────┐
│  Webhook Received               │
│  POST /api/webhooks/wompi       │
│  OR                             │
│  POST /api/webhooks/mercado-pago│
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Verify Webhook Signature       │
│  (Security check)               │
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Update Database                │
│                                 │
│  1. Create/Update subscription  │
│     - status: 'active'          │
│     - plan: 'monthly'/'annual'  │
│     - period_end: calculated    │
│                                 │
│  2. Create payment record       │
│     - amount, currency          │
│     - transaction_id            │
│     - status: 'completed'       │
└───────────────┬─────────────────┘
                │
                ▼
┌─────────────────────────────────┐
│  Redirect User to Dashboard     │
│  Show: "¡Bienvenido!"           │
│  Full access enabled            │
└─────────────────────────────────┘
```

---

## 🗄️ Database Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         DATABASE SCHEMA (ERD)                                    │
└─────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐         ┌──────────────────┐
│      users       │         │   instructors    │
├──────────────────┤         ├──────────────────┤
│ id (PK)          │         │ id (PK)          │
│ email            │         │ name             │
│ auth_id          │         │ bio              │
│ name             │         │ photo_url        │
│ avatar_url       │         │ specialties[]    │
│ created_at       │         │ class_count      │
│ updated_at       │         │ total_minutes    │
└────────┬─────────┘         │ created_at       │
         │                   └────────┬─────────┘
         │                            │
         │                            │
         │    ┌───────────────────────┘
         │    │
         │    │         ┌──────────────────┐
         │    │         │     programs     │
         │    │         ├──────────────────┤
         │    └────────▶│ id (PK)          │
         │              │ title            │
         │              │ description      │
         │              │ category         │
         │              │ level            │
         │              │ instructor_id(FK)│◀─────┐
         │              │ thumbnail_url    │      │
         │              │ total_duration   │      │
         │              │ class_count      │      │
         │              │ created_at       │      │
         │              └────────┬─────────┘      │
         │                       │                │
         │                       │ 1:N            │
         │                       │                │
         │              ┌────────▼─────────┐      │
         │              │     classes      │      │
         │              ├──────────────────┤      │
         │              │ id (PK)          │      │
         │              │ program_id (FK)  │      │
         │              │ title            │      │
         │              │ description      │      │
         │              │ day_number       │      │
         │              │ sequence         │      │
         │              │ duration_minutes │      │
         │              │ level            │      │
         │              │ intensity        │      │
         │              │ vimeo_video_id   │      │
         │              │ instructor_id(FK)│──────┘
         │              │ created_at       │
         │              └──────────────────┘
         │
         │
         │    ┌──────────────────┐
         │    │  subscriptions   │
         │    ├──────────────────┤
         ├───▶│ id (PK)          │
         │    │ user_id (FK)     │
         │    │ plan             │
         │    │ status           │
         │    │ stripe_customer  │
         │    │ stripe_sub_id    │
         │    │ period_start     │
         │    │ period_end       │
         │    │ payment_method   │
         │    │ last_payment     │
         │    │ created_at       │
         │    │ updated_at       │
         │    └────────┬─────────┘
         │             │
         │             │ 1:N
         │             │
         │    ┌────────▼─────────┐
         │    │     payments     │
         │    ├──────────────────┤
         │    │ id (PK)          │
         │    │ user_id (FK)     │
         │    │ subscription_id  │
         │    │ amount           │
         │    │ currency         │
         │    │ payment_method   │
         │    │ status           │
         │    │ transaction_id   │
         │    │ created_at       │
         │    └──────────────────┘
         │
         │    ┌──────────────────┐
         │    │  user_progress   │
         │    ├──────────────────┤
         ├───▶│ id (PK)          │
         │    │ user_id (FK)     │
         │    │ program_id (FK)  │◀─── programs
         │    │ class_id (FK)    │◀─── classes
         │    │ watched_at       │
         │    │ watch_time_mins  │
         │    │ completed        │
         │    │ completed_at     │
         │    └──────────────────┘
         │
         │    ┌──────────────────┐
         │    │    favorites     │
         │    ├──────────────────┤
         └───▶│ id (PK)          │
              │ user_id (FK)     │
              │ program_id (FK)  │◀─── programs
              │ created_at       │
              │ UNIQUE(user,prog)│
              └──────────────────┘


┌──────────────────┐
│     waitlist     │
├──────────────────┤
│ id (PK)          │
│ email            │
│ feature          │
│ created_at       │
│ notified_at      │
└──────────────────┘
```

---

## 🔌 API Endpoints Reference

### Authentication

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/signup` | Register new user | No |
| POST | `/api/auth/login` | Login user | No |
| POST | `/api/auth/logout` | Logout user | Yes |
| POST | `/api/auth/forgot-password` | Request password reset | No |

### Programs & Classes

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/programs` | List all programs | No |
| GET | `/api/programs?category=yoga` | Filter by category | No |
| GET | `/api/programs/:id` | Get program details | No |
| GET | `/api/programs/:id/classes` | Get program classes | Yes* |
| GET | `/api/programs/:id/class/:classId` | Get class with video | Yes |

*Preview available without auth, full content requires subscription

### Instructors

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/instructors` | List all instructors | No |
| GET | `/api/instructors/:id` | Get instructor details | No |

### User (Authenticated)

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/user/profile` | Get user profile | Yes |
| PUT | `/api/user/profile` | Update user profile | Yes |
| GET | `/api/user/subscriptions` | Get subscription status | Yes |
| GET | `/api/user/progress` | Get watch progress | Yes |
| POST | `/api/user/progress` | Update watch progress | Yes |
| GET | `/api/user/favorites` | Get favorites | Yes |
| POST | `/api/user/favorites` | Add to favorites | Yes |
| DELETE | `/api/user/favorites/:programId` | Remove favorite | Yes |
| GET | `/api/user/continue-watching` | Get continue list | Yes |

### Subscription & Payments

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/subscription/create-checkout` | Create payment session | Yes |
| GET | `/api/subscription/status` | Check subscription | Yes |
| POST | `/api/subscription/cancel` | Cancel subscription | Yes |
| POST | `/api/webhooks/wompi` | Wompi webhook | No* |
| POST | `/api/webhooks/mercado-pago` | MP webhook | No* |

*Verified by webhook signature

### Waitlist

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/waitlist` | Join waitlist | No |

---

## 🔐 Environment Variables

```bash
# .env.local

# ===================
# SUPABASE
# ===================
NEXT_PUBLIC_SUPABASE_URL=https://xxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# ===================
# VIMEO
# ===================
VIMEO_ACCESS_TOKEN=xxxxxxxxxxxxx
VIMEO_CLIENT_ID=xxxxxxxxxxxxx
VIMEO_CLIENT_SECRET=xxxxxxxxxxxxx

# ===================
# PAYMENT - WOMPI (Colombia)
# ===================
WOMPI_PUBLIC_KEY=pub_test_xxxxx
WOMPI_PRIVATE_KEY=prv_test_xxxxx
WOMPI_INTEGRITY_KEY=test_integrity_xxxxx
WOMPI_WEBHOOK_SECRET=xxxxx

# ===================
# PAYMENT - MERCADO PAGO (LATAM)
# ===================
MERCADOPAGO_PUBLIC_KEY=TEST-xxxxx
MERCADOPAGO_ACCESS_TOKEN=TEST-xxxxx
MERCADOPAGO_WEBHOOK_SECRET=xxxxx

# ===================
# APP
# ===================
NEXT_PUBLIC_APP_URL=https://tuacademiaonline.com
NEXT_PUBLIC_APP_NAME="Tu Academia Online"

# ===================
# OPTIONAL - STRIPE (International)
# ===================
# STRIPE_SECRET_KEY=sk_test_xxxxx
# STRIPE_WEBHOOK_SECRET=whsec_xxxxx
# NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxxxx
```

---

## 🚀 Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     PRODUCTION DEPLOYMENT                        │
└─────────────────────────────────────────────────────────────────┘

                    ┌─────────────────┐
                    │   Cloudflare    │
                    │      DNS        │
                    │                 │
                    │ tuacademiaonline│
                    │      .com       │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │     Vercel      │
                    │                 │
                    │  Next.js App    │
                    │  (Frontend +    │
                    │   API Routes)   │
                    │                 │
                    │  • Auto SSL     │
                    │  • Edge Network │
                    │  • Auto Scale   │
                    └────────┬────────┘
                             │
           ┌─────────────────┼─────────────────┐
           │                 │                 │
           ▼                 ▼                 ▼
   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
   │   Supabase   │  │    Vimeo     │  │   Payment    │
   │              │  │              │  │  Providers   │
   │ • Database   │  │ • Video CDN  │  │              │
   │ • Auth       │  │ • HLS Stream │  │ • Wompi      │
   │ • Storage    │  │ • Analytics  │  │ • Mercado    │
   │ • Realtime   │  │              │  │   Pago       │
   └──────────────┘  └──────────────┘  └──────────────┘


┌─────────────────────────────────────────────────────────────────┐
│                      CI/CD PIPELINE                              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   GitHub    │───▶│   Vercel    │───▶│   Build     │───▶│  Deploy     │
│   Push      │    │   Webhook   │    │   & Test    │    │  Preview/   │
│             │    │             │    │             │    │  Production │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘

Branches:
• main        → Production (tuacademiaonline.com)
• develop     → Staging (staging.tuacademiaonline.com)
• feature/*   → Preview URLs (auto-generated)
```

---

## 📱 Page Screenshots Mapping

| Page | Mockup Reference | Route |
|------|------------------|-------|
| Landing (Hero) | image_1.jpeg, image_4.jpeg | `/` |
| Landing (Full wireframe) | image_5.jpeg | `/` |
| Yoga Catalog | image_6.jpeg | `/yoga` |
| Program Detail | image_3.jpeg | `/programa/[id]` |
| Dropdown Menu | image_2.jpeg | Component |
| Coming Soon Modal | image_4.jpeg | Modal component |

---

## 📋 Development Checklist

### Phase 1: MVP (Week 1-2)
- [ ] Project setup (Next.js + TypeScript + Tailwind)
- [ ] Supabase configuration
- [ ] Database schema creation
- [ ] Authentication flow (signup/login/logout)
- [ ] Landing page with all sections
- [ ] Program catalog page
- [ ] Program detail page (without video)
- [ ] Basic responsive design

### Phase 2: Core Features (Week 2-3)
- [ ] Vimeo integration
- [ ] Video player component
- [ ] User progress tracking
- [ ] Favorites system
- [ ] User dashboard
- [ ] Payment integration (Wompi/Mercado Pago)
- [ ] Subscription management
- [ ] Webhook handlers

### Phase 3: Polish (Week 3)
- [ ] "Coming Soon" modal + waitlist
- [ ] Continue watching feature
- [ ] Error handling & loading states
- [ ] SEO optimization
- [ ] Performance optimization
- [ ] Testing & QA
- [ ] Production deployment

---

## 📞 Support & Resources

- **Supabase Docs:** https://supabase.com/docs
- **Next.js Docs:** https://nextjs.org/docs
- **Vimeo API:** https://developer.vimeo.com
- **Wompi Docs:** https://docs.wompi.co
- **Mercado Pago:** https://www.mercadopago.com.co/developers

---

## 🚶 User Journey Flows (Complete)

### 3.1 Flow: New User / Visitor

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        NEW USER / VISITOR JOURNEY                                │
└─────────────────────────────────────────────────────────────────────────────────┘

STEP 1: LANDING PAGE
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                   www.tuacademiaonline.com                   │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  HERO SECTION                                                │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │  "Encuentra tu paz interior"                            ││
    │  │  [Empieza Gratis]                                       ││
    │  └─────────────────────────────────────────────────────────┘│
    │                                                              │
    │  CATEGORY NAV                                                │
    │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────────────┐                │
    │  │ Yoga │ │Fitness│ │Respir│ │ Meditación   │                │
    │  │      │ │      │ │      │ │ (Próximam.)  │                │
    │  └──┬───┘ └──┬───┘ └──┬───┘ └──────┬───────┘                │
    │     │        │        │            │                         │
    │     ▼        ▼        ▼            ▼                         │
    │  Catalog  Catalog  Catalog    Modal+Email                    │
    │                                                              │
    │  SCROLL ↓                                                    │
    │  ════════════════════════════════════════════                │
    │  📦 "Programas Exclusivos" Carousel                          │
    │  👥 "Conoce a tus Instructores" Grid                         │
    │  ❓ FAQ Accordion                                            │
    │  📋 Footer                                                   │
    └─────────────────────────────────────────────────────────────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
            ┌───────────┐ ┌───────────┐ ┌───────────────┐
            │  Signup   │ │  Catalog  │ │ "Próximamente"│
            │   Page    │ │   Page    │ │    Modal      │
            └───────────┘ └───────────┘ └───────────────┘


STEP 2: EXPLORE CATALOG (WITHOUT LOGIN)
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                      /yoga  or  /fitness                     │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  CATALOG PAGE                                                │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │ FILTERS          │  PROGRAM GRID                        ││
    │  │ ☐ Beginner       │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐    ││
    │  │ ☐ Intermediate   │  │Prog1│ │Prog2│ │Prog3│ │Prog4│    ││
    │  │ ☐ Advanced       │  └──┬──┘ └─────┘ └─────┘ └─────┘    ││
    │  │                  │     │                                 ││
    │  │ Duration:        │     │ Click                           ││
    │  │ ☐ < 20 min       │     ▼                                 ││
    │  │ ☐ 20-40 min      │  ┌──────────────────────────────┐    ││
    │  │ ☐ > 40 min       │  │ PROGRAM DETAIL (Preview)     │    ││
    │  │                  │  │                              │    ││
    │  │ Instructor:      │  │ ✓ Title, Description         │    ││
    │  │ [Dropdown]       │  │ ✓ Instructor info            │    ││
    │  │                  │  │ ✓ Class list (visible)       │    ││
    │  │                  │  │ ✗ Video Player (LOCKED)      │    ││
    │  │                  │  │                              │    ││
    │  │                  │  │ ┌────────────────────────┐   │    ││
    │  │                  │  │ │ 🔒 LOGIN TO WATCH      │   │    ││
    │  │                  │  │ │ [Empieza Gratis]       │   │    ││
    │  │                  │  │ └────────────────────────┘   │    ││
    │  │                  │  └──────────────────────────────┘    ││
    │  └─────────────────────────────────────────────────────────┘│
    └─────────────────────────────────────────────────────────────┘


STEP 3: SIGNUP / REGISTRATION
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                        /registro                             │
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
    ┌─────────────────────────────────────────────────────────────┐
    │  SIGNUP FORM                                                 │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │                                                          ││
    │  │  Nombre:     [________________________]                  ││
    │  │                                                          ││
    │  │  Email:      [________________________]                  ││
    │  │              ✓ Valid email format                        ││
    │  │                                                          ││
    │  │  Password:   [________________________]                  ││
    │  │              ✓ Min 8 characters                          ││
    │  │                                                          ││
    │  │  ☐ Acepto términos y política de privacidad              ││
    │  │                                                          ││
    │  │  [        CREAR CUENTA        ]                          ││
    │  │                                                          ││
    │  │  ─────────── o ───────────                               ││
    │  │                                                          ││
    │  │  [G] Continuar con Google (optional)                     ││
    │  │                                                          ││
    │  │  ¿Ya tienes cuenta? [Inicia Sesión]                      ││
    │  │                                                          ││
    │  └─────────────────────────────────────────────────────────┘│
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │     Supabase Auth       │
                    │     creates account     │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │   Email confirmation    │
                    │   (optional for MVP)    │
                    └───────────┬─────────────┘
                                │
                                ▼
                    ┌─────────────────────────┐
                    │  Redirect to checkout   │
                    │  or free trial          │
                    └─────────────────────────┘
```

### 3.2 Flow: Membership Purchase (New User)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        MEMBERSHIP PURCHASE JOURNEY                               │
└─────────────────────────────────────────────────────────────────────────────────┘

STEP 1: REGISTERED USER, NO SUBSCRIPTION
══════════════════════════════════════════════════════════════════════════════════

    User tries to access locked content:
    
    ┌─────────────────────────────────────────────────────────────┐
    │  PROGRAM DETAIL PAGE                                         │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │                                                          ││
    │  │  ┌────────────────────────────────────────────────────┐ ││
    │  │  │              🔒 PAYWALL OVERLAY                     │ ││
    │  │  │                                                     │ ││
    │  │  │    "Únete para acceder a clases ilimitadas"         │ ││
    │  │  │                                                     │ ││
    │  │  │    ┌─────────────────────────────────────────┐     │ ││
    │  │  │    │  ○ MENSUAL                              │     │ ││
    │  │  │    │    USD $X.XX / mes                      │     │ ││
    │  │  │    │    Cancela cuando quieras               │     │ ││
    │  │  │    └─────────────────────────────────────────┘     │ ││
    │  │  │                                                     │ ││
    │  │  │    ┌─────────────────────────────────────────┐     │ ││
    │  │  │    │  ● ANUAL ⭐ AHORRA 30%                  │     │ ││
    │  │  │    │    USD $XX.XX / año                     │     │ ││
    │  │  │    │    Equivale a $X.XX/mes                 │     │ ││
    │  │  │    └─────────────────────────────────────────┘     │ ││
    │  │  │                                                     │ ││
    │  │  │    [     CONTINUAR AL PAGO     ]                   │ ││
    │  │  │                                                     │ ││
    │  │  └────────────────────────────────────────────────────┘ ││
    │  │                                                          ││
    │  └─────────────────────────────────────────────────────────┘│
    └─────────────────────────────────────────────────────────────┘


STEP 2: SELECT PAYMENT METHOD
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │  PAYMENT METHOD SELECTION                                    │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │                                                          ││
    │  │  Selecciona tu método de pago:                           ││
    │  │                                                          ││
    │  │  ┌─────────────────────────────────────────────────────┐││
    │  │  │  ○ 💳 Wompi                                         │││
    │  │  │     PSE • Nequi • Tarjeta de Crédito               │││
    │  │  │     (Colombia)                                      │││
    │  │  └─────────────────────────────────────────────────────┘││
    │  │                                                          ││
    │  │  ┌─────────────────────────────────────────────────────┐││
    │  │  │  ○ 💙 Mercado Pago                                  │││
    │  │  │     Tarjeta • Transferencia • Efectivo             │││
    │  │  │     (LATAM)                                         │││
    │  │  └─────────────────────────────────────────────────────┘││
    │  │                                                          ││
    │  │  ┌─────────────────────────────────────────────────────┐││
    │  │  │  ○ 💳 Stripe                                        │││
    │  │  │     International Cards                             │││
    │  │  │     (Optional)                                      │││
    │  │  └─────────────────────────────────────────────────────┘││
    │  │                                                          ││
    │  │  [        PROCEDER AL PAGO        ]                      ││
    │  │                                                          ││
    │  └─────────────────────────────────────────────────────────┘│
    └─────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │  Redirect to external   │
                    │  payment gateway        │
                    └─────────────────────────┘


STEP 3: PROCESS PAYMENT
══════════════════════════════════════════════════════════════════════════════════

    ┌──────────────────────────────────────────────────────────────────────────┐
    │                                                                           │
    │   ┌─────────────────────┐         ┌─────────────────────┐                │
    │   │   EXTERNAL GATEWAY  │         │    YOUR BACKEND     │                │
    │   │   (Wompi/MP/Stripe) │         │                     │                │
    │   └──────────┬──────────┘         └──────────┬──────────┘                │
    │              │                               │                            │
    │              │  User completes payment       │                            │
    │              │                               │                            │
    │              ▼                               │                            │
    │   ┌─────────────────────┐                   │                            │
    │   │  Transaction        │                   │                            │
    │   │  Result             │                   │                            │
    │   └──────────┬──────────┘                   │                            │
    │              │                               │                            │
    │              │  Webhook POST                 │                            │
    │              │─────────────────────────────▶│                            │
    │              │                               │                            │
    │              │                    ┌──────────▼──────────┐                │
    │              │                    │  Verify signature   │                │
    │              │                    └──────────┬──────────┘                │
    │              │                               │                            │
    │              │                    ┌──────────▼──────────┐                │
    │              │                    │  IF SUCCESS:        │                │
    │              │                    │  • Update sub       │                │
    │              │                    │    status='active'  │                │
    │              │                    │  • Save transaction │                │
    │              │                    │  • Send email       │                │
    │              │                    │                     │                │
    │              │                    │  IF FAILED:         │                │
    │              │                    │  • Show error       │                │
    │              │                    │  • Retry option     │                │
    │              │                    └──────────┬──────────┘                │
    │              │                               │                            │
    └──────────────┼───────────────────────────────┼────────────────────────────┘
                   │                               │
                   └───────────────┬───────────────┘
                                   │
                                   ▼
                      ┌─────────────────────────┐
                      │   Redirect to Success   │
                      │   Page or Dashboard     │
                      └─────────────────────────┘


STEP 4: ACTIVE MEMBER DASHBOARD
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │  /mi-cuenta (DASHBOARD)                                      │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │                                                          ││
    │  │  ¡Bienvenido, [Nombre]! 👋                               ││
    │  │                                                          ││
    │  │  ┌─────────────────────────────────────────────────────┐││
    │  │  │  📋 TU MEMBRESÍA                                    │││
    │  │  │                                                      │││
    │  │  │  Plan: Mensual                                       │││
    │  │  │  Estado: ✅ Activo                                   │││
    │  │  │  Se renueva: 12 de febrero, 2026                     │││
    │  │  │                                                      │││
    │  │  │  [Cambiar Plan]  [Cancelar Suscripción]              │││
    │  │  └─────────────────────────────────────────────────────┘││
    │  │                                                          ││
    │  │  ┌─────────────────────────────────────────────────────┐││
    │  │  │  ▶️ CONTINUAR VIENDO                                 │││
    │  │  │                                                      │││
    │  │  │  [Img] Flujo Matutino - Día 3 (en progreso)         │││
    │  │  │        [Continuar →]                                 │││
    │  │  └─────────────────────────────────────────────────────┘││
    │  │                                                          ││
    │  │  ┌─────────────────────────────────────────────────────┐││
    │  │  │  ⭐ PROGRAMAS RECOMENDADOS                           │││
    │  │  │                                                      │││
    │  │  │  [Card1] [Card2] [Card3] [Card4]                     │││
    │  │  └─────────────────────────────────────────────────────┘││
    │  │                                                          ││
    │  └─────────────────────────────────────────────────────────┘│
    └─────────────────────────────────────────────────────────────┘
```

### 3.3 Flow: Watch/Complete Class (Member User)

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                       WATCH & COMPLETE CLASS JOURNEY                             │
└─────────────────────────────────────────────────────────────────────────────────┘

STEP 1: BROWSE CATALOG
══════════════════════════════════════════════════════════════════════════════════

    /yoga → View program grid → Click "Flujo Matutino"
    
                                  │
                                  ▼

STEP 2: PROGRAM DETAIL PAGE
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────────────────────┐
    │  /programa/flujo-matutino                                                    │
    │                                                                              │
    │  ┌───────────────────────────────────┬──────────────────────────────────────┤
    │  │                                   │  CONTENIDO DE SERIE                   │
    │  │   ┌───────────────────────────┐   │  ════════════════════                 │
    │  │   │                           │   │                                       │
    │  │   │      VIMEO PLAYER         │   │  Day 1: Fluir Mañanero    30 min [▶] │
    │  │   │                           │   │         ↑ Currently playing           │
    │  │   │       advancement[ ▶ ]advancement│   │                                       │
    │  │   │                           │   │  Day 2: Core y Equilibrio 30 min [ ] │
    │  │   │      advancement[ advancement| advancement]advancement  │   │                                       │
    │  │   │       0:00 ──●────── 30:00  │   │  Day 3: Estiramiento     30 min [ ] │
    │  │   │                           │   │                                       │
    │  │   │   🔊  advancement[advancement advancement advancement]advancement  ⛶   │   │  Day 4: Yin Restaurativo 30 min [ ] │
    │  │   │                           │   │                                       │
    │  │   └───────────────────────────┘   │  Day 5: Power Flow        30 min [ ] │
    │  │                                   │                                       │
    │  │   Level: Intermediate             │  Day 6: Balance           30 min [ ] │
    │  │   Duration: 45 min                │                                       │
    │  │   Intensity: Medium               │  Day 7: Integración       30 min [ ] │
    │  │   Instructor: María García        │                                       │
    │  │                                   │  ... (scroll if more)                 │
    │  │   ♡ Agregar a favoritos           │                                       │
    │  │                                   │                                       │
    │  │   ─────────────────────────────   │                                       │
    │  │                                   │                                       │
    │  │   Descripción:                    │                                       │
    │  │   "Conéctate con tu interior en   │                                       │
    │  │   esta práctica suave pero        │                                       │
    │  │   energizante..."                 │                                       │
    │  │                                   │                                       │
    │  └───────────────────────────────────┴──────────────────────────────────────┘
    └─────────────────────────────────────────────────────────────────────────────┘


STEP 3: VIDEO WATCHING - PROGRESS TRACKING
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                                                              │
    │   USER PRESSES PLAY                                          │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  Vimeo Player Events                                │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         │  on('play')                                        │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  POST /api/user/progress                            │   │
    │   │  { userId, classId, event: 'start' }                │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         │  on('timeupdate') - Every 30 seconds              │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  POST /api/user/progress                            │   │
    │   │  { userId, classId, watchTime: 450, position: 450 } │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         │  User pauses or leaves                             │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  SAVE PROGRESS FOR RESUME                           │   │
    │   │  user_progress.watch_time_minutes = 15              │   │
    │   │  user_progress.last_position = 900 (seconds)        │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘


STEP 4: CLASS COMPLETION
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                                                              │
    │   USER REACHES 95%+ OF VIDEO                                 │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  on('ended') or progress >= 95%                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  DATABASE UPDATE:                                   │   │
    │   │  UPDATE user_progress                               │   │
    │   │  SET completed = true,                              │   │
    │   │      completed_at = now()                           │   │
    │   │  WHERE user_id = X AND class_id = Y                 │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  UI UPDATES:                                        │   │
    │   │                                                     │   │
    │   │  ✓ Sidebar checkbox marked ✅                       │   │
    │   │  ✓ "Siguiente Clase" button appears                 │   │
    │   │  ✓ Optional: celebration animation 🎉               │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  USER OPTIONS:                                      │   │
    │   │                                                     │   │
    │   │  [Siguiente Clase →]  Load Day 2 automatically      │   │
    │   │  [Ver otra clase]     Click in sidebar              │   │
    │   │  [Volver a Mi Cuenta] Return to dashboard           │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘


STEP 5: CONTINUE WATCHING (LATER)
══════════════════════════════════════════════════════════════════════════════════

    User returns to dashboard later:
    
    ┌─────────────────────────────────────────────────────────────┐
    │  /mi-cuenta                                                  │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │                                                          ││
    │  │  ▶️ CONTINUAR VIENDO                                     ││
    │  │  ════════════════════                                    ││
    │  │                                                          ││
    │  │  ┌──────────────────────────────────────────────────┐   ││
    │  │  │  [Thumbnail]  Flujo Matutino                     │   ││
    │  │  │               Día 3: Estiramiento Profundo       │   ││
    │  │  │               ████████░░░░░░░░░░  45% completado  │   ││
    │  │  │               15:30 / 30:00                       │   ││
    │  │  │                                                   │   ││
    │  │  │               [Continuar →]                       │   ││
    │  │  │                    │                              │   ││
    │  │  │                    ▼                              │   ││
    │  │  │              Resumes at 15:30                     │   ││
    │  │  └──────────────────────────────────────────────────┘   ││
    │  │                                                          ││
    │  └─────────────────────────────────────────────────────────┘│
    └─────────────────────────────────────────────────────────────┘
```

### 3.4 Flow: Cancel Subscription

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        CANCEL SUBSCRIPTION JOURNEY                               │
└─────────────────────────────────────────────────────────────────────────────────┘

STEP 1: USER IN DASHBOARD
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │  /mi-cuenta                                                  │
    │  ┌─────────────────────────────────────────────────────────┐│
    │  │  📋 TU MEMBRESÍA                                        ││
    │  │                                                          ││
    │  │  Plan actual: Mensual - USD $X.XX                        ││
    │  │  Próxima renovación: 12 Febrero 2026                     ││
    │  │                                                          ││
    │  │  [Cambiar Plan]  [Cancelar Suscripción]                  ││
    │  │                           │                              ││
    │  └───────────────────────────┼──────────────────────────────┘│
    └──────────────────────────────┼───────────────────────────────┘
                                   │
                                   ▼

STEP 2: CONFIRMATION MODAL
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                                                              │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │                                                 [X] │   │
    │   │                                                     │   │
    │   │         ⚠️ ¿Seguro que quieres cancelar?            │   │
    │   │                                                     │   │
    │   │   ─────────────────────────────────────────────     │   │
    │   │                                                     │   │
    │   │   Si cancelas:                                      │   │
    │   │                                                     │   │
    │   │   • Perderás acceso el 12 de febrero de 2026        │   │
    │   │   • No podrás ver clases después de esa fecha       │   │
    │   │   • Tu progreso se guardará por 90 días             │   │
    │   │                                                     │   │
    │   │   ─────────────────────────────────────────────     │   │
    │   │                                                     │   │
    │   │   [  Mantener Mi Plan  ]  [  Sí, Cancelar  ]        │   │
    │   │         (green)              (red/outline)          │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘
                                   │
                                   ▼ Click "Sí, Cancelar"

STEP 3: PROCESS CANCELLATION
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                                                              │
    │   POST /api/subscription/cancel                              │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  DATABASE UPDATE:                                   │   │
    │   │                                                     │   │
    │   │  UPDATE subscriptions                               │   │
    │   │  SET status = 'canceled',                           │   │
    │   │      canceled_at = now(),                           │   │
    │   │      cancel_at_period_end = true                    │   │
    │   │  WHERE user_id = X                                  │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  SEND EMAIL:                                        │   │
    │   │                                                     │   │
    │   │  "Hemos cancelado tu suscripción"                   │   │
    │   │  "Tienes acceso hasta el 12 de febrero"             │   │
    │   │  "¿Cambiaste de opinión? [Reactivar]"               │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  UI UPDATE:                                         │   │
    │   │                                                     │   │
    │   │  Dashboard shows:                                   │   │
    │   │  "Plan: Mensual (Cancelado)"                        │   │
    │   │  "Acceso hasta: 12 Febrero 2026"                    │   │
    │   │  [Reactivar Suscripción]                            │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘


POST-CANCELLATION (On period end date)
══════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────────────────┐
    │                                                              │
    │   February 12, 2026 (period_end date):                       │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  CRON JOB / SCHEDULED TASK:                         │   │
    │   │                                                     │   │
    │   │  UPDATE subscriptions                               │   │
    │   │  SET status = 'expired'                             │   │
    │   │  WHERE status = 'canceled'                          │   │
    │   │    AND current_period_end <= now()                  │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │         │                                                    │
    │         ▼                                                    │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │  USER TRIES TO ACCESS CONTENT:                      │   │
    │   │                                                     │   │
    │   │  ┌───────────────────────────────────────────┐     │   │
    │   │  │                                           │     │   │
    │   │  │   😢 Tu plan ha expirado                  │     │   │
    │   │  │                                           │     │   │
    │   │  │   Renueva para seguir practicando         │     │   │
    │   │  │                                           │     │   │
    │   │  │   [   Renovar Ahora   ]                   │     │   │
    │   │  │                                           │     │   │
    │   │  └───────────────────────────────────────────┘     │   │
    │   │                                                     │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Core Features Implementation

### 4.1 Feature: VideoPlayer + Vimeo Integration

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                      VIMEO VIDEO PLAYER INTEGRATION                              │
└─────────────────────────────────────────────────────────────────────────────────┘

ARCHITECTURE:
═════════════════════════════════════════════════════════════════════════════════

    ┌─────────────────┐        ┌─────────────────┐        ┌─────────────────┐
    │   React        │        │   Vimeo CDN     │        │   Supabase      │
    │   Component    │◄──────▶│   Player API    │        │   Database      │
    │                │        │                 │        │                 │
    │  VideoPlayer   │        │  • HLS Stream   │        │  user_progress  │
    │  .tsx          │        │  • Events       │        │                 │
    └───────┬────────┘        └─────────────────┘        └────────▲────────┘
            │                                                      │
            │                                                      │
            └──────────────────────────────────────────────────────┘
                              Progress Sync
```

**Component Implementation:**

```typescript
// components/video/VimeoPlayer.tsx

import { useEffect, useRef, useState } from 'react';
import Player from '@vimeo/player';
import { updateProgress, markCompleted } from '@/lib/progress';

interface VimeoPlayerProps {
  vimeoId: string;
  classId: string;
  userId: string;
  initialPosition?: number;  // Resume position in seconds
  onComplete?: () => void;
}

export default function VimeoPlayer({ 
  vimeoId, 
  classId, 
  userId,
  initialPosition = 0,
  onComplete 
}: VimeoPlayerProps) {
  
  const iframeRef = useRef<HTMLIFrameElement>(null);
  const [player, setPlayer] = useState<Player | null>(null);
  const [watchTime, setWatchTime] = useState(0);
  const [isCompleted, setIsCompleted] = useState(false);
  
  useEffect(() => {
    if (!iframeRef.current) return;
    
    // Initialize Vimeo Player
    const vimeoPlayer = new Player(iframeRef.current, {
      id: vimeoId,
      width: '100%',
      responsive: true,
    });
    
    setPlayer(vimeoPlayer);
    
    // Set initial position (resume functionality)
    if (initialPosition > 0) {
      vimeoPlayer.setCurrentTime(initialPosition);
    }
    
    // ═══════════════════════════════════════════════════════════
    // EVENT: Play Started
    // ═══════════════════════════════════════════════════════════
    vimeoPlayer.on('play', async () => {
      await updateProgress({
        userId,
        classId,
        event: 'play',
        timestamp: new Date().toISOString()
      });
    });
    
    // ═══════════════════════════════════════════════════════════
    // EVENT: Time Update (every 30 seconds)
    // ═══════════════════════════════════════════════════════════
    let lastSavedTime = 0;
    
    vimeoPlayer.on('timeupdate', async (data: { seconds: number; percent: number }) => {
      setWatchTime(Math.floor(data.seconds));
      
      // Save progress every 30 seconds
      if (data.seconds - lastSavedTime >= 30) {
        lastSavedTime = data.seconds;
        
        await updateProgress({
          userId,
          classId,
          watchTimeMinutes: Math.floor(data.seconds / 60),
          position: data.seconds,
          percent: data.percent
        });
      }
      
      // Check for completion (95%+)
      if (data.percent >= 0.95 && !isCompleted) {
        setIsCompleted(true);
        await markCompleted(userId, classId);
        onComplete?.();
      }
    });
    
    // ═══════════════════════════════════════════════════════════
    // EVENT: Video Ended
    // ═══════════════════════════════════════════════════════════
    vimeoPlayer.on('ended', async () => {
      if (!isCompleted) {
        setIsCompleted(true);
        await markCompleted(userId, classId);
        onComplete?.();
      }
    });
    
    // ═══════════════════════════════════════════════════════════
    // EVENT: Pause (save position for resume)
    // ═══════════════════════════════════════════════════════════
    vimeoPlayer.on('pause', async (data: { seconds: number }) => {
      await updateProgress({
        userId,
        classId,
        position: data.seconds,
        event: 'pause'
      });
    });
    
    // Cleanup
    return () => {
      vimeoPlayer.destroy();
    };
    
  }, [vimeoId, classId, userId]);
  
  return (
    <div className="video-player-container aspect-video w-full">
      <iframe
        ref={iframeRef}
        src={`https://player.vimeo.com/video/${vimeoId}?h=xxxxx&title=0&byline=0&portrait=0`}
        style={{ width: '100%', height: '100%' }}
        frameBorder="0"
        allow="autoplay; fullscreen; picture-in-picture"
        allowFullScreen
      />
      
      {/* Optional: Custom progress indicator */}
      <div className="mt-2 text-sm text-gray-500">
        Tiempo visto: {Math.floor(watchTime / 60)}:{String(watchTime % 60).padStart(2, '0')}
      </div>
    </div>
  );
}
```

**Database Progress Tracking:**

```sql
-- Tracking video progress
-- Called every 30 seconds during playback

INSERT INTO user_progress (
  user_id,
  class_id,
  program_id,
  watched_at,
  watch_time_minutes,
  last_position_seconds,
  completed,
  completed_at
)
VALUES (
  'uuid-user',
  'uuid-class',
  'uuid-program',
  now(),
  25,           -- minutes watched
  1500,         -- last position in seconds
  false,        -- not completed yet
  null
)
ON CONFLICT (user_id, class_id) 
DO UPDATE SET
  watched_at = now(),
  watch_time_minutes = EXCLUDED.watch_time_minutes,
  last_position_seconds = EXCLUDED.last_position_seconds;

-- When video completed (95%+)
UPDATE user_progress
SET 
  completed = true,
  completed_at = now()
WHERE user_id = 'uuid-user' 
  AND class_id = 'uuid-class';
```

---

### 4.2 Feature: Recurring Membership + Payment

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                    PAYMENT INTEGRATION ARCHITECTURE                              │
└─────────────────────────────────────────────────────────────────────────────────┘

                              ┌─────────────────────┐
                              │     Your App        │
                              │    (Next.js)        │
                              └──────────┬──────────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
                    ▼                    ▼                    ▼
           ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
           │      WOMPI      │  │  MERCADO PAGO   │  │     STRIPE      │
           │   (Colombia)    │  │    (LATAM)      │  │ (International) │
           ├─────────────────┤  ├─────────────────┤  ├─────────────────┤
           │ • PSE           │  │ • Credit Card   │  │ • Cards         │
           │ • Nequi         │  │ • Debit Card    │  │ • Apple Pay     │
           │ • Credit Card   │  │ • Bank Transfer │  │ • Google Pay    │
           │ • Bancolombia   │  │ • Cash (OXXO)   │  │                 │
           └────────┬────────┘  └────────┬────────┘  └────────┬────────┘
                    │                    │                    │
                    └────────────────────┼────────────────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │     WEBHOOKS        │
                              │  /api/webhooks/*    │
                              └──────────┬──────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │     Supabase        │
                              │   subscriptions     │
                              │     payments        │
                              └─────────────────────┘
```

**Option 1: Stripe Implementation (Recommended)**

```typescript
// app/api/subscription/create-checkout/route.ts

import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';
import { createClient } from '@/lib/supabase/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

// Price IDs from Stripe Dashboard
const PRICE_IDS = {
  monthly: 'price_xxxxxxxxxxxxx',  // USD $X/month
  annual: 'price_xxxxxxxxxxxxx',   // USD $XX/year
};

export async function POST(req: NextRequest) {
  try {
    const { planId } = await req.json();
    const supabase = createClient();
    
    // Get authenticated user
    const { data: { user }, error: authError } = await supabase.auth.getUser();
    if (authError || !user) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
    
    // Get or create Stripe customer
    const { data: userData } = await supabase
      .from('users')
      .select('stripe_customer_id')
      .eq('id', user.id)
      .single();
    
    let stripeCustomerId = userData?.stripe_customer_id;
    
    if (!stripeCustomerId) {
      // Create new Stripe customer
      const customer = await stripe.customers.create({
        email: user.email,
        metadata: { userId: user.id }
      });
      stripeCustomerId = customer.id;
      
      // Save to database
      await supabase
        .from('users')
        .update({ stripe_customer_id: stripeCustomerId })
        .eq('id', user.id);
    }
    
    // Create checkout session
    const session = await stripe.checkout.sessions.create({
      customer: stripeCustomerId,
      line_items: [
        {
          price: PRICE_IDS[planId as keyof typeof PRICE_IDS],
          quantity: 1,
        },
      ],
      mode: 'subscription',
      success_url: `${process.env.NEXT_PUBLIC_APP_URL}/subscription/success?session_id={CHECKOUT_SESSION_ID}`,
      cancel_url: `${process.env.NEXT_PUBLIC_APP_URL}/subscription/canceled`,
      subscription_data: {
        metadata: {
          userId: user.id,
        },
      },
    });
    
    return NextResponse.json({ url: session.url });
    
  } catch (error) {
    console.error('Checkout error:', error);
    return NextResponse.json(
      { error: 'Failed to create checkout session' },
      { status: 500 }
    );
  }
}
```

**Stripe Webhook Handler:**

```typescript
// app/api/webhooks/stripe/route.ts

import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';
import { createClient } from '@supabase/supabase-js';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

// Use service role for webhooks (bypasses RLS)
const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
);

export async function POST(req: NextRequest) {
  const body = await req.text();
  const sig = req.headers.get('stripe-signature')!;
  
  let event: Stripe.Event;
  
  try {
    event = stripe.webhooks.constructEvent(body, sig, webhookSecret);
  } catch (err: any) {
    console.error('Webhook signature verification failed:', err.message);
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 });
  }
  
  // ═══════════════════════════════════════════════════════════════════
  // Handle subscription events
  // ═══════════════════════════════════════════════════════════════════
  
  switch (event.type) {
    
    case 'checkout.session.completed': {
      const session = event.data.object as Stripe.Checkout.Session;
      const userId = session.metadata?.userId;
      
      if (userId && session.subscription) {
        // Fetch full subscription details
        const subscription = await stripe.subscriptions.retrieve(
          session.subscription as string
        );
        
        // Create subscription record
        await supabase.from('subscriptions').insert({
          user_id: userId,
          stripe_subscription_id: subscription.id,
          stripe_customer_id: subscription.customer as string,
          plan: subscription.items.data[0].price.lookup_key || 'monthly',
          status: 'active',
          current_period_start: new Date(subscription.current_period_start * 1000),
          current_period_end: new Date(subscription.current_period_end * 1000),
          payment_method: 'stripe',
        });
        
        // Create payment record
        await supabase.from('payments').insert({
          user_id: userId,
          amount: session.amount_total! / 100,
          currency: session.currency?.toUpperCase(),
          status: 'completed',
          payment_method: 'stripe',
          transaction_id: session.payment_intent as string,
        });
      }
      break;
    }
    
    case 'customer.subscription.updated': {
      const subscription = event.data.object as Stripe.Subscription;
      
      await supabase
        .from('subscriptions')
        .update({
          status: subscription.status === 'active' ? 'active' : subscription.status,
          current_period_end: new Date(subscription.current_period_end * 1000),
          updated_at: new Date(),
        })
        .eq('stripe_subscription_id', subscription.id);
      break;
    }
    
    case 'customer.subscription.deleted': {
      const subscription = event.data.object as Stripe.Subscription;
      
      await supabase
        .from('subscriptions')
        .update({
          status: 'canceled',
          canceled_at: new Date(),
          updated_at: new Date(),
        })
        .eq('stripe_subscription_id', subscription.id);
      break;
    }
    
    case 'invoice.payment_failed': {
      const invoice = event.data.object as Stripe.Invoice;
      
      await supabase
        .from('subscriptions')
        .update({
          status: 'past_due',
          updated_at: new Date(),
        })
        .eq('stripe_customer_id', invoice.customer as string);
      break;
    }
  }
  
  return NextResponse.json({ received: true });
}
```

**Option 2: Wompi Implementation (Colombia)**

```typescript
// app/api/subscription/wompi-checkout/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { createClient } from '@/lib/supabase/server';
import crypto from 'crypto';

const WOMPI_API_URL = 'https://production.wompi.co/v1';  // or sandbox for testing

export async function POST(req: NextRequest) {
  try {
    const { planId, amount } = await req.json();
    const supabase = createClient();
    
    // Get authenticated user
    const { data: { user }, error: authError } = await supabase.auth.getUser();
    if (authError || !user) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
    
    // Create unique reference
    const reference = `sub_${user.id}_${planId}_${Date.now()}`;
    
    // Generate integrity signature
    const integrityString = `${reference}${amount * 100}COP${process.env.WOMPI_INTEGRITY_KEY}`;
    const integritySignature = crypto
      .createHash('sha256')
      .update(integrityString)
      .digest('hex');
    
    // Create payment link
    const response = await fetch(`${WOMPI_API_URL}/payment_links`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${process.env.WOMPI_PRIVATE_KEY}`,
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        name: `Suscripción ${planId === 'monthly' ? 'Mensual' : 'Anual'}`,
        description: 'Tu Academia Online - Acceso ilimitado',
        single_use: true,
        collect_shipping: false,
        currency: 'COP',
        amount_in_cents: amount * 100,
        redirect_url: `${process.env.NEXT_PUBLIC_APP_URL}/subscription/confirm`,
        expires_at: new Date(Date.now() + 24 * 60 * 60 * 1000).toISOString(), // 24 hours
        customer_data: {
          email: user.email,
        },
        metadata: {
          user_id: user.id,
          plan_id: planId,
        },
      }),
    });
    
    const data = await response.json();
    
    if (!response.ok) {
      throw new Error(data.error?.message || 'Failed to create payment link');
    }
    
    return NextResponse.json({ 
      url: data.data.url,
      reference: data.data.id 
    });
    
  } catch (error) {
    console.error('Wompi checkout error:', error);
    return NextResponse.json(
      { error: 'Failed to create payment' },
      { status: 500 }
    );
  }
}
```

**Wompi Webhook Handler:**

```typescript
// app/api/webhooks/wompi/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { createClient } from '@supabase/supabase-js';
import crypto from 'crypto';

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!
);

export async function POST(req: NextRequest) {
  const body = await req.json();
  
  // Verify webhook signature
  const signature = req.headers.get('x-event-checksum');
  const eventProperties = body.data?.transaction || body.data;
  
  const checksumString = `${eventProperties.id}${eventProperties.status}${eventProperties.amount_in_cents}${body.timestamp}${process.env.WOMPI_EVENTS_SECRET}`;
  const expectedSignature = crypto
    .createHash('sha256')
    .update(checksumString)
    .digest('hex');
  
  if (signature !== expectedSignature) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 401 });
  }
  
  // Handle event
  const eventType = body.event;
  
  if (eventType === 'transaction.updated') {
    const transaction = body.data.transaction;
    
    if (transaction.status === 'APPROVED') {
      const { user_id, plan_id } = transaction.metadata || {};
      
      if (user_id && plan_id) {
        // Calculate subscription period
        const periodEnd = new Date();
        if (plan_id === 'annual') {
          periodEnd.setFullYear(periodEnd.getFullYear() + 1);
        } else {
          periodEnd.setMonth(periodEnd.getMonth() + 1);
        }
        
        // Create/update subscription
        await supabase.from('subscriptions').upsert({
          user_id,
          plan: plan_id,
          status: 'active',
          current_period_start: new Date(),
          current_period_end: periodEnd,
          payment_method: 'wompi',
          last_payment_amount: transaction.amount_in_cents / 100,
        }, {
          onConflict: 'user_id',
        });
        
        // Create payment record
        await supabase.from('payments').insert({
          user_id,
          amount: transaction.amount_in_cents / 100,
          currency: 'COP',
          status: 'completed',
          payment_method: 'wompi',
          transaction_id: transaction.id,
        });
      }
    }
  }
  
  return NextResponse.json({ received: true });
}
```

---

## 🔒 Middleware: Auth & Subscription Protection

```typescript
// middleware.ts

import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs';
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

// Routes that require authentication
const PROTECTED_ROUTES = [
  '/mi-cuenta',
  '/ver',
  '/favoritos',
  '/suscripcion',
];

// Routes that require active subscription
const SUBSCRIPTION_ROUTES = [
  '/ver',
];

export async function middleware(req: NextRequest) {
  const res = NextResponse.next();
  const supabase = createMiddlewareClient({ req, res });
  
  // Check authentication
  const { data: { session } } = await supabase.auth.getSession();
  
  const isProtectedRoute = PROTECTED_ROUTES.some(route => 
    req.nextUrl.pathname.startsWith(route)
  );
  
  const requiresSubscription = SUBSCRIPTION_ROUTES.some(route =>
    req.nextUrl.pathname.startsWith(route)
  );
  
  // Redirect to login if not authenticated
  if (isProtectedRoute && !session) {
    const redirectUrl = new URL('/login', req.url);
    redirectUrl.searchParams.set('redirect', req.nextUrl.pathname);
    return NextResponse.redirect(redirectUrl);
  }
  
  // Check subscription for video content
  if (requiresSubscription && session) {
    const { data: subscription } = await supabase
      .from('subscriptions')
      .select('status, current_period_end')
      .eq('user_id', session.user.id)
      .eq('status', 'active')
      .single();
    
    const isActive = subscription && 
      new Date(subscription.current_period_end) > new Date();
    
    if (!isActive) {
      return NextResponse.redirect(new URL('/suscripcion', req.url));
    }
  }
  
  return res;
}

export const config = {
  matcher: [
    '/mi-cuenta/:path*',
    '/ver/:path*',
    '/favoritos/:path*',
    '/suscripcion/:path*',
  ],
};
```

---

## 📞 Support & Resources

- **Supabase Docs:** https://supabase.com/docs
- **Next.js Docs:** https://nextjs.org/docs
- **Vimeo API:** https://developer.vimeo.com
- **Vimeo Player SDK:** https://github.com/vimeo/player.js
- **Wompi Docs:** https://docs.wompi.co
- **Mercado Pago:** https://www.mercadopago.com.co/developers
- **Stripe Docs:** https://stripe.com/docs

---

*Document Version: 2.0*  
*Last Updated: January 2026*  
*Project: Tu Academia Online*