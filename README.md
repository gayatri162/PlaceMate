# PlaceMate

A React + TypeScript + Vite + Supabase learning and placement-preparation platform.

## What's updated

- Refreshed responsive landing page, authentication screens and student dashboard.
- Light/dark theme toggle saved in the browser, so the chosen theme stays after refresh.
- Reworked input styling and explicit input backgrounds/text colours to prevent black/blank-looking fields.
- Course lessons now expand to show short notes, documentation links, YouTube lesson-search links and a practice task.
- Existing Supabase email/password signup, six-digit signup OTP verification, resend OTP, login, profile editing, track loading, progress saving and certificate printing are retained.
- Existing database table names and columns are retained; no SQL migration is required for these UI/resource changes.

## Setup

1. Install Node.js (use a current LTS release).
2. In this project folder run:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env` and fill in your Supabase project values:

   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_or_anon_key
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. For a production build:

   ```bash
   npm run build
   ```

## Supabase checklist

- Keep the `learning_tracks`, `profiles`, and `user_progress` tables and their existing policies.
- The app expects `profiles.id`, `profiles.full_name`, `profiles.college` and `user_progress.user_id`, `track_id`, `completed_topics`, `completed`, `updated_at` as in the existing project.
- For email OTP signup, enable email confirmation and set the Email OTP length to 6 in Supabase Auth settings. The confirmation email template should use `{{ .Token }}`.
- SMTP configuration is managed in the Supabase dashboard, not in this repository.

## Security

The real `.env` file is intentionally not included in this ZIP. Never put a Supabase `service_role` key in a frontend `.env` file. Use only the publishable/anon key in the browser and keep Row Level Security policies enabled.

## Learning resources

The course resource links open official documentation where available and YouTube search pages for video recommendations. They are external resources; PlaceMate does not host video content.

## Updated PlaceMate build
- Install dependencies with `npm install`.
- Copy `.env.example` to `.env` and add your Supabase project URL and publishable key.
- Start locally with `npm run dev`; create a production build with `npm run build`.
- The profile photo, candidate type, phone number and course project URL are saved in this browser's local storage. They are not uploaded to Supabase in this version.
- Course completion requires submitting the required final project link for the three included learning tracks.
- Earned certificates are listed on the dashboard based on completed rows in `user_progress`.
