# Loop7: MVP design and release roadmap

Status: draft for John's approval · Date: 2026-12-14 · Source: four grilling rounds in the Loop7 project thread (decisions Q1 to Q39) plus the Kintsugi design pick.

## 1. Intent

Loop7 is a web app (and later a desktop app) that helps individuals, and later small teams, run software projects through the full agile cycle. Its center is the **Agile Wheel**: a clickable 7-segment wheel that shows how far the current sprint has moved through Planning, Requirements, Design, Development, Testing/QA, Deployment and Review & Retro. The pitch is "Jira's job, but visual, guided and calm."

**Why:** Jira and similar tools hide the lifecycle in lists and boards. Developers lose track of where a sprint really stands. Loop7 makes the cycle the main screen.

**Quality over speed.** John asked that this be built carefully, split across as many sprints as needed.

## 2. Goals, non-goals, anti-goals

**MVP goals**
- A solo user signs up, creates a project and runs sprints, with each sprint being one full trip around the wheel.
- The wheel shows each phase's progress, calculated automatically with a manual "mark done" override, and each segment opens that phase's page.
- Working pages for Planning, Requirements and Development (Kanban). The other 4 segments open a "coming soon" page and use the manual toggle.
- A close-sprint flow that handles unfinished work, plus a basic sprint report and a personal on-track meter.

**Non-goals for the MVP** (each has a release slot in section 9)
- Custom wheels: renaming, adding, removing and reordering phases, starter wheels (v1.5)
- Teams, invites, roles and separate workspaces (v2.0)
- The Testing/QA, Deployment, Review & Retro and Design pages (v1.3, v1.4)
- The desktop app (v1.1)
- The Scrum Master/PM performance score and the project on-track projection (v1.2)
- PDF export (v1.1), Confluence publishing of reports (later)
- AI help inside the app (later; the data model leaves room for it)
- Offline mode, custom roles, Google sign-in (later)

**Anti-goals** (it fails even if it "works" when...)
- It feels as cluttered as Jira: too many fields, too many clicks to reach the next action.
- The wheel is decoration and doesn't reflect real work.
- Individual metrics become public rankings (in v2.0 they are visible only to that developer and Scrum Masters/Admins).
- Users are forced to estimate. Story points stay optional.

## 3. Constraints

- **Stack (Q2):** Next.js (App Router) + TypeScript + Tailwind CSS, with Supabase (Postgres, Auth, Storage).
- **Hosting (Q6, Q11, Q12):** Hostinger Business plan Node.js apps. `main` deploys to `staging.loop7.fullstack-tony.dev` and `deploy` deploys to `loop7.fullstack-tony.dev`. No Vercel.
- **Sign-in (Q14):** Supabase Auth with email + password and GitHub sign-in.
- **Branching (Q7, rule 4):** `development` (default, all work lands here first), then `main` (staging), then `deploy` (production), always by pull request.
- **Process (rules 1 to 9):** grill on every feature, superpowers skills for building, Jira sprints and Confluence docs updated on every change, the data flow doc, feature list and test checklist updated on every big change, a security scan every 7 days.

## 4. Approaches considered

| Approach | Trade-off | Verdict |
|---|---|---|
| **A. Next.js full-stack on Supabase** (server components and server actions, Supabase RLS for authorization) | One codebase, typed end to end, auth and DB managed. Ties us to Supabase, but it is Postgres underneath. | **Picked (Q2)** |
| B. React SPA + separate Node/Express API + Postgres | More control, but twice the surface to secure and deploy on Hostinger, and auth to build by hand. | Rejected: slower, more security risk |
| C. Django or Laravel monolith | Mature, but splits the UI story, and the desktop shell plan favors a JS web app. | Rejected |

Desktop (Q13): a **Tauri** shell that loads the hosted web app (online only), not Electron (about 150 MB) and not offline-first (v2+).

## 5. Domain model

The hierarchy (Q18) is **Project → Epic → Story → Task**. Stories are pulled into Sprints, and Bugs (v1.3) link to a story or task. Each Sprint is one **iteration** of the wheel (Q3, Q15).

Tables (Postgres, all with row-level security; MVP policy: only project members can access, and in the MVP the only member is the owner):

| Table | Key columns | Notes |
|---|---|---|
| `profiles` | `id` (= auth user), `display_name`, `avatar_url` | |
| `projects` | `owner_id`, `name`, `goal`, `budget_amount`, `budget_currency`, `start_date`, `target_date` (nullable), `sprint_length_days` (default 14) | Project-level Planning data (Q19) |
| `project_members` | `project_id`, `user_id`, `role` enum `owner \| scrum_master \| developer \| viewer` | Built now, only `owner` used until v2.0 (Q1, Q21, Q22) |
| `team_roles` | `project_id`, `label` | Planning page role labels (no accounts) |
| `sprints` | `project_id`, `number`, `goal`, `start_date`, `end_date`, `status` `planned \| active \| closed`, `closed_at` | One active sprint per project |
| `wheel_phases` | `project_id`, `name`, `short_name`, `color`, `position`, `page_type` `checklist \| board \| item_list \| docs \| feedback`, `preset_key` (e.g. `planning`, `requirements`, `development`), `is_work_phase`, `archived_at` | Phases are data, not code (Q31). Every project is seeded with Classic 7. Exactly one `is_work_phase` per project. Not editable in the UI until v1.5 |
| `sprint_phase_state` | `sprint_id`, `phase_id` (→ `wheel_phases`), `manual_done`, `done_at` | Manual override per phase (Q16) |
| `epics` | `project_id`, `title`, `description`, `position` | |
| `stories` | `project_id`, `epic_id`, `sprint_id` (null = backlog), `title`, `description`, `points` (nullable; 1, 2, 3, 5, 8, 13), `status`, `assignee_id`, `carryover_count`, `split_from_story_id`, `position` | Points optional (Q25) |
| `acceptance_criteria` | `story_id`, `text`, `met`, `position` | |
| `tasks` | `story_id`, `title`, `status` `todo \| in_progress \| review \| done`, `assignee_id`, `position`, `started_at`, `done_at` | Kanban cards |
| `sprint_commitments` | `sprint_id`, `story_id`, `committed_points`, `added_mid_sprint`, `outcome` `done \| next_sprint \| backlog \| split` | Snapshot when a sprint starts and closes, used by reports |
| `work_events` | `entity`, `entity_id`, `from_status`, `to_status`, `at`, `actor_id` | Cycle time and burndown source |
| `sprint_reports` | `sprint_id`, `generated_at`, `data` (jsonb snapshot) | Immutable once generated (Q27) |

## 6. Phase progress (what fills each wheel segment)

Each segment's fill = its automatic progress, or 100% when `manual_done` is set (Q16). The progress engine looks up each phase's `preset_key` (and from v1.5 its `page_type`), never a hard-coded phase name, and nothing assumes exactly 7 segments (Q31).

| Phase | MVP automatic rule |
|---|---|
| Planning | 5-item checklist: goal, budget, dates, at least 1 epic, sprint goal |
| Requirements | Sprint stories with at least 1 acceptance criterion ÷ sprint stories |
| Design | Manual only (page ships in v1.4) |
| Development | Tasks done ÷ tasks in sprint stories (weighted by story points when set) |
| Testing/QA | Manual only (v1.3) |
| Deployment | Manual only (v1.3) |
| Review & Retro | Manual only, and set to done automatically when the sprint closes (v1.4) |

Sprint progress in the wheel center = the average of all the wheel's segments. The thin outer ring = overall project progress (done story points, or issues, ÷ all).

## 6a. Core rules (builder's calls, marked for John to check)

These came out of the builder review. Each is Claude's call, not something John decided.

- **When a story is done:** automatically, once all its tasks are done and all its acceptance criteria are met. A story with no tasks is marked done by hand. `stories.status` is `backlog | ready | in_progress | done`.
- **Sprint lifecycle:** a project has at most one `active` and one `planned` sprint. Closing a sprint automatically creates the next `planned` sprint, with dates from `sprint_length_days`; dates can be edited before start. The project home with no active sprint shows the planned sprint's wheel (empty) and "Start sprint". The sprint goal (Planning checklist) belongs to the sprint shown.
- **Scope changes mid-sprint:** allowed. `sprint_commitments` records the scope at start. Stories added later are marked `added_mid_sprint`, the report shows them as "added scope", and the burndown line steps up.
- **Closed sprints are frozen:** on close, each phase's progress and the wheel state are saved into the sprint report snapshot, so past wheels never change. Read-only is enforced in RLS (no writes to a closed sprint's rows), not just in the UI.
- **Split:** in the close-sprint screen the user ticks which tasks were finished. Those tasks and the met criteria stay on the original story, which becomes done. The rest move to a new story in the same epic with `split_from_story_id` set, a carryover count of 1, and points re-estimated by the user (defaulting to the unfinished share, rounded up to the scale).
- **On-track formula:** gap = (share of points done − share of working time used), in percentage points. Gap above +10 shows **Ahead**, between −10 and +10 shows **On track**, below −10 shows **Behind**. "About N days of work" = |gap| × the sprint's working days, rounded to 0.5. Working days are Monday to Friday in the project's time zone.
- **Mixed points:** if any story in scope has no points, every calculation in that scope uses issue counts, so mixed data never gets weighted half one way. Development progress with points: each story's points are spread evenly across its tasks. The outer project ring counts all stories in the project, backlog included.
- **Burndown and cycle time:** the burndown uses the same points-or-issues rule, one step per day at midnight in the project's time zone. Cycle time is per story, from its first task entering `in_progress` to the story becoming done. Reopened items add time, so `work_events` are recorded from sprint 5, the first sprint with status changes.
- **Planning detail:** sprints 0 and 1 are planned task by task now. Each later sprint's features are grilled and then planned just before that sprint starts (rule 1).

## 7. Screens (MVP)

**Look: Kintsugi (picked).** A glazed sage "plate" with indigo-dyed segments. The deeper the indigo, the further along the phase (five dye steps from `#93A7C2` to `#1C2B4A`). Gold `#C9A04A` seams sit between segments, and a brushed ensō ring in the center shows sprint progress. Type: Shippori Mincho for display, Zen Kaku Gothic New for body. The selected phase gets a gold arc and the side panel shows its name, progress bar, a summary line, its key items and an "Open <phase>" button. A row of phase chips under the wheel does the same with the keyboard. Animations respect `prefers-reduced-motion`. Reference: the Kintsugi artboard on the design canvas.

1. **Sign up / sign in:** email + password, "Continue with GitHub".
2. **Projects list:** create a project (name, then go straight to Planning).
3. **Project home (wheel):** the Kintsugi wheel for the active sprint, a sprint switcher (past sprints read-only), the on-track meter, and "Start sprint" / "Close sprint".
4. **Planning:** project goal, budget (amount + currency), start and target dates (target optional), epics list (add, edit, reorder), team role labels, and this sprint's goal.
5. **Requirements:** product backlog plus sprint backlog, stories with acceptance criteria (checklist), optional story points, a refinement view that flags stories without criteria, and drag stories into or out of the sprint.
6. **Development:** a Kanban board (To do, In progress, Review, Done) of tasks grouped by story, task breakdown, and drag and drop with keyboard support.
7. **Coming soon:** pages for Design, Testing/QA, Deployment and Review & Retro, each with the manual "mark phase done" toggle and its planned release.
8. **Close sprint (Q24):** lists unfinished stories. Per story: **Next sprint** (default), **Backlog** or **Split** (finished part stays, a new story holds the rest). Carryover count goes up, and stories carried 2+ times get a gold "carried ×N" flag. No partial credit.
9. **Sprint report (Q26, MVP part):** generated on close. Committed vs completed (points and issues), done / left / carried over, average cycle time, a burndown chart, and the per-developer breakdown (one person in the MVP). Bug metrics show "not tracked yet" until v1.3. Report history per project.
10. **On-track meter (Q29):** share of my sprint points done vs share of sprint time used. Shows **Ahead**, **On track** (within 10 points) or **Behind by about N days of work**. Counts issues when nothing has points.

## 8. Later features, designed now so the MVP doesn't block them

- **Teams and roles (v2.0, Q20 to Q23):** roles are per project membership. Owner/Admin: settings and members. Scrum Master/PM: team wheel, full board, sprint start and close, carryover, all reports. Developer: "My sprint" workspace (my issues, my on-track meter, wheel filtered to my work). Viewer: read-only wheel and reports. Fixed roles enforced by RLS, with invites by email link. Individual metrics visible only to that developer and Scrum Masters/Admins.
- **Team performance score (v1.2, Q26):** 0 to 100 = 60% completion rate + 25% predictability (consistency over the last 3 sprints) + 15% quality (escaped or reopened bugs; until v1.3 ships bug data, the weight moves to completion). The breakdown is always shown.
- **Project on-track (v1.2, Q28):** only when a target date is set. Projected finish = remaining backlog ÷ average velocity of the last 3 sprints. **On track**, **At risk** (projected up to 10% past target) or **Behind**. Without a target date, shows only the projected finish.
- **PDF export (v1.1, Q27).**
- **Desktop (v1.1, Q13):** Tauri shell for Windows, macOS and Linux, installers on GitHub Releases, sign-in through the system browser with a deep link back.
- **AI help (later, Q5):** draft stories from the goal, retro summaries.
- **Custom wheels (v1.5, Q31 to Q39):** for teams that don't run the classic 7 phases.
  - **What can change (Q32):** rename and recolor phases; add, remove and reorder them, from 3 to 12 phases. One wheel per project.
  - **Page types (Q33):** every phase page is one of 5 building blocks: **Checklist**, **Board** (Kanban), **Item list** with custom fields, **Docs and links**, and **Feedback** (retro style). By v1.4 the 7 built-in pages are rebuilt as presets of these types: Planning is a Checklist plus project fields, Requirements an Item list of stories, Development a Board, Testing/QA an Item list with severity and status, Deployment a Checklist with release notes, Review & Retro a Feedback page, and Design a Docs and links page. A custom phase picks a type and gets the same polished page. No freeform page builder.
  - **Fill rule per type (Q34):** Checklist is items ticked, Board is cards done, Item list is items closed, and Docs and Feedback are manual. The manual override stays for all.
  - **Starter wheels (Q35):** at project creation, pick **Classic 7** (default), **DevOps loop** (Plan, Code, Build, Test, Release, Deploy, Operate, Monitor), **Design sprint** (Understand, Sketch, Decide, Prototype, Test), **Kanban flow** (Backlog, Ready, In progress, Review, Done) or **Blank**, then edit. "Save my wheel as a template" comes later.
  - **Editing a live project (Q36):** wheel edits apply only between sprints. Closed sprints keep their frozen snapshot, which stores the phase list it had. Removing a phase that holds work asks where to move the work, or archives it. Nothing is deleted silently.
  - **Work phase (Q37):** exactly one Board phase per wheel is the work phase that carryover, the on-track meter and reports use. Presets set it, and the editor refuses a wheel without one.
  - **Who can edit (Q38):** the owner until v2.0, then Owner/Admin and Scrum Master.

## 9. Release roadmap (2-week sprints)

| Sprint | Release | Scope |
|---|---|---|
| 0 | Foundation | Next.js + TS + Tailwind scaffold, Supabase staging and production projects plus local CLI, CI (lint, typecheck, Vitest, Playwright), Hostinger staging deploy from `main`, design tokens from Kintsugi |
| 1 | | Auth (email + GitHub), profiles, projects list and create, full schema + RLS + RLS tests |
| 2 | | Kintsugi wheel component (SVG, animation, a11y), project home, sprints (create, start, switch), phase progress engine + manual override, coming-soon pages |
| 3 | | Planning page (project + sprint goal, epics, budget, dates, role labels) |
| 4 | | Requirements page (backlog, stories, acceptance criteria, points, refinement, sprint pull-in) |
| 5 | | Development Kanban (tasks, drag and drop, keyboard), work events |
| 6 | | Close-sprint flow and carryover, on-track meter, basic sprint report and history |
| 7 | **v1.0 MVP** | Hardening: accessibility audit, performance, security review, e2e coverage of the core flow, production deploy via `deploy` |
| 8 | **v1.1** | Tauri desktop app, PDF export of reports |
| 9 | **v1.2** | Team performance score report, project on-track projection |
| 10 to 11 | **v1.3** | Built on the shared page types (Q33): Testing/QA page (test cases, bugs, severity, links to tasks), Deployment page (release notes, checklists, environment details) |
| 12 to 13 | **v1.4** | Review & Retro page (feedback, lessons, action items that carry into the next sprint), Design page (file uploads and links, architecture docs) |
| 14 to 16 | **v1.5 Custom wheels** | Wheel editor (rename, recolor, add, remove, reorder, 3 to 12 phases), the 5 page types for custom phases, starter wheels, work-phase rule, between-sprint edits with move-or-archive |
| 17 to 19 | **v2.0 Teams** | Invites, the 4 roles, role-based workspaces, per-role RLS, private individual metrics |
| Later | | Save a wheel as a reusable template, AI help, offline sync, custom roles, Confluence report publishing, Google sign-in |

Each sprint ends with: Jira sprint closed, Confluence release notes, the feature list, data flow doc and test checklist updated, and a PR from `development` to `main` for staging.

## 10. Quality bar

- Test-first for logic (progress engine, on-track math, carryover, report numbers). Vitest for units, Playwright for e2e of each shipped flow, and RLS policy tests run against local Supabase.
- WCAG 2.2 AA: every wheel action is reachable by keyboard through the phase chips, text contrast at least 4.5:1, and reduced motion is respected.
- Every PR runs lint, typecheck, unit and e2e tests in CI. No merge into `development` while red.
- Weekly security scan of `development`. Confirmed findings become Jira bugs labeled `security`.

## 11. Left to the builder

Component library choice (headless primitives such as Radix are fine), drag-and-drop library, chart library for burndown, exact Supabase folder layout, and the Hostinger Node.js deploy wiring, as long as they meet section 10.
