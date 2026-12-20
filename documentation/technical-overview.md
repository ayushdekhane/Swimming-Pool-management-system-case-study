# Technical Overview

## 1. Introduction

The Chakreshwar Swimming Pool Management System is developed as a browser-based Progressive Web Application (PWA) using React and Vite.

The application follows a client-server architecture in which the frontend handles user interactions and operational workflows, while Supabase provides backend services for authentication, database management, access control, and real-time data synchronization.

The frontend is hosted on Cloudflare Pages, and PostgreSQL is used as the primary database through Supabase.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface development |
| Vite | Frontend development server and build tooling |
| JavaScript | Application functionality and logic |
| Supabase | Backend platform and database services |
| PostgreSQL | Relational database |
| Supabase Auth | Authentication and session management |
| Supabase Row Level Security | Database access control |
| Supabase Realtime | Real-time database event subscriptions |
| Service Worker | Static asset caching for PWA functionality |
| Web Audio API | Browser-generated audible alerts |
| Cloudflare Pages | Frontend hosting and deployment |
| HTML and CSS | Application structure, styling and receipt layouts |

## 3. System Architecture

The system is organized into three primary architectural layers.

### 3.1 Client Layer

The client layer provides access to the application for administrators and staff members.

**Components:**
- Desktop browsers.
- Mobile browsers.
- Installable Progressive Web Application.
- Service worker for static asset caching.

Administrators and staff access the application through supported browsers or an installed PWA.

### 3.2 Frontend Hosting and Application Layer

The frontend layer contains the application interface and operational functionality.

**Components:**
- React for rendering application interfaces.
- Vite for development and production builds.
- Frontend application for operational workflows.
- Supabase JavaScript Client for communication with backend services.
- Cloudflare Pages for frontend hosting and deployment.

The frontend handles admissions, sessions, payments, inventory, memberships, reports and administrative operations.

### 3.3 Backend Services Layer

Supabase provides the backend infrastructure required by the application.

**Components:**
- Supabase Authentication.
- PostgreSQL database.
- Row Level Security policies.
- Staff access allowlist and permission controls.
- Supabase Realtime services.

The backend manages persistent business records, authentication and database-level access restrictions.

## 4. Application Communication Flow

The application follows a browser-based communication model.

1. Cloudflare Pages delivers the frontend application to supported browsers.
2. React renders the operational interface.
3. The Supabase JavaScript Client communicates with Supabase services.
4. Supabase Auth manages authenticated staff sessions.
5. Database requests are processed under the applicable PostgreSQL Row Level Security policies.
6. Supabase returns the database response to the frontend.
7. Relevant Realtime subscriptions allow the application to receive database change events and refresh operational information.

The application does not require a separately deployed Node.js or Express backend server for its documented architecture.

## 5. Database Architecture

PostgreSQL is used to maintain the application's business and operational records.

The database contains the following primary record categories:

| Record / Table | Purpose |
|---|---|
| Customers | Customer information and mobile-based lookup |
| Sessions | Individual and group swimming sessions |
| Payments | Payment transactions and collections |
| Costume Rentals | Rental-related records |
| Equipment | Equipment inventory and sales information |
| Packages | Admission and package configurations |
| Monthly Memberships | Recurring membership records |
| App Settings | Application configuration |
| Operational Settings | Business operation settings |
| Staff Access | Authorized staff access records |

Database indexes support relevant operations such as customer mobile searches, session date filtering and payment lookups.

## 6. Authentication and Authorization

Supabase Authentication manages user authentication and authenticated sessions.

**Authentication functionality:**
- Staff sign-in and sign-out.
- Password recovery.
- Authenticated session management.
- Minimum password length of 12 characters.
- Automatic staff session expiry after 30 minutes of inactivity.

**Authorization functionality:**
- Staff access allowlist.
- Separate administrator and staff permissions.
- Restricted access to administrative settings and sensitive operations.
- PostgreSQL Row Level Security policies for database-level access enforcement.

Database access is restricted according to the authenticated user's applicable permissions.

## 7. Real-Time Data Synchronization

Supabase Realtime provides event-based synchronization for relevant operational records.

The application subscribes to configured database changes and uses received events to refresh relevant operational information.

This supports updates to dashboard and session views without relying exclusively on manual page refreshes.

Real-time updates depend on the applicable subscriptions and database publication configuration.

## 8. Progressive Web Application Architecture

The frontend is configured as an installable Progressive Web Application.

**PWA components:**
- Web application manifest.
- Service worker.
- Static application asset caching.
- Installable browser-based application experience.

The service worker caches static application resources to support the PWA loading experience.

**Business data handling:**
- Business records are maintained in Supabase PostgreSQL.
- Business records and Supabase API responses are not stored in browser CacheStorage or IndexedDB.
- Database operations require an active internet connection.
- Changes are reflected after confirmation from Supabase.
- Offline business operations and offline write synchronization are not supported.

## 9. Receipt Printing Architecture

The application provides printable admission receipts and monthly membership bills.

Receipts are designed for 80mm thermal paper and use layouts that accommodate varying transaction content.

The receipt layout is generated using HTML and CSS and prepared for browser-based printing through the configured printing workflow.

Variable receipt lengths require compatible continuous-roll thermal printing media and appropriate printer configuration.

## 10. Hosting and Deployment

The application frontend is hosted on Cloudflare Pages.

**Deployment components:**
- Cloudflare Pages for frontend hosting.
- GitHub repository for source control and deployment integration.
- Supabase for backend services and persistent database storage.
- Environment variables for frontend-to-Supabase configuration.

The production frontend communicates with the configured Supabase project for authentication and business data operations.

## 11. Technical Design Considerations

The system incorporates the following technical considerations:

- **Centralized data storage:** Business records are maintained in the Supabase backend.
- **Database security:** Row Level Security policies restrict unauthorized database access.
- **Role-based access:** Administrative and staff operations are separated through permission controls.
- **Session management:** Staff sessions have an inactivity-based expiry mechanism.
- **Persistent timers:** Session timestamps are used to calculate countdown and overtime information.
- **PWA support:** Static application resources can be cached by the service worker.
- **Online operations:** Business data operations depend on an active backend connection.
- **Real-time synchronization:** Configured subscriptions support automatic operational data refreshes.
- **Production deployment:** Cloudflare Pages provides the frontend hosting environment.

## 12. Architecture Summary

The application uses a React and Vite frontend hosted on Cloudflare Pages, with Supabase providing authentication, PostgreSQL database services, Row Level Security and Realtime functionality.

This architecture keeps the frontend and backend responsibilities separated while allowing the application to manage swimming pool operations through a centralized, authenticated and database-backed system.