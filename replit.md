# Sentinel Readiness Manager

## Overview
Sentinel Readiness Manager is a tactical, law-enforcement style scheduling and readiness management application. It enables law enforcement agencies to efficiently track and manage personnel availability, on-call shifts, and readiness, aiming to streamline shift management, ensure optimal coverage, and provide a clear overview of personnel deployment. Key capabilities include session-based authentication with role-based access (admin/user), calendar-based shift management, and administrative tools for comprehensive scheduling oversight. UI terminology (v1.8.2): "Users" for groups and "User" for an individual. Internal role enum value is still `officer` in the database/storage layer; only display strings were changed.

## User Preferences
I prefer a system that prioritizes clarity and efficiency.
I appreciate detailed explanations for complex features.
I want to be asked before major architectural changes are made.
I prefer an iterative development approach with regular updates on progress.
Do not make changes to the `server/storage.ts` and `server/db.ts` files without explicit approval.
Authentication uses a dual system: password-based (bcrypt) for admin, device-token (passwordless) for deputies. Do not modify the authentication mechanism without discussion.

## System Architecture

### UI/UX Decisions
The application features a light/dark mode toggle with light/day mode as default, using hunter green accents (#2E5B3F). A consistent color palette is used for various calendar event types (work shifts, on-call eligible, selected on-call, others' on-call, warnings, admin notes). UI components are built with Shadcn/ui, including a role-aware sidebar navigation. Mobile UX is optimized with PWA features, preventing input zoom, and providing touch feedback.

### Technical Implementations
The frontend is built with React, TypeScript, and Vite, using Wouter for routing, Tailwind CSS for styling, TanStack Query for server state management, and React Hook Form with Zod for forms. The backend is an Express.js application with `express-session` and `memorystore` for session management. Data persistence uses PostgreSQL via Drizzle ORM.

### Feature Specifications
-   **Role-Based Access**: Distinguishes 'admin' and 'officer' roles with specific dashboards and navigation.
-   **Calendar Management**: Admins can create and manage multiple calendars, defining shifts, durations, and personnel assignments with seniority.
-   **On-Call Selection**: Officers can select on-call dates based on a selection queue and "picks per turn" configuration. Admins can enable "Open On-Call Mode" allowing any officer to claim available dates.
-   **Personal Event Management**: Officers can add personal events (vacation, training) to their schedule.
-   **Admin Tools**: Comprehensive tools for managing personnel, calendars, on-call duties, and adding date-specific notes. The Manage Calendar card includes sections for Calendar Range, Shift Configuration, and On-Call Settings.
-   **Communication & Collaboration**: Supports on-call swap and transfer request workflows between officers, with push notifications for various alerts and requests. A dedicated history view for swaps and transfers is available for both officers and admins.
-   **Push Notifications**: Web Push API with VAPID authentication for real-time alerts including on-call reminders, personal event reminders, turn-to-pick alerts, and swap/transfer notifications. Admin controls notification settings and can send test/broadcast messages.
-   **Export Capabilities**: Supports PDF export of shift tables and ICS calendar subscription.
-   **Real-time Updates**: Polling is used for near real-time updates.
-   **System Settings**: Super-admin-only page for configuring agency-wide defaults across General, Scheduling, Notifications, and Audit Log tabs. Audit Log includes free-text search and pagination.
-   **Roles (v1.8.0)**: Three-tier model — `super_admin` (sole owner, mstoltz), `admin` (regular admin scoped to their own officers + owned/granted calendars), `officer`. Super-admin-only routes: System Settings writes, audit log, broadcast, reset/wipe, and admin lifecycle. New `calendarAdminAccess` table powers grant/request workflow. Admin Management page (super-admin only) handles admin lifecycle and calendar assignments.
-   **Admin Access Controls (v1.8.2)**: From Admin Management, super admin can (a) generate the initial setup link for any new admin (existing flow), (b) generate a fresh password-reset link for any admin who already set up via `POST /api/users/:id/reset-password-token` (Send Reset Link button), and (c) revoke any admin's access via `POST /api/users/:id/reset-account` (Revoke button + confirm dialog). Revoke clears `password`, `passwordSet`, all setup tokens, and all device tokens; the admin's role, owned/granted calendars, and audit history are preserved. Re-enable by clicking Setup Link again. Server-side guards in `reset-account`: super_admin account can never be revoked, no one can revoke their own account, and only super_admin can revoke an admin (regular admins can still reset their own users). 2FA was scoped out (no email service connected); not implemented.
-   **Super Admin Password (v1.8.2)**: No password is hardcoded. `server/seed-production.ts` reads `process.env.SUPER_ADMIN_INITIAL_PASSWORD` (Replit secret). If set (≥8 chars), mstoltz's password is bcrypt-synced to it on every server startup (idempotent — only writes when the value changes), so updating the secret + restarting rotates the password. On a fresh install with no secret, a random one-time password is generated and logged once. The previous hardcoded `"sentinel-temp-2026"` fallback is removed.
-   **Pagination + Search (v1.8.0, expanded v1.8.1)**: Reusable `<DataPagination>` (with page-size selector + First/Prev/Next/Last) and `<SearchInput>` primitives in `client/src/components/`. Applied to Active Officers list (Manage Personnel), Activity Log (System Settings), admin dashboard calendar list (search + pagination, v1.8.1), and Admin Management (admin list with search + pagination, calendar-access picker with search by name/shift type/rotation, v1.8.1).
-   **Officer Dashboard (v1.7.0 IA)**: Action-first layout with a single dashboard-level **Action Center** card (above all calendar cards in `DeputyDashboard`) that aggregates everything needing attention across every assigned calendar — "Your turn to pick" CTA per calendar (when it's the officer's turn and open-on-call mode is off), pending swap requests with inline Accept/Decline, pending transfer requests with inline Accept/Decline. The card hides entirely when there's nothing to act on. Each per-calendar card shows the "Anyone can pick — open on-call is on" amber banner when global open mode is active and uses **3 tabs** (Schedule = Whose Turn queue + Your On-Call Dates with Confirm; Events = segmented Mine/Team toggle; History = calendar-scoped swap/transfer history). The standalone Picks tab and Picks mobile-nav item are removed. Officer sidebar: My Schedule / History / Help. Mobile bottom nav (officer): Dashboard / Calendar / History. Legacy hash routes (`#picks`, `#queue`, `#my`, `#team`) resolve gracefully. Stable test IDs preserved on Action Center buttons: `button-accept-swap-${id}`, `button-decline-swap-${id}`, `button-accept-transfer-${id}`, `button-decline-transfer-${id}`, plus `tab-swap-history` on the History tab.
-   **Public On-Call Share Link**: Admins can generate a public, read-only share link and QR code for calendars, displaying only on-call officer names and dates without personal or sensitive information. Heading shows just the calendar name; each on-call cell is prefixed with an "On Call" label; today is highlighted; viewers can navigate Prev/Next across the entire shift date range; the page auto-refreshes every 15 seconds so swaps and new picks appear in near real time.
-   **Swap/Transfer Badges on Calendar**: When an on-call swap or transfer is accepted, the affected dates show a small subline ("Swapped with {Name}" or "Transferred from {Name}") under the current owner's name on both officer and admin calendar views. Powered by `/api/calendars/:id/swaps/history?status=accepted`, which returns accepted swaps to all officers assigned to the calendar (pending/declined remain scoped to the involved deputies for privacy).
-   **Calendar Cell Display**: Officer names and event descriptions wrap on calendar cells, and date-detail modals provide full event notes.
-   **Selection Window (v1.8.1)**: Per-calendar lockable cutoff date (`calendars.selectionWindowEnabled` + `selectionWindowCutoff`). Admins toggle on the calendar's On-Call tab. Server enforces the lock on on-call pick, swap request, transfer request, admin assign-oncall, and personal-event create (officer + admin). Owner names still render past the cutoff; a small lock icon overlays locked cells in FullCalendar. Endpoint: `PATCH /api/calendars/:id/selection-window` (admin owns or super admin).
-   **Calendar Restore Points (v1.8.1)**: New `calendarSnapshots` table (`calendarId`, `takenAt`, `takenByUserId`, `reason`, `payload jsonb`). Server auto-captures a snapshot before `deleteCalendar`, `shrink`, and `resetQueue`, plus an extra "before_restore" snapshot before any restore. Super admin can also create on-demand snapshots and restore any saved point. Snapshot payload contains the calendar row + assignments + shifts + on-call selections + personal events + admin notes + swap requests; `restoreCalendarSnapshot` wipes the calendar's scoped data and re-inserts from the payload preserving original IDs. Retention: last 50 per calendar + everything from the past 30 days. Endpoints (super-admin only): `GET /api/calendars/:id/snapshots`, `POST /api/calendars/:id/snapshots`, `POST /api/snapshots/:id/restore`.

### System Design Choices
-   **Authentication**: Dual system with password-based for admin (forced password change on first login) and passwordless device-token for officers. Admin can manage and revoke device access.
-   **Data Storage**: PostgreSQL database with Drizzle ORM.
-   **Modularity**: Separation of frontend and backend services with a shared schema.
-   **Scalability**: Designed with database-backed storage and a modular frontend for future growth.

## External Dependencies

-   **PostgreSQL**: Primary database.
-   **Neon**: Managed PostgreSQL service.
-   **React**: Frontend library.
-   **TypeScript**: Type safety.
-   **Vite**: Frontend build tool.
-   **Wouter**: React routing.
-   **Tailwind CSS**: Styling.
-   **TanStack Query**: Server state management.
-   **React Hook Form**: Form management.
-   **Zod**: Schema validation.
-   **Shadcn/ui**: UI components.
-   **Node.js**: Backend runtime.
-   **Express.js**: Backend framework.
-   **express-session**: Session management.
-   **memorystore**: Session store.
-   **Drizzle ORM**: PostgreSQL ORM.
-   **jsPDF**: PDF generation.
-   **jspdf-autotable**: jsPDF table plugin.
-   **ical-generator**: iCalendar generation.
-   **web-push**: Web Push notifications.