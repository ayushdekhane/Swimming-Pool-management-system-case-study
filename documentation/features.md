# System Features

## Overview

The Chakreshwar Swimming Pool Management System is a web-based operational management application designed to manage swimming pool admissions, customer sessions, group bookings, payments, equipment rentals, inventory, and monthly memberships.

The system provides a centralized dashboard for monitoring daily operations and managing activities through an installable Progressive Web App (PWA).

## 1. Dashboard

The dashboard provides an overview of current swimming pool operations.

**Key capabilities:**
- View active swimming sessions and current occupancy.
- Monitor the number of people currently in the pool.
- Identify sessions approaching their scheduled exit time.
- Monitor overtime sessions.
- Access frequently used operational actions.
- View live operational information.

## 2. Admission and Session Management

The admission module manages individual and group swimming pool entries.

**Key capabilities:**
- Register individual and group admissions.
- Select configured admission packages or custom durations.
- Record full, partial, and pay-on-exit payments.
- Track session entry time and scheduled exit time.
- Monitor active, expiring, overtime, completed, and cancelled sessions.
- Extend existing swimming sessions.
- Process customer checkout.
- Collect outstanding payments during checkout.
- Confirm locker key returns.
- Search and filter sessions by relevant status and payment information.
- View session details and print admission receipts.

## 3. Live Timer and Overtime Management

The timer system monitors swimming sessions using their recorded entry and scheduled exit times.

**Key capabilities:**
- Display live countdown timers in HH:MM:SS format.
- Maintain timer accuracy using persisted session timestamps.
- Continue displaying the correct remaining time after page refreshes or application restarts.
- Highlight sessions approaching their scheduled exit time.
- Display overtime sessions with visual indicators.
- Show a live overtime counter.
- Configure alerts before and after session expiry.
- Configure alert timing and beep counts.
- Configure overtime thresholds and applicable charges.
- Generate audible alerts using the Web Audio API.

## 4. Group Management

The group management module handles admissions involving multiple swimmers.

**Key capabilities:**
- Register group admissions.
- Maintain a group leader and associated swimmer roster.
- Manage package quantities for group admissions.
- Track group session information.
- Use shared timer and checkout workflows.
- Manage associated payments and rental or equipment records.

## 5. Payment Management

The payment module records and tracks financial transactions associated with swimming pool operations.

**Key capabilities:**
- Record cash and online payments.
- Support full and partial payments.
- Track outstanding payment balances.
- Maintain payment references where applicable.
- View payment records through a searchable ledger.
- Account for payments from admissions, lockers, session extensions, rentals, and equipment sales.
- Print payment receipts.
- Export payment information in CSV and Excel formats.

## 6. Reports and Analytics

The reporting module provides operational and financial summaries.

**Key capabilities:**
- View daily and monthly operating reports.
- Monitor revenue and collection information.
- Review monthly membership collections.
- Track customer footfall and operational trends.
- Print reports.
- Export daily reports in CSV format.
- Export monthly reports in Excel format.

## 7. Locker Management

The locker management functionality supports locker allocation and return tracking.

**Key capabilities:**
- Manage locker availability.
- Allocate lockers during admission workflows.
- Apply package-specific locker pricing.
- Check locker availability before allocation.
- Track locker key returns during checkout.

## 8. Equipment and Inventory Management

The inventory module manages equipment and other items available for rental or sale.

**Key capabilities:**
- Add and manage rental and sale items.
- Configure item sizes and prices.
- Maintain total and available stock quantities.
- Attach rentals and equipment sales to individual or group admissions.
- Record issued and returned quantities.
- Support full and partial rental returns.
- Track sold quantities and remaining inventory.

## 9. Monthly Membership Management

The monthly membership module manages recurring swimming and coaching packages.

**Key capabilities:**
- Create and manage monthly packages.
- Configure package pricing.
- Register monthly members.
- Record membership start and expiry dates.
- Track paid, partially paid, and unpaid membership statuses.
- Monitor remaining membership days.
- Edit membership information.
- Remove membership records.
- Generate and print individual membership bills.

## 10. Application Settings

The settings module provides administrative controls for configuring business operations.

**Key capabilities:**
- Manage business details.
- Configure overtime penalties and charges.
- Configure timer and sound alert settings.
- Manage locker settings and pricing.
- Manage rental and sale inventory.
- Configure application date and time settings.
- Access available data export options.
- Perform administrative session cleanup.

## 11. Authentication and Access Control

The application uses Supabase Authentication and database-level security to manage authorized access.

**Key capabilities:**
- Staff sign-in and sign-out.
- Password recovery.
- Authenticated staff sessions.
- Minimum password length of 12 characters.
- Automatic staff session expiry after 30 minutes of inactivity.
- Staff access allowlist for controlling authorized users.
- Separate administrator and staff permissions.
- Administrator-only access to sensitive configuration and management operations.
- Row Level Security (RLS) policies to restrict database access.

## 12. Progressive Web Application (PWA)

The system is developed as an installable Progressive Web Application.

**Key capabilities:**
- Install the application on supported desktop and mobile platforms.
- Access the application through supported browsers.
- Cache static application assets using a service worker.
- Load previously cached static assets where available.

**Data and connectivity limitations:**
- Business records are maintained in the Supabase backend.
- Business records are not stored in browser IndexedDB or CacheStorage.
- Business operations require an active internet connection.
- Database changes are reflected after confirmation from Supabase.
- Offline business operations and offline write synchronization are not supported.

## 13. Receipt and Bill Printing

The application supports printing operational receipts and membership bills.

**Key capabilities:**
- Generate admission receipts.
- Generate monthly membership bills.
- Format receipts for 80mm thermal printers.
- Support variable receipt lengths based on transaction content.
- Provide printable billing information for customer transactions.

## 14. Real-Time Data Updates

Supabase Realtime is used to keep relevant operational information synchronized with the backend.

**Key capabilities:**
- Subscribe to relevant database changes.
- Refresh operational data when subscribed events are received.
- Update relevant dashboard and session information.
- Reflect confirmed backend changes in the application interface.

---

## Feature Summary

| Module | Primary purpose |
|---|---|
| Dashboard | Operational overview |
| Admission & Sessions | Customer entry and session tracking |
| Timer Management | Countdown and overtime monitoring |
| Group Management | Group admissions and checkout |
| Payments | Collections and transaction tracking |
| Reports | Operational and financial summaries |
| Locker Management | Locker allocation and returns |
| Inventory | Equipment rentals and sales |
| Monthly Memberships | Recurring membership management |
| Settings | Business and application configuration |
| Authentication | Staff access and permissions |
| PWA | Installable application experience |
| Printing | Receipts and membership bills |
| Real-Time Updates | Operational data synchronization |