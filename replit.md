# RISE - Reflex & Insight System Elevator

## Overview
This is a Next.js 14 application for "RISE" (Reflex & Insight System Elevator), a Valorant coaching platform that uses AI to analyze gameplay videos and provide detailed reports with personalized insights to improve player performance.

The application is a frontend-only SaaS platform originally built with v0.app and imported from GitHub.

## Project Architecture

### Technology Stack
- **Framework**: Next.js 14.2.16 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4.1.9
- **UI Components**: Radix UI primitives
- **Fonts**: Montserrat, Inter, Geist Mono
- **Analytics**: Vercel Analytics

### Project Structure
```
app/                    # Next.js app directory
├── dashboard/         # Dashboard pages (history, progress, settings, training, upload)
├── login/            # Login page
├── register/         # Registration page
├── privacy/          # Privacy policy
├── terms/            # Terms of service
├── layout.tsx        # Root layout
├── page.tsx          # Landing page
└── globals.css       # Global styles

components/            # React components
├── ui/               # Reusable UI components (buttons, cards, inputs, etc.)
├── dashboard-layout.tsx
└── theme-provider.tsx

lib/                  # Utility functions
└── utils.ts

public/               # Static assets
└── placeholder-*.{png,svg,jpg}  # Placeholder images
```

## Development Setup

### Running the Application
The development server runs on port 5000 with host 0.0.0.0 (configured for Replit environment):
```bash
npm run dev
```

### Build & Production
```bash
npm run build    # Build for production
npm start        # Start production server
```

## Replit Configuration

### Workflows
- **Next.js Dev Server**: Runs `npm run dev` on port 5000
  - Configured with webview output
  - Waits for port 5000 to be ready

### Deployment
- **Type**: Autoscale (stateless web application)
- **Build**: `npm run build`
- **Run**: `npm start`

### Key Replit Adaptations
1. **Port Configuration**: Runs on port 5000 with 0.0.0.0 host binding
2. **Cache Headers**: Configured no-cache headers for proper Replit iframe preview
3. **Next.js Config**: Images set to unoptimized mode, build errors ignored for rapid prototyping

## Features

### Landing Page
- Hero section with call-to-action
- Feature showcase (aim analysis, performance metrics, tactical decisions, positioning, abilities, teamwork)
- Pricing plans (Iniciante, Pro, Elite)
- Testimonials section
- Footer with navigation

### Dashboard (Planned)
- Video upload
- Training sessions
- Performance history
- Progress tracking
- Settings management

## Backend Architecture

### Database (Supabase + Drizzle ORM)
- **Schema**: Users, Videos, Analyses, Subscriptions
- **Tables**:
  - `users`: User accounts with Stripe integration
  - `videos`: Uploaded gameplay videos
  - `analyses`: AI-generated performance analyses
  - `subscriptions`: Stripe subscription tracking

### API Routes
- **Authentication** (`/api/auth/*`):
  - `POST /api/auth/register`: User registration with JWT
  - `POST /api/auth/login`: User login with JWT
  
- **Videos** (`/api/videos/*`):
  - `POST /api/videos/upload`: Upload gameplay video (protected)
  - `GET /api/videos/upload`: List user videos (protected)
  
- **Analysis** (`/api/analysis/*`):
  - `POST /api/analysis/create`: Create AI analysis (protected)
  - `GET /api/analysis/list`: List user analyses (protected)
  
- **Stripe** (`/api/stripe/*`):
  - `POST /api/stripe/create-checkout`: Create subscription checkout (protected)
  - `POST /api/stripe/webhook`: Handle Stripe webhooks (signature verified)
  - `POST /api/stripe/portal`: Access billing portal (protected)

### Security
- JWT-based authentication
- Authorization middleware on all protected routes
- Ownership validation on data access
- Stripe webhook signature verification

### AI Integration
- **Gemini 2.5 Flash** for gameplay analysis
- Analyzes: aim, positioning, decision-making, ability usage, teamwork
- Returns structured JSON with scores and recommendations

## Recent Changes
- **2025-09-30**: Initial Replit setup
  - Configured Next.js for Replit environment (port 5000, 0.0.0.0 binding)
  - Added cache control headers for iframe compatibility
  - Set up development workflow
  - Configured autoscale deployment
  - Installed all npm dependencies
  - Renamed application from "Me Ensina AI" to "RISE"

- **2025-09-30**: Backend MVP Implementation
  - Created database schema with Drizzle ORM (pushed successfully to Supabase)
  - Implemented JWT authentication system with secure token generation
  - Built API routes for auth, videos, analysis, and Stripe
  - Integrated Google Gemini 2.5 Flash for AI analysis
  - Configured Stripe for subscription management
  - Added security middleware and authorization
  - Fixed JWT secret fallback vulnerability
  - Validated bcrypt password hashing (10 rounds)
  - Tested all API endpoints successfully

- **2025-09-30**: Frontend Integration Phase 1
  - Created ApiClient with JWT bearer authentication and error handling
  - Implemented AuthContext for global authentication state management
  - Added ProtectedRoute HOC for dashboard security
  - Integrated login and register pages with backend APIs
  - Updated DashboardLayout with real user data and logout functionality
  - Implemented video upload page with real API integration
  - Added automatic analysis trigger after video upload
  - Created Textarea UI component

- **2025-09-30**: Frontend Integration Phase 2 - MVP Complete
  - Created AnalysisCard and AnalysisDetail components with visual metrics
  - Implemented history page with analysis list, filters, and detailed view
  - Built plans/pricing page with Stripe checkout and portal integration
  - Created progress page with metric aggregation and evolution tracking
  - Implemented subscription enforcement system (client + server)
  - Added server-side subscription limits validation (1/week for Iniciante)
  - Created Dialog and Badge UI components
  - Updated navigation with Upload, Progress, and Plans links
  - Fixed score color logic (null handling), date formatting guards
  - Corrected progress metrics calculation (averaging by values count)

- **2025-09-30**: Payment Enforcement and Dashboard Personalization
  - Implemented PaymentProtectedRoute component for mandatory subscription
  - Created /api/auth/me endpoint to fetch user data and subscription status
  - Removed free plan completely - payment required before dashboard access
  - Rewritten dashboard main page with real data integration:
    - Displays user's real name instead of "João Silva" hardcoded
    - Shows empty state when no analyses exist
    - Integrated upload dialog directly in main dashboard page
    - Personalizes all metrics based on latest analysis
    - Real-time loading states and error handling
  - Updated DashboardLayout to show real user names in sidebar
  - Added layered protection: ProtectedRoute > PaymentProtectedRoute > Dashboard
  - Upload and analysis functionality fully integrated in main dashboard
  - All dashboard cards now show real data from API

- **2025-09-30**: Admin User System
  - Added "role" field to users table (user | admin)
  - Created admin user with full permissions and no payment requirement
  - Updated PaymentProtectedRoute to bypass payment check for admins
  - Updated analysis creation limits to allow unlimited analyses for admins
  - Admin credentials stored securely for team testing

- **2025-09-30**: Deployment Configuration Fix
  - Fixed production build failure caused by STRIPE_WEBHOOK_SECRET validation
  - Moved webhook secret check from build-time to runtime
  - Build now succeeds without webhook secret configured
  - Webhook endpoint returns proper error if secret missing at runtime
  - Production-ready deployment configuration complete

- **2025-09-30**: Real Video Analysis with Gemini 2.5 Flash + Payment Fixes
  - Fixed Stripe checkout redirecionamento (apiClient response handling)
  - Updated pricing to R$ 19,90 across all pages (plans, payment-protected-route)
  - Installed new @google/genai SDK (replacing deprecated @google/generative-ai)
  - Implemented real MP4 video upload and analysis workflow:
  - **CRITICAL AUTH FIX**: All dashboard components now correctly pass JWT token from AuthContext:
    - Dashboard main page: token validation before upload and analysis loading
    - History page: token passed to apiClient.get("/api/analysis/list")
    - Progress page: token passed to apiClient.get("/api/analysis/list")
    - Plans page: token passed to Stripe checkout and billing portal APIs
    - Fixed 401 authentication errors across all protected routes ✅
    - Logs confirm: POST /api/stripe/create-checkout 200 (was 401)
    - Videos uploaded directly to Gemini File API (max 100MB)
    - Gemini 2.5 Flash analyzes video content frame-by-frame
    - AI evaluates aim, positioning, decisions, abilities, teamwork from actual gameplay
    - Returns structured JSON with scores, insights, strengths, weaknesses, recommendations
  - Rewritten /api/analysis/create to accept multipart/form-data with video file
  - Temporary video storage in /tmp (auto-cleanup after analysis)
  - Frontend updated with async loading animation (30-90 second analysis time)
  - Removed text description field (AI analyzes video directly)
  - Enhanced error handling for file size, format, and subscription limits
  - Added defensive validation in payment-protected-route
  - SSR-safe token fallback with typeof window check

## Notes
- Application is in Portuguese (pt-BR)
- Dark mode enabled by default
- **NO FREE PLAN**: Payment of R$ 19/month required before any dashboard access
- **MVP Complete** ✅ All core features implemented and tested
- Backend API complete with subscription enforcement ✅
- Frontend fully integrated with backend ✅
- Database schema pushed to Supabase successfully ✅
- All secrets configured (DATABASE_URL, JWT_SECRET, GOOGLE_GEMINI_API_KEY, STRIPE_SECRET_KEY)
- STRIPE_WEBHOOK_SECRET required for production webhooks
- Pro and Elite subscription tiers marked as "coming soon" (Iniciante functional)
- Dashboard fully personalized with real user data and analysis results

## API Test Results (2025-09-30)
- ✅ User registration: 201 (JWT token returned)
- ✅ User login: 200 (JWT token returned)
- ✅ Video upload (protected): 201 (video created)
- ✅ Video list (protected): 200 (user videos returned)
- ✅ Analysis creation (protected): 200 (51s processing time)
- ✅ Analysis with Gemini AI: Completed with detailed insights
- ✅ Unauthorized access: 401 (security working)

## Next Steps for Production
1. Configure STRIPE_WEBHOOK_SECRET after deployment
2. Implement subscription tier enforcement on video upload/analysis
3. Consider background job processing for long-running AI analyses
4. Add database indexes on userId fields for better performance
5. Set up error monitoring and logging (Sentry, LogRocket, etc.)
6. Implement frontend dashboard integration with backend APIs
