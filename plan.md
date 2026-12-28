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
**Job:** for one team, look up the topic and the guides with tools, rank up to 3 and explain each choice. It only suggests. No tool can send a request, change a slot or approve anything.

**Platform:** Claude Managed Agents (beta). Anthropic runs the agent loop; our server runs the tools. The agent decides which tools to call and in what order.

**Tools** (custom tools, run by our server):

| Tool | What it does |
|---|---|
| `get_team_topic` | Returns this team's topic title and description |
| `find_eligible_guides` | Returns ID, research areas and free slots for guides who have a slot and haven't been ruled out |
| `submit_suggestions` | Takes up to 3 guide IDs, each with a match level (strong, partial, weak) and a one-to-two sentence reason |

**How one run works** (server side, `lib/agent/run-agent.ts`):
1. The server starts a new session for the team and asks the agent for suggestions.
2. The agent calls the tools; the server answers each call.
3. On `submit_suggestions`, code checks every ID against the eligible list again, drops duplicates and saves the result. An invalid submission goes back to the agent as an error to correct.
4. If the run ends without a valid submission, the team goes to `needs_hod`.

**Rules**
- The team is fixed by the server for each session. Tools take no team ID, so the agent can't read another team.
- Code counts slots and applies exclusions; the model only judges topic fit.
- Fewer than 3 eligible guides means fewer suggestions. A weak match is labelled weak.
- No eligible guides, a refusal, an error or a reached limit: the team goes to `needs_hod`.
- No built-in tools (no shell, files or web) and no subagents.
- Each run has a spending budget and a cap on tool calls.
- Topic text is written by students, so the prompt treats it as data. It could still try to sway the ranking, which the HOD reviews.

**Claude API settings**
- Official TypeScript SDK (`@anthropic-ai/sdk`), model `claude-opus-5-6`.
- The agent is defined once in `agents/guide-matcher/` and synced with `ant apply`; each run only creates a session.
- Sessions are created with async tools enabled.
- `ANTHROPIC_API_KEY` stays in server environment variables.

**Costs and data**
- A run takes several model turns, so it costs more than a single call. Session running time is billed on top of tokens.
- Anthropic keeps session history, including topic text, until it is deleted. This doesn't qualify for zero data retention; confirm the college accepts that.
- No names, emails or roll numbers are returned by any tool.
- The server route must stay open while the run lasts. Check the Vercel function time limit early, and reconnect from the session history if the stream drops.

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
- `suggestions`: team, run number, guide, rank, match level, reason, model used, session ID.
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
`package.json`, `proxy.ts` (`middleware.ts` before Next.js 16), `.env.example`, `lib/db.ts`, `lib/auth/{client,server,guards}.ts`, `agents/guide-matcher/{agent.md,environment.yaml}`, `lib/agent/{run-agent,tools,eligibility}.ts`, `app/(auth)/login`, `app/admin|faculty|student/*`, `app/api/auth/[...path]/route.ts`, `app/api/teams/[id]/suggest/route.ts`, `db/migrations/0001_init.sql`, `db/seed.sql`, `README.md`.

## Setup and deploy
Creating the Neon and Vercel projects, getting a Claude API key and setting env vars are outward-facing, so confirm before doing them. API calls are billed per use. Build and test locally first.

## Verification
- Unit tests: full guides and rejected guides are never eligible; unknown or duplicate IDs are dropped; a failed run leads to `needs_hod`; tools return only this team's topic. These mock the API.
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
