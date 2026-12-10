# GymOS — Complete Gym Management ERP

**GymOS** is a browser-based Gym Management ERP web application built with **HTML5, CSS3, Vanilla JavaScript, LocalStorage, IndexedDB, Chart.js, and Lucide Icons**. It provides a centralized operations platform for gym owners, administrators, receptionists, trainers, accountants, and members—alongside a connected public gym website and mobile-friendly member portal.

---

## Project Structure

- `index.html` — Public-facing gym website (Home, About, Facilities, live Plans & Trainers, Gallery, Testimonials, Trial & Join Now enquiry forms).
- `login.html` — Demonstration role-based login screen (Administrator, Receptionist, Trainer, Accountant, Student / Member).
- `dashboard.html` — Real-time Administrative & Role-adapted Dashboard (14 live KPIs + 8 Chart.js visualizations + quick actions).
- `members.html` — Student/Member directory, full registration form, duplicate prevention, CSV import/export, filters & printable ID cards.
- `member-profile.html` — Individual member 10-tab profile (Personal Info, Memberships, Attendance, Payments, Pending Fees, Trainer, Workout, Diet, Progress, Notes & Audit Log).
- `memberships.html` — 9 default plans + unlimited custom plans, renewals, upgrades/downgrades, freeze/resume (auto-extending expiry), cancellations & 1/3/7/15/30-day reminders.
- `attendance.html` — QR code camera/scanner check-in, Member ID & manual check-in/out, duplicate open session guard, expired/frozen override with reason, monthly calendar, peak hours & absentee tracking.
- `billing.html` — Invoices, full/partial/advance/split payments, pending fee collection, printable A4 & 80mm thermal receipts (with `REPRINTED` label), and adjustment/refund ledger.
- `trainers.html` — Trainer profiles, attendance, member assignment/reassignment, salary payouts & performance overview.
- `workouts.html` — Reusable workout templates, Mon–Sun weekly schedules, completion logging & lift progress charts.
- `diets.html` — 8-meal category nutrition plans, automatic macro calculations, templates, print & CSV export.
- `progress.html` — Body weight, height, BMI screening, body measurements, progress photos, initial-vs-current comparison & charts.
- `batches.html` — Custom workout batches, daily & weekly calendar views, trainer conflict detection, capacity warnings & student transfers.
- `equipment.html` — Equipment registry, maintenance alerts, repair history & gym retail products/sales.
- `expenses.html` — Categorized expenses, receipt uploads, collected cash revenue vs expenses & net profit.
- `enquiries.html` — Lead CRM pipeline with follow-ups, conversion metrics & 1-click convert to registered member.
- `notifications.html` — Centralized alert hub with category filters, WhatsApp click-to-chat links & copyable SMS/Email templates.
- `reports.html` — 14 live reports with 7 date filter presets, CSV export & browser print/PDF.
- `settings.html` — Gym branding, INR/tax/invoice rules, theme toggle, JSON full backup/restore & demo dataset controls.
- `member-portal.html` — Mobile-friendly member portal with digital ID card, personal QR code, workout logging, diet, attendance calendar, read-only receipts & renewal requests.
- `css/` — Shared (`styles.css`) and public/login (`public.css`) stylesheets.
- `js/` — Utilities (`utils.js`), pure-JS QR generator (`qr.js`), seed dataset (`seed.js`), IndexedDB/LocalStorage layer (`db.js`), auth (`auth.js`), notifications (`notifications-engine.js`), UI components (`components.js`), app shell (`layout.js`), and `pages/` controllers.
- `assets/` — Brand logo (`logo.svg`).

---

## How to Run Locally

Because IndexedDB, ES/script loading, and browser storage behave most reliably over HTTP rather than `file://`, serve the project using a local HTTP server:

```bash
cd /Users/yaxit/.gemini/antigravity/scratch/GymOS
python3 -m http.server 8080
```

Then open in your browser:
- Public Website: `http://localhost:8080/index.html`
- Login / Role Switcher: `http://localhost:8080/login.html`
- Admin Dashboard: `http://localhost:8080/dashboard.html`

---

## Data Persistence & Backend Migration Architecture

- **LocalStorage** stores lightweight application settings (`gymos_settings_v1`), demonstration session state (`gymos_session_v1`), UI preferences (`gymos_ui_v1`), and initialization metadata (`gymos_meta_v1`).
- **IndexedDB** (`GymOS_ERP_DB`) stores all 24 relational collections (`members`, `membershipPlans`, `memberships`, `attendance`, `payments`, `invoices`, `trainers`, `workoutPlans`, `workoutLogs`, `dietPlans`, `healthMeasurements`, `batches`, `equipment`, `products`, `productSales`, `expenses`, `enquiries`, `notifications`, `users`, `activityLogs`, etc.) along with uploaded DataURL photographs and receipts.
- Every collection operation (`list`, `getById`, `insert`, `update`, `upsert`, `remove`) is abstracted through `window.GymDB` in `js/db.js`, allowing a future REST/GraphQL backend adapter to replace IndexedDB without redesigning the UI modules.
- **Backup & Restore:** Export all records + settings to JSON and restore them with schema validation from **Settings → Backup & Restore**.

---

## Known Limitations (Browser-Only Edition)

1. **Single-Browser Storage:** All records live inside the current browser's IndexedDB and LocalStorage. Enquiries submitted on `index.html` appear in `enquiries.html` in the same browser, whereas sharing data across multiple devices requires a backend database and API.
2. **Demonstration Role Security:** Role-based login and navigation (`login.html` and `js/auth.js`) are client-side demonstrations only and do not provide production authentication or server-side authorization.
3. **Manual Reminder Messaging:** Without a server-side WhatsApp/SMS/SMTP API integration, notifications generate `wa.me` click-to-chat links and copyable SMS/Email drafts for manual dispatch.
4. **Health & Nutrition Disclaimers:** BMI values are displayed strictly as general screening metrics, and nutrition plans represent dietary estimates—not medical diagnoses or clinical prescriptions.
5. **External CDN Assets:** Chart.js, Lucide Icons, and Google Fonts (`Inter`) load from public CDNs when online; core layout and QR generation work offline.
