# Project memory

## Product intent & audience

- **NEST** — a neurodivergent-friendly learning platform.
- Four user roles: student, teacher, parent, therapist — each with role-specific pages; shared pages (Profile, Calm Space, Daily Routine) available to any signed-in user. Sleep Companion was removed at user request (2025 update); its DB tables remain but are unused.
- Students get lessons with story-based content and multiple activity types (memory game, picture matching, quiz, flashcards, puzzle, word recognition); teachers get content generation/lesson management/performance/reports; parents and therapists get linked-student views.
- AI-powered features: chat, "Explain It My Way", "Teach Back" (with AI evaluation), plus text-to-speech.
- User wants NEST usable across devices (phones and laptops) — delivered as an installable PWA.

## Brand personality & voice

- Supportive, calm, accessibility-first product tone appropriate for neurodivergent learners (implied by Calm Space, reading aids).
- Brand: nest-with-egg logo in NEST blue and green; app name/colors aligned to brand in PWA manifest.

## Visual design & UX direction

- Accessibility is a first-class, app-wide concern via a global `AccessibilityContext` rather than per-page: dyslexia font, adjustable font size, line/word spacing, reading ruler, high contrast mode, text-to-speech, large buttons.
- Role-based routing with guards and automatic redirects; per-role navigation.
- PWA UX: standalone full-screen display once installed; offline shell loads instantly with cached content; live data still requires network.

## Decisions, constraints & rationale

- Stack: React 18 + TypeScript, Vite, Tailwind CSS, lucide-react icons, React Router v7, Supabase (Postgres, auth, avatar file storage). AI service layer in `src/services/aiService.ts` with `tts.ts` for speech.
- Auth state and roles handled in `src/context/AuthContext.tsx`; Supabase client lives in `src/services/`.
- Mock data services exist as a fallback when backend data is unavailable.
- Lesson content stored as structured data so activities render dynamically.
- Database via 5 Supabase migrations: profiles (role, grade level, linked students), lessons, progress entries, learning insights, teach-back submissions, calm space, daily routine, (sleep companion tables now orphaned/unused); includes avatar storage policies.
- Pages grouped by role under `src/pages/` (7 student, 5 teacher, 3 parent, 4 therapist).
- **Demo-data visibility fix:** sample lessons/activities were tied to a demo student ID that never matched real accounts, causing empty activities/lessons/progress/teach-back lists. Fixed by making demo content visible to every signed-in student. Therapist pages referencing the demo student may still need verification (offered to user, unconfirmed).
- **PWA:** made installable via manifest + service worker (no native wrappers); icons generated from nest logo; production build verified. Full installability requires secure HTTPS hosting.
- Global instructions in `.bolt/prompt` apply (stack conventions, `@/` imports, lucide icons).

## Open questions & assumptions

- AI service implementation details (provider, keys, backend proxy) not yet confirmed.
- Whether mock/demo-data fallback should remain in production or be removed once Supabase data is fully populated.
- Offline capability is shell-only; richer offline support (cached lessons) unconfirmed.
- User hasn't yet confirmed the activities fix works in the preview (compiles and builds verified only).
- Whether therapist views tied to the demo student populate correctly post-fix.