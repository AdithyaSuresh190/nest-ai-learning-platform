# Project memory

## Product intent & audience

- **NEST** — a neurodivergent-friendly learning platform.
- Four user roles: student, teacher, parent, therapist — each with role-specific pages; shared pages (Profile, Calm Space, Daily Routine, Sleep Companion) available to any signed-in user.
- Students get lessons with story-based content and multiple activity types (memory game, picture matching, quiz, flashcards, puzzle, word recognition); teachers get content generation/lesson management/performance/reports; parents and therapists get linked-student views.
- AI-powered features: chat, "Explain It My Way", "Teach Back" (with AI evaluation), plus text-to-speech.

## Brand personality & voice

- Supportive, calm, accessibility-first product tone appropriate for neurodivergent learners (implied by Calm Space, Sleep Companion, reading aids).

## Visual design & UX direction

- Accessibility is a first-class, app-wide concern via a global `AccessibilityContext` rather than per-page: dyslexia font, adjustable font size, line/word spacing, reading ruler, high contrast mode, text-to-speech, large buttons.
- Role-based routing with guards and automatic redirects; per-role navigation.

## Decisions, constraints & rationale

- Stack: React 18 + TypeScript, Vite, Tailwind CSS, lucide-react icons, React Router v7, Supabase (Postgres, auth, avatar file storage). AI service layer in `src/services/aiService.ts` with `tts.ts` for speech.
- Auth state and roles handled in `src/context/AuthContext.tsx`; Supabase client lives in `src/services/`.
- Mock data services exist as a fallback when backend data is unavailable.
- Lesson content stored as structured data so activities render dynamically.
- Database defined via 5 Supabase migrations: profiles (role, grade level, linked students for parents/therapists), lessons, progress entries, learning insights, teach-back submissions, calm space, daily routine, sleep companion; includes avatar storage policies.
- Pages grouped by role under `src/pages/` (7 student, 5 teacher, 3 parent, 4 therapist).
- Global instructions in `.bolt/prompt` apply (stack conventions, module imports, icon usage).

## Open questions & assumptions

- AI service implementation details (provider, keys, backend proxy) not yet confirmed.
- Whether mock-data fallback should remain in production or be removed once Supabase data is fully populated.