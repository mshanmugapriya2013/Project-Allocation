# Project Allocation System: plan.md

## Context
Academic departments need to allocate project teams to faculty guides. **Version 1** does this with an AI agent that matches each team's topic to the guides' research areas. Roles are Admin/HOD, Faculty (guide) and Student. Stack: **Next.js on Vercel + Neon** (Postgres, Managed Better Auth) **+ Claude API**.

## Version 1 scope
**In:** login and roles, batch/student/faculty management, team formation, topic submission, AI guide suggestions, guide accept/reject, HOD final approval.

**Later:** reviews, progress tracking, marks and feedback, document upload, Excel/PDF reports, notifications.

## Roles
- **Admin/HOD**: sets up batches and guides, gives final approval, handles teams the agent can't place.
- **Faculty**: sets research areas and capacity, accepts or rejects teams.
- **Student**: forms a team, submits a topic, chooses one of the suggested guides.

## Workflow
1. HOD creates a batch and imports students and faculty.
2. Each guide enters research areas and capacity.
3. A team (2–4 members, one leader) submits a topic title and short description.
4. The agent suggests up to 3 guides, each with a reason.
5. The leader chooses one. That request holds one of the guide's slots.
6. The guide accepts or rejects.
   - **Reject:** the slot is freed and the agent suggests again, leaving out every guide who rejected this team.
7. The HOD gives final approval, or sends the team back with a comment. A guide the HOD sends a team back from is also left out.

Team statuses: `forming` → `topic_submitted` → `suggested` → `pending_guide` → `pending_hod` → `approved`. If nobody is eligible or the agent fails: `needs_hod`, where the HOD assigns a guide by hand.

## The AI agent
**Job:** rank the eligible guides for one team's topic and explain each choice. It only suggests. It can't send a request, change a slot or approve anything.

**How one run works** (server side, `lib/agent/suggest-guides.ts`):
1. Code reads the topic and builds the eligible list: guides with a free slot who haven't rejected this team (or been ruled out by the HOD).
2. Claude receives the topic and each eligible guide's ID and research areas. No names, emails or roll numbers are added.
3. Claude returns up to 3 guide IDs in order, each with a match level (strong, partial, weak) and a one-to-two sentence reason.
4. Code checks every ID against the eligible list, drops duplicates and saves the result.

**Rules**
- Code counts slots and applies exclusions; the model only judges topic fit.
- Fewer than 3 eligible guides means fewer suggestions. A weak match is labelled weak, not dressed up.
- Zero eligible guides, or a failed or invalid response: the team goes to `needs_hod`.
- Topic text is written by students, so the prompt treats it as data. The ID check stops it from adding a guide who isn't eligible, but it could still try to sway the ranking, which the HOD reviews.

**Claude API settings**
- Official TypeScript SDK (`@anthropic-ai/sdk`), model `claude-opus-5-6`, effort `medium`.
- Structured output (JSON schema). Use the result only when `stop_reason` is `end_turn`.
- Server-side refusal fallbacks enabled.
- `ANTHROPIC_API_KEY` stays in server environment variables.
- One API call per run. It needs no tools because the code already has all the data.
- This model requires 30-day data retention; confirm the college accepts that for topic text.

## Stack mapping
- Neon Postgres holds all data, queried only from server code (`@neondatabase/serverless`).
- Neon's Managed Better Auth replaces `users.password_hash`. It keeps accounts in the `neon_auth` schema; a `profiles` table (user id, role) links to them.
- The first admin is set in the Neon Console. Admin-created accounts use the auth admin plugin.
- **Access rules live in server code.** A direct connection as the database owner skips row-level security, so every query and action checks the signed-in user's role and team: students see only their team, faculty only teams that requested them, admin everything.
- Slots are reserved by a Postgres function (`request_guide`) in one transaction, so a guide can't be overbooked.
- Status changes go through server-side functions, so a client can't set `approved` itself.
- When document upload arrives (later phase), Neon Object Storage can hold the files.
- **To confirm early:** Neon's docs show admin user creation from the browser only. Check that CSV import can create accounts before building on it.

## Database
- `profiles`, `batches` (year, semester, active flag), `students`, `faculty` (research areas, capacity), `teams` (topic, description, status), `team_members`.
- `suggestions`: team, run number, guide, rank, match level, reason, model used.
- `guide_requests`: team, guide, status (pending, accepted, rejected, sent back, approved), comment.
- Constraints:
  - Team size 2–4 enforced before topic submission.
  - One team per student per batch; the leader is a member of the team.
  - At most one active guide request per team.
  - Free slots = capacity − requests that are pending, accepted or approved.

## Screens
- `/admin`: batches, CSV import, approval queue with the agent's reasons, teams without a guide.
- `/faculty`: research areas and capacity, incoming requests.
- `/student`: team, topic, suggested guides, status.

## Files (when building)
`package.json`, `proxy.ts` (`middleware.ts` before Next.js 16), `.env.example`, `lib/db.ts`, `lib/auth/{client,server,guards}.ts`, `lib/agent/{suggest-guides,eligibility}.ts`, `app/(auth)/login`, `app/admin|faculty|student/*`, `app/api/auth/[...path]/route.ts`, `app/api/teams/[id]/suggest/route.ts`, `db/migrations/0001_init.sql`, `db/seed.sql`, `README.md`.

## Setup and deploy
Creating the Neon and Vercel projects, getting a Claude API key and setting env vars are outward-facing, so confirm before doing them. API calls are billed per use. Build and test locally first.

## Verification
- Unit tests: full guides and rejected guides are never eligible; unknown or duplicate IDs are dropped; a failed response leads to `needs_hod`. These mock the API.
- Matching check: about 20 sample topics with the guides a faculty member would expect, run against the real model (billed).
- Database tests: two teams can't take a guide's last slot.
- Access tests for every server route: a student can't read another team or approve their own, and faculty can't act on another guide's request.
- Team-size tests (1 and 5 members rejected, 2–4 accepted).
- Local end-to-end: batch → team → topic → suggestions → reject → new suggestions → accept → HOD approval.
- `next build`, then a Vercel preview smoke test.

## Decisions
- One department.
- Admin-created accounts.
- AI matching replaces the three manual preferences and greedy auto-allocation.
- The team leader chooses from the 3 suggestions, and HOD approval comes after the guide accepts.
