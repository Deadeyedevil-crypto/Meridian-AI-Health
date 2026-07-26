[AGENTS.md](https://github.com/user-attachments/files/30389137/AGENTS.md)
# Codex Build Brief — Meridian

**How to use this:** Save this file as `AGENTS.md` in the root of a new empty repo before you start, or paste it as your first task in the Codex app/CLI pointed at an empty project. Codex works best with a clear objective, explicit tech decisions (so it doesn't guess and drift), and a phased build order it can work through and self-test as it goes. This brief is written that way on purpose — let it work through the phases in order rather than asking for everything in one giant pass.

---

## 1. Project Overview

**Meridian** is a private, invite-only AI health and performance concierge app for high-net-worth individuals. It generates a personalized training and nutrition plan across three goal-modes (fat loss, muscle building, MMA-style explosive/athletic training), adapts using wearable and travel context, and bridges AI recommendations to the user's real-world support staff — specifically by generating exact recipe/prep cards a private chef can follow.

This build is the **engineering foundation**, not a throwaway demo — architect it so a real development team could extend it into production. Prioritize clean structure, typed code, and a real (test-mode) payment and auth system over visual polish. A separate, more visually finished prototype already exists (built in a no-code tool) for investor demos — this build's job is to be the credible, extensible backend and app structure behind that vision.

## 2. Tech Stack (decided — don't re-litigate these choices)

- **Framework:** Next.js 14+ (App Router), TypeScript throughout
- **Styling:** Tailwind CSS
- **Database:** PostgreSQL, accessed via Prisma ORM
- **Auth:** Auth.js (NextAuth) — email/password + Google and Apple OAuth providers, gated behind invite-code verification (see data model)
- **Payments:** Stripe, **test mode**, using Stripe Checkout or Payment Element for subscription billing (3 tiers — see Section 5)
- **Hosting target:** Vercel-compatible (use environment variables for all secrets, no hardcoded keys)
- **Testing:** Include basic unit tests for core business logic (macro calculation, invite-code validation, subscription state) and at least smoke-level integration tests for the auth and payment flows
- Responsive design — this should work well as a mobile-web experience even though it's a web app, since that's how it'll be reviewed initially

If any of these choices conflict with something you discover mid-build, flag it clearly in your output rather than silently switching stacks.

## 3. Data Model

Set this up as the initial Prisma schema before building features on top of it:

```
User: id, name, email, passwordHash (nullable if OAuth), authProvider, createdAt, householdId (nullable), role (member/admin)
Household: id, primaryUserId, planTier
InviteCode: id, code (unique), createdByUserId (nullable for admin-seeded codes), usedByUserId (nullable), maxUses, useCount, status
Profile: userId, height, weight, age, sex, activityLevel, injuryNotes (text), dietaryPreferences (string array), allergies (string array), hasPrivateChef (bool), chefLanguage
Goal: userId, primaryGoalMode (enum: FAT_LOSS, MUSCLE_BUILDING, MMA_EXPLOSIVE), targetMetrics (json)
WearableConnection: userId, provider (enum: APPLE_HEALTH, GOOGLE_FIT, WHOOP, OURA, ULTRAHUMAN), status (enum: CONNECTED, PENDING, NOT_AVAILABLE), lastSyncedAt
WorkoutPlan: id, userId, weekStartDate, goalMode
WorkoutSession: id, planId, dayOfWeek, completed (bool)
SessionExercise: id, sessionId, exerciseId, sets, reps, restSeconds, orderIndex
Exercise: id, name, category, muscleGroup, videoUrl (nullable)
NutritionTarget: userId, date, calories, proteinG, carbsG, fatG
MealLog: id, userId, timestamp, source (enum: PHOTO, MANUAL, MENU_SCAN), estimatedCalories, estimatedProteinG, estimatedCarbsG, estimatedFatG, photoUrl (nullable)
ChefRecipeCard: id, userId, mealLogId (nullable), ingredients (json array of {name, quantity, unit}), steps (string array), language, generatedAt
TravelItinerary: id, userId, city, country, timezone, startDate, endDate
CityDiningRecommendation: id, city, restaurantName, cuisineType, macroFitNotes — seed this table with real sample data for at least London, Dubai, New York, Singapore, and Mumbai
ConciergeMessage: id, userId, sender (enum: USER, AI, HUMAN), message, timestamp, escalated (bool)
Subscription: id, householdId, tier (enum: INDIVIDUAL, FAMILY, CONCIERGE_PLUS), status, stripeCustomerId, stripeSubscriptionId
```

Add sensible indexes (userId foreign keys, email uniqueness, invite code uniqueness) and cascading deletes where it makes sense (e.g., deleting a user's household shouldn't orphan records).

## 4. Access & Auth Flow

1. Public landing page: brief description + "Enter Invite Code" field. No public sign-up route exists.
2. Valid invite code → sign-up form (name, email, password, or Google/Apple OAuth) → on success, mark the invite code as used, create the User + empty Household, redirect to onboarding.
3. Invalid/used/expired code → clear error state, no account creation possible.
4. Logged-in users skip straight to the dashboard; unauthenticated users are redirected to the invite-code gate for any protected route.
5. Seed the database with a handful of valid demo invite codes as part of your seed script so this is testable immediately after setup.
6. After first login, a "Refer" section under settings lets a user generate up to 3 invite codes tied to their account (real DB writes, not mocked — this is the one no-code prototype feature that's worth making fully real here, since it's simple relational logic).

## 5. Feature Build Order (work through these phases in sequence)

**Phase 1 — Foundation**
- Prisma schema + migrations + seed script (demo invite codes, exercise library with ~40 exercises across the three goal modes, ~5 cities of dining data)
- Auth flow end to end (invite gate → signup/login → protected routes)
- Base layout, navigation, and design system tokens (dark theme, minimal, no gamification — see Section 6)

**Phase 2 — Core Product Loop**
- Onboarding flow (goal mode, stats, dietary prefs, chef toggle + language, wearable connect screen — Apple Health/Google Fit can show a real permission-request UI pattern even if the underlying data pull is stubbed with realistic mock values for now; Whoop/Oura/Ultrahuman should be clearly marked "Coming Soon" with no functional connect button, since those require partner API approval this prototype doesn't have)
- Dashboard with today's workout + macro summary + mock readiness score
- Workout plan CRUD + weekly view + session completion tracking
- Nutrition targets + meal logging (manual entry fully functional; photo-based estimation can call a placeholder function that returns plausible mock macro values for now — leave a clear `// TODO: wire real vision model here` comment)

**Phase 3 — Differentiated Features**
- Chef recipe card generation: given a meal target and dietary profile, generate a structured ingredient list + prep steps (a templated/rule-based generator is fine for this phase — clearly commented as a placeholder for a real LLM call later) and render it as a clean, printable card component
- Travel Mode: itinerary CRUD, city-based plan adjustment logic (timezone shift, "hotel gym" equipment substitution ruleset), and the seeded CityDiningRecommendation data surfaced per city
- Menu scan flow: reuse the same photo-upload pattern as meal logging, same mock-estimation placeholder approach
- Concierge chat: a simple message thread UI with a stubbed AI-response function (clearly commented `// TODO: wire real LLM here`) and a "Request specialist" action that writes an `escalated: true` message and shows a confirmation state

**Phase 4 — Payments & Household**
- Stripe test-mode integration: 3 subscription tiers (Individual / Family / Concierge+), Checkout session creation, webhook handler to update Subscription status on successful payment, a billing management page using the Stripe customer portal
- Household member management (add/remove family members, each with their own Goal + Profile + NutritionTarget records, linked via householdId)

**Phase 5 — Polish & Tests**
- Unit tests for: macro target calculation logic, invite code validation, Stripe webhook handler logic
- Basic responsive QA pass
- README with setup instructions (env vars needed, how to run migrations/seed, how to run tests)

## 6. Design Direction

Dark theme by default (near-black background, off-white text, one restrained accent color — deep gold or deep emerald, your choice, stay consistent). Minimal, generous whitespace, no bright colors, no badge/streak gamification UI, no confetti or celebratory animations. Think private banking app or a Whoop/Oura companion app, not a mass-market fitness app. Typography-led — a clean sans-serif with clear hierarchy does more work here than decoration.

## 7. Explicit Non-Goals for This Build

- Do not attempt real OAuth against Whoop/Oura/Ultrahuman APIs — these require partner approval Meridian doesn't have yet. Stub clearly.
- Do not attempt a real computer-vision model integration for photo meal/menu scanning — stub with clearly commented placeholder functions returning plausible mock data, so a developer can swap in a real vision API call later without restructuring anything.
- Do not build a real LLM-backed chat or recipe generator — stub both with clearly commented placeholder logic, structured so a real LLM API call is a drop-in replacement later.
- Stripe integration should be fully real, but in test mode only — no live keys, no real charges.

## 8. Definition of Done

- `npm install && npm run db:migrate && npm run db:seed && npm run dev` gets a reviewer to a working app with seeded demo data and a working demo invite code, with no manual setup steps beyond copying `.env.example` to `.env` and filling in a Stripe test key.
- Every phase-1-through-4 feature above is reachable through the UI, not just present in the database schema.
- All placeholder/stub functions are clearly commented with `// TODO:` and a one-line description of what a real implementation would need.
- Test suite passes with `npm test`.

---
