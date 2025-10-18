# Topophilia - Find Your Perfect Place

## Overview

Topophilia is a location discovery web application that helps users find places based on mood, vibe, and noise level preferences. The platform combines emotional intelligence with practical location data, allowing users to discover cafés, restaurants, rooftops, and hidden gems that match their current state of mind. The app features a mood-based filtering system, location cards with rich metadata, reviews, and an interactive interface designed around Material Design principles with wellness-inspired customization.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript, using Vite as the build tool and bundler.

**Routing**: Wouter for lightweight client-side routing. The application currently has a single-page architecture with a Home page and 404 handler.

**State Management**: TanStack Query (React Query) for server state management, with local React state for UI concerns. This provides automatic caching, background refetching, and optimistic updates for API data.

**UI Component System**: Shadcn UI (New York variant) with Radix UI primitives. The design system uses:
- Tailwind CSS for styling with custom HSL-based color system
- CSS variables for theme customization supporting light/dark modes
- Custom component variants using class-variance-authority
- Typography: Inter (body) and Poppins (headings/display) from Google Fonts

**Design System**: Hybrid approach combining Material Design foundation with mood-based customization. Key features:
- Vibe-specific color palettes (Quiet, Romantic, Playful, Foodie, Hidden Gems)
- Noise level indicators (Low/Medium/High) with corresponding colors
- Elevation system using CSS variables for hover/active states
- Responsive grid layouts adapting from mobile to desktop

**Key Components**:
- `MoodSelector`: Vibe selection interface with animated cards
- `LocationCard`: Display location information with images, vibes, noise levels
- `FilterSidebar`: Advanced filtering by vibes, noise levels, and distance
- `LocationDetail`: Modal dialog showing full location details and reviews
- `ReviewDialog`: Form for submitting user reviews
- `MapView`: Placeholder for future map integration
- `Navbar`: Global navigation with search functionality

### Backend Architecture

**Runtime**: Node.js with Express.js server framework.

**API Design**: RESTful JSON API with the following endpoints:
- `GET /api/locations` - Retrieve locations with optional filters (vibes, noise levels, search query)
- `GET /api/locations/:id` - Get single location by ID
- `GET /api/reviews/:locationId` - Get reviews for a specific location
- `POST /api/reviews` - Create new review

**Development Setup**: Vite dev server with HMR (Hot Module Replacement) integrated with Express in development mode. Production uses static file serving from built assets.

**Error Handling**: Centralized error middleware that normalizes status codes and error messages. Express middleware for request logging with timing information.

**Code Organization**:
- `server/routes.ts` - API route definitions
- `server/storage.ts` - Data access layer abstraction
- `server/vite.ts` - Development server configuration
- `shared/schema.ts` - Shared type definitions between client and server

### Data Storage Solutions

**Current Implementation**: In-memory storage using Map data structures for development/prototyping. The `MemStorage` class implements the `IStorage` interface with:
- Locations storage with seed data for UAE/Dubai venues
- Reviews storage linked to locations
- Filter operations for vibes, noise levels, and search

**Schema Design** (Drizzle ORM):
- `locations` table: Core location data with coordinates, vibes array, noise level, ratings, amenities, and operating hours
- `reviews` table: User-generated reviews with ratings, comments, and vibe associations
- Type-safe schema using Drizzle-Zod for validation

**Database Configuration**: Drizzle Kit configured for PostgreSQL with migrations directory. The application is prepared for Neon serverless Postgres (via `@neondatabase/serverless` package) but currently uses in-memory storage.

**Data Model**:
- Vibe types: "Quiet", "Romantic", "Playful", "Foodie", "Hidden Gems"
- Noise levels: "Low", "Medium", "High"
- Purpose tags: "Study", "Date", "Relax", "Work", "Socialize", "Explore"
- Decimal precision for latitude/longitude (10,7)
- Array fields for multi-value attributes (vibes, amenities)

### Authentication and Authorization

**Current State**: No authentication system implemented. The application is designed for public access without user accounts.

**Session Management**: Package `connect-pg-simple` is installed, indicating potential future session-based authentication with PostgreSQL session store.

## External Dependencies

### Third-Party Services

**Planned Integrations**:
- **Map Service**: Architecture includes placeholder MapView component suggesting future integration with mapping API (likely Google Maps or Mapbox based on coordinate data structure)
- **Image Hosting**: Currently uses Unsplash URLs for location images

### Key NPM Packages

**UI Framework**:
- `react` and `react-dom` - Core framework
- `@radix-ui/*` - 20+ primitive component packages for accessible UI
- `tailwindcss` - Utility-first CSS framework
- `class-variance-authority` and `clsx` - Component variant management

**Data & Forms**:
- `@tanstack/react-query` - Server state management
- `react-hook-form` and `@hookform/resolvers` - Form handling
- `zod` and `drizzle-zod` - Schema validation

**Database**:
- `drizzle-orm` - Type-safe ORM
- `drizzle-kit` - Database migrations
- `@neondatabase/serverless` - Neon Postgres driver

**Utilities**:
- `date-fns` - Date manipulation
- `wouter` - Routing
- `cmdk` - Command palette
- `embla-carousel-react` - Carousel component
- `lucide-react` - Icon library

**Development**:
- `vite` - Build tool
- `@vitejs/plugin-react` - React plugin for Vite
- `typescript` and `tsx` - TypeScript tooling
- `@replit/*` - Replit-specific development plugins (cartographer, dev-banner, runtime error modal)

### Build & Deployment

**Build Process**: 
- Client: Vite bundles React app to `dist/public`
- Server: esbuild bundles Express server to `dist` as ESM module
- TypeScript checking via `tsc` without emit

**Scripts**:
- `dev` - Development mode with HMR
- `build` - Production build for both client and server
- `start` - Production server
- `db:push` - Push Drizzle schema changes to database