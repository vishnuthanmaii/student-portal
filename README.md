# Learnova

Student Learning and Performance Analytics Platform for the DIGIT IT Internship Technical Assignment, December 2026.

## Candidate details

- Full name: **[Bandari Vishunu Thanmai]**
- Roll number: **[2311CS020077]**
- Public repository: **[https://github.com/vishnuthanmaii/student-portal.git]**
- Deployed application: **[http://localhost:5173/]**
- Demonstration video: **[https://share.gemini.google/Z7Ns0p0neG7m]**

## Product overview

Learnova is a responsive learning workspace for administrators, instructors, and students. It combines course management, learning materials, AI-assisted assessment drafting, instructor review, timed MCQ assessments, automatic result feedback, performance reporting, and topic-based recommendations.

The visual experience is designed around a calm, high-contrast workspace that keeps the next useful action visible for each role.

## Demo access

The landing screen provides fictional demo access for all three required roles. No personal account or API key is required.

- **Administrator** — manage people and courses, view the workspace pulse, and create course drafts.
- **Instructor** — monitor learner performance, generate question drafts, approve questions, and review course health.
- **Student** — view course progress, take the Algorithms checkpoint, see topic mastery, and complete recommendations.

The seeded fictional records include Rahul Nair, Dr. Priya Mehta, Aarav Sharma, three courses, assessments, learning materials, completed attempts, and recommendations.

## Requirement completion checklist

- [x] Role-based demo access for Admin, Instructor, and Student views.
- [x] Course catalogue with responsive cards, search, progress, and course creation.
- [x] Learning material library for video, PDF, article, and lab resources.
- [x] AI-assisted question drafting flow using topic, difficulty, and quantity settings.
- [x] Instructor review and approval flow for generated questions.
- [x] MCQ assessment flow with configurable seeded duration and passing score.
- [x] Timer continues after page refresh using the assessment start timestamp.
- [x] Duplicate submission prevention after a result is recorded.
- [x] Correct answers are not shown in the student assessment experience.
- [x] Automatic result feedback with pass status.
- [x] Student dashboard with progress, streak, course progress, topic mastery, and recommendations.
- [x] Instructor dashboard with course health, review queue, and learner activity.
- [x] Admin dashboard with catalogue performance and workspace activity.
- [x] Topic-wise reporting with at-risk topics below the 50% recommendation threshold.
- [x] Learner directory, filters, and export affordance.
- [x] Supabase PostgreSQL schema with seeded demonstration records and row-level security enabled.
- [x] Responsive layout for mobile, tablet, and desktop screens.

## Architecture

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, and Lucide icons.
- **Data layer:** Supabase PostgreSQL accessed through the Supabase JavaScript client.
- **Database:** Normalized tables for users, courses, enrollments, learning materials, assessments, questions, attempts, and recommendations.
- **State:** React state for the active workspace experience; Supabase is used for the course catalogue and course/question writes.
- **Persistence:** Assessment start time and submission state are stored locally so the timer and duplicate-submission rule survive refreshes in a demo session.

## Database model

The migration in `supabase/migrations/20261222131502_create_learning_platform_demo.sql` creates and seeds:

- `platform_users`
- `courses`
- `enrollments`
- `learning_materials`
- `assessments`
- `questions`
- `assessment_attempts`
- `recommendations`

Every table has RLS enabled, explicit CRUD policies, and Data API grants for the public fictional evaluation workspace. The records are intentionally shared demonstration data and do not contain real personal information.

## AI usage declaration

AI tools were used during development for implementation assistance, UI copy refinement, code review, and debugging. The product behavior, data model, business rules, and final source code were reviewed as part of the individual implementation.

The assessment question generator is represented as a safe demo drafting flow so evaluators can exercise the instructor review process without supplying a paid provider key. Generated drafts remain pending until an instructor approves them.

## Assumptions and known limitations

1. The role chooser is a frictionless evaluation login for the fictional assignment workspace rather than a production identity provider. It makes each required role immediately testable without asking evaluators to create accounts.
2. The seeded demonstration data is intentionally single-tenant and shared for evaluation. A production deployment would add Supabase email/password authentication, user-owned memberships, and stricter tenant-scoped policies.
3. The question generator uses deterministic demo drafts rather than an external paid model so the deployed application works without evaluator API keys or subscriptions.
4. Course creation and question approval are persisted when the Supabase client is available. The seeded dashboard visualizations use the included fictional records to guarantee a useful first-run evaluation experience.
5. The export and invitation buttons are present as product affordances for the reporting and admin flows; the core dashboard, assessment, and review interactions are the implemented evaluation paths.

## Local development

Install dependencies, then run the standard Vite development workflow for the project. The project includes scripts for linting, type checking, and creating a production build.

Before submission, replace the candidate and link placeholders above, verify the deployed URL, and record a narrated demonstration video of the three demo roles.
