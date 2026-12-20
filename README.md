# Chakreshwar Swimming Pool Management System

A digital operations management system built for **Chakreshwar Swimming Pool & Water Park** to manage admissions, swimming sessions, group bookings, payments, equipment rentals, monthly memberships and daily operations.

The application combines real-time session tracking, operational dashboards, payment management and reporting in an installable Progressive Web App (PWA).

> **Project Type:** Client Project  
> **Industry:** Swimming Pool & Recreation Management  
> **Developed by:** AYUKAM Digital  
> **Application:** Progressive Web App (PWA)  
> **Source Code:** Private and proprietary

---

## Project Overview

The Chakreshwar Swimming Pool Management System is a custom-built application designed to manage the operational activities of a swimming pool facility.

The system brings multiple operational workflows into one application, allowing authorized staff to manage swimmer admissions, monitor active sessions, handle payments, allocate lockers, track equipment rentals and maintain monthly memberships.

It also provides real-time session countdowns, overtime alerts, operational reports and receipt generation to support day-to-day management.

The application is installable on supported devices and uses Supabase for authentication, database operations and real-time data synchronization.

## Project Objectives

The main objectives of the project were to:

- Centralize swimming pool admission and session management.
- Support both individual and group admissions.
- Track session durations and automatically identify expiring and overtime sessions.
- Manage admission charges, partial payments and outstanding balances.
- Organize locker allocation and equipment rentals.
- Maintain monthly membership records.
- Provide operational dashboards and revenue reports.
- Generate printable receipts and membership bills.
- Implement controlled access for administrators and staff.

## Key Features

### 1. Operational Dashboard

A centralized dashboard provides an overview of current swimming pool operations.

- Live pool occupancy.
- Active swimming sessions.
- Number of people currently in the pool.
- Expiring and overtime session alerts.
- Quick access to frequently used operations.

### 2. Admission & Session Management

Manage individual and group swimmer admissions with configurable packages and session durations.

- Register individual swimmers and groups.
- Select predefined or custom-duration admission packages.
- Support full, partial and on-exit payments.
- Track active, expiring, overtime, completed and cancelled sessions.
- Extend active sessions.
- Complete checkout and collect outstanding balances.
- Confirm locker-key returns during checkout.
- Search and filter sessions by status and payment.
- Print admission receipts.

### 3. Real-Time Timer & Alert System

A session tracking system that calculates countdowns using persisted entry and scheduled exit timestamps.

- Live HH:MM:SS countdowns.
- Timer continuity after browser refreshes and device restarts.
- Configurable alerts before and after session expiry.
- Custom alert names and beep counts.
- Visual overtime indicators.
- Live overtime duration counters.
- Configurable audible overtime alarms.

### 4. Group Management

Manage group admissions under a common group leader.

- Register groups.
- Assign package quantities to swimmers.
- Maintain individual swimmer rosters.
- Manage shared group timers.
- Track group admission and checkout.
- Manage associated rental and sale records.

### 5. Payment Management

Maintain payment records and monitor collections across operational activities.

- Record cash and online payments.
- Maintain online payment references.
- Support full and partial payments.
- Track outstanding balances.
- Search the payment ledger.
- Account for admission, lockers, extensions, rentals and equipment sales.
- Print payment receipts.
- Export payment data to CSV or Excel.

### 6. Locker Management

Manage locker allocation during swimmer admissions.

- Allocate lockers to swimmers.
- Configure package-specific locker pricing.
- Check locker availability.
- Confirm locker-key returns during checkout.

### 7. Equipment & Inventory Management

Manage equipment available for rental and sale.

- Configure rental and sale items.
- Maintain equipment sizes and pricing.
- Track total and available stock.
- Attach equipment rentals or sales to individual and group admissions.
- Process full and partial rental returns.
- Track issued, returned and sold quantities.

### 8. Monthly Membership Management

Manage monthly swimming and coaching memberships.

- Configure monthly packages.
- Register members with start and expiry dates.
- Track paid, partially paid and unpaid memberships.
- Monitor membership status and remaining days.
- Update package pricing.
- Print individual membership bills.

### 9. Reports & Analytics

Provide operational and financial information through reporting tools.

- Daily and monthly operational reports.
- Revenue breakdowns.
- Membership collection reports.
- Swimmer footfall and operational trends.
- Printable reports.
- Daily CSV exports.
- Monthly Excel exports.

### 10. Business Settings

Administrative controls for managing application configuration.

- Business details.
- Overtime penalty thresholds and charges.
- Timer and sound alert configurations.
- Locker configuration.
- Rental and sale inventory.
- Date and time preferences.
- Data exports.
- Administrative session cleanup.

---

## Application Screenshots

The following screenshots demonstrate the major modules of the application.

| Module | Screenshot |
|---|---|
| Dashboard | `screenshots/dashboard.png` |
| Session Management | `screenshots/session-management.png` |
| Group Management | `screenshots/group-management.png` |
| Payment Management | `screenshots/payment-management.png` |
| Reports | `screenshots/reports.png` |
| Equipment & Inventory | `screenshots/inventory-management.png` |
| Monthly Memberships | `screenshots/monthly-memberships.png` |
| Business Settings | `screenshots/settings.png` |

---

## Technical Architecture

The application uses a React-based frontend connected to Supabase services for authentication, database operations and real-time updates.

### Architecture Overview

### Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| Vite | Development and build tooling |
| Supabase | Backend platform |
| PostgreSQL | Relational database |
| Supabase Authentication | Staff authentication |
| Supabase Row Level Security | Database-level access control |
| Supabase Realtime | Live operational data synchronization |
| Progressive Web App | Installable application experience |
| Cloudflare Pages | Application deployment |

### Database & Data Management

The application uses Supabase PostgreSQL to maintain business and operational records.

The documented database structure includes:

- Customers
- Sessions
- Payments
- Costume rentals
- Equipment
- Packages
- Monthly memberships
- Application settings
- Operational settings
- Staff access records

Database indexes support operations such as mobile-number searches, session date filtering and payment ledger lookups.

### Real-Time Synchronization

Supabase Realtime is used to refresh operational data for authenticated staff when the required database publication and subscriptions are configured.

Application changes are reflected only after the database confirms the operation.

---

## Security & Access Control

Security was considered at both the application and database levels.

### Authentication

- Staff authentication through Supabase Auth.
- Sign-in, sign-out and password recovery.
- Minimum password length of 12 characters.
- Staff sessions expire after 30 minutes of inactivity.

### Role-Based Access Control

The application uses a database-controlled staff access allowlist.

- Authorized staff accounts can access operational workflows.
- Administrators can access business settings and manage package pricing and inventory.
- Supabase Row Level Security policies restrict database operations according to access permissions.

### Data Protection

- Only public Supabase client credentials are used in the frontend.
- Service-role credentials are not bundled into the frontend application.
- Supabase records and API responses are not stored in browser CacheStorage or IndexedDB.
- Authentication tokens and user credentials are not cached in browser CacheStorage.
- Business operations require an authenticated staff account and an active internet connection.

---

## Progressive Web App (PWA)

The application is packaged as an installable Progressive Web App.

Supported installation options include:

- Android devices using Chrome or Edge.
- Windows desktop using Chrome or Edge.
- iPhone and iPad using Safari's Add to Home Screen feature.

### Online-Only Business Data

The PWA uses service-worker caching for static application files only.

Business records are not stored in IndexedDB or browser CacheStorage. Reading and writing business records requires an active connection and authenticated staff access.

The application does not queue business operations for later synchronization when offline.

This design keeps operational records dependent on server-confirmed database operations rather than maintaining a separate offline copy.

---

## Receipt Printing

The application supports admission receipts and monthly membership bills formatted for 80mm thermal paper.

The receipt layout supports variable content and length.

For correct variable-length printing, the printer driver must support 80mm roll or continuous media with automatic feeding or cutting.

The final print output depends on the printer driver, paper configuration and browser print settings.

---

## Deployment & Infrastructure

The application is deployed using **Cloudflare Pages**, with Supabase providing backend services.

### Deployment Components

| Component | Platform |
|---|---|
| Frontend hosting | Cloudflare Pages |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Real-time updates | Supabase Realtime |
| Application source management | Git |

The application uses environment variables to configure the Supabase project connection.

Production deployment includes frontend build configuration, SPA routing and PWA cache-control settings.

---

## Engineering Considerations

Some of the important engineering requirements addressed in this project include:

**Persistent session timing**

Session countdowns are calculated from persisted timestamps rather than relying only on a continuously running browser timer. This allows the displayed timer to remain consistent after refreshes or device restarts.

**Controlled operational access**

Authentication is combined with database-level Row Level Security and staff access records to restrict operational and administrative permissions.

**Server-confirmed business operations**

Business records are not maintained as an offline queue. Operations require an active connection, and application changes are reflected after database confirmation.

**Integrated operational workflows**

Admissions, session tracking, payments, lockers, equipment rentals and memberships are connected within the same management application.

**Variable-length receipt printing**

Receipt layouts are designed for 80mm thermal paper, with the final paper length dependent on the printer's roll or continuous-media configuration.

---

## Development Process

The project followed an end-to-end client development workflow.

1. **Requirement Understanding** – Understanding the operational requirements and expected application workflows.
2. **Analysis & Planning** – Organizing the required modules and defining their functionality.
3. **Database Design** – Structuring business records, relationships, indexes and access policies.
4. **Frontend Development** – Building the application interface and operational pages.
5. **Backend Integration** – Connecting Supabase database operations, authentication and real-time functionality.
6. **Security Implementation** – Implementing staff access controls and database-level permissions.
7. **Testing & Validation** – Validating the implemented workflows and application behavior.
8. **Deployment & Handover** – Deploying the application and delivering the completed system to the client.

---

## Project Scope

The delivered application covers the following operational areas:

- Swimming pool admissions.
- Individual and group session management.
- Real-time session monitoring.
- Payment and collection management.
- Locker allocation.
- Equipment rental and sales.
- Monthly memberships.
- Operational reporting.
- Staff authentication and administrative controls.
- PWA installation and thermal receipt printing.

---

## Source Code & Confidentiality

This repository is a public-facing project case study created to demonstrate the application's functionality, technical architecture and development scope.

The actual application source code is maintained separately because the software was developed as a private and proprietary client project.

This repository does not contain:

- Private application source code.
- Supabase service-role credentials.
- Environment files or authentication secrets.
- Customer personal information.
- Private business records or database backups.

---

## Project Credits

**Client:** Chakreshwar Swimming Pool & Water Park  
**Development:** AYUKAM Digital

This project represents the development and delivery of a custom operational management system for a real-world business.

---

*© AYUKAM Digital. The application is private and proprietary software developed for Chakreshwar Swimming Pool & Water Park.*