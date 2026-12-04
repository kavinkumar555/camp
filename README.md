# CampusLearner — College Academic ERP

A production-grade, role-based college Learner Portal built with React 18, TypeScript (strict mode), Vite, Tailwind CSS, Framer Motion, TanStack Query, and Supabase (Postgres, Auth, RLS, Realtime, Edge Functions).

## Features & Role Homes

| Role | Demo User ID | Password | Default Home |
| --- | --- | --- | --- |
| **STUDENT** (Hostel) | `STU2026001` | `Demo@2026` | `/schedule` |
| **STUDENT** (Day Scholar) | `STU2026002` | `Demo@2026` | `/schedule` |
| **STAFF / MENTOR** | `STF2026001` | `Demo@2026` | `/staff/classes` |
| **MENTOR / STAFF** | `MNT2026001` | `Demo@2026` | `/mentees` |
| **APPROVER** | `APR2026001` | `Demo@2026` | `/approvals` |
| **PRINCIPAL** | `PRI2026001` | `Demo@2026` | `/principal` |
| **ADMIN** | `ADM2026001` | `Demo@2026` | `/admin` |

> **Security Note:** All seed names, User IDs, phone numbers, and emails are strictly synthetic. Login maps User ID to `userid@portal.local` inside the `login-by-userid` Edge Function so users never see an email.

## Local Setup

```bash
npm install
npm run dev
```

Run tests, linter, and production build:

```bash
npm test
npm run lint
npm run build
```

## Supabase Deployment

1. Create a Supabase project and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `.env` (copy `.env.example`).
2. Run the SQL migrations in order:
   - `supabase/migrations/001_schema.sql`
   - `supabase/migrations/002_rls.sql`
   - `supabase/migrations/003_functions.sql`
3. Deploy the Edge Function:
   ```bash
   supabase functions deploy login-by-userid
   ```

## Demo Script Per Role

1. **Staff (`STF2026001`)**: Open Today's Classes -> Click **Generate IN OTP** (projector mode & countdown ring appear) -> Check-in Morning/Evening staff attendance.
2. **Student (`STU2026001`)**: Open Schedule -> Click **VIEW ATTENDANCE** on today's first class -> Enter the 6-digit IN OTP -> Wait/switch to Staff to **Approve IN** -> Submit Class Feedback (stars + comment) -> Switch to Staff to **Enable / Generate OUT OTP** -> Enter OUT OTP -> Staff **Approve OUT** -> Observe green timeline + **ATTENDANCE RECORDED** + confetti.
3. **Hostel vs Non-Hostel Workflow**: Log in as `STU2026001` (Hostel) and submit a leave request — tracker includes `HOSTEL MENTOR`. Log in as `STU2026002` (Day Scholar) — `HOSTEL MENTOR` is automatically skipped.
4. **Restrictions**: Log in as `ADM2026001` -> Restrictions tab -> Restrict `STU2026002` -> Try submitting OTP as `STU2026002` (blocked) -> Raise `Attendance Restriction Release Request` -> Approve via `PRI2026001` -> OTP unlocks.
5. **Bookings & Demo Time Control**: As `ADM2026001` -> Rules & Demo Time -> Click **Jump to 7:05 PM Today** -> Log in as `STU2026001` -> Open Bookings -> Book a slot -> Appears as `EVENT` card on Schedule.
6. **Rewards & Week-Off**: Open My Reward Points / Services -> Redeem 200 pts for Leave or 100 pts for Extra OD; test week-off day rule in Settings.

## QA Checklist

- [x] Each of the 6 roles logs in from `/login` and lands on its role home.
- [x] Role-based route guards return `403` if a student navigates to `/staff/classes`, `/admin`, `/principal`, `/mentees`, or `/approvals`.
- [x] `IN OTP -> approval -> feedback -> OUT OTP -> approval -> ATTENDANCE RECORDED` strictly enforced in order.
- [x] Wrong OTP triggers horizontal shake + vibrate; 5 wrong tries lock for 5 minutes and notify staff; expired OTP is rejected.
- [x] Hostel student workflow chain includes `HOSTEL_MENTOR`; non-hostel skips it.
- [x] Attendance restriction blocks OTP entry until a Release request is approved.
- [x] Bookings enforce capacity, open at 7:00 PM IST, and show `Cancellation Closed` after cut-off.
- [x] 200 points redeem 1 leave; 100 points redeem 1 extra OD; non-week-off leave deducts 5 points.
- [x] `prefers-reduced-motion` disables motion transforms globally via `<MotionConfig reducedMotion="user">` and CSS media query.
- [x] TypeScript strict mode (`tsc -b`), ESLint/oxlint, Vitest unit tests, and Vite production build pass cleanly.
