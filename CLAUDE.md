@AGENTS.md

# SillettiX web + admin

The public SillettiX website (sillettix.com, a business acquisitions brand: sell, partner and contact paths) plus a password-protected admin panel at `/admin` that edits the site content and shows sales rep reports.

This repo is PUBLIC. Anyone can read every file, branch, PR and issue. Never commit personal details, keys, tokens, customer data or lead data, and never put them in a PR, issue or commit message.

## Read first
- This file, then `AGENTS.md` (imported on line 1; empty for now, shared agent notes can go there).
- `README.md`, section "Deploying": how production deploys.
- `HANDOFF.md` at the repo root on `master`: done, current status, next tasks in order, risks, and "Waiting on the owner". Added Dec 17, 2026.
- `package.json` (scripts), `next.config.ts`, `src/proxy.ts` (admin guard), `src/lib/` (data, admin actions, GoHighLevel).
- There is no `docs/` folder, no `.github/workflows` and no subfolder CLAUDE.md or AGENTS.md.

## How the owner wants work done
- Just do it. Act on anything within these rules instead of proposing plans. Batch any questions into one message.
- The owner is not a deep developer: plain language, short answers. When a step must be theirs, make it one copy-paste command or one click, and say so in one line.
- No verdict without proof. Before saying something works, run `npm run lint` and `npm run build`, then click through every screen you touched in a browser at desktop and phone widths. Report exactly what you ran. There is no test suite yet; if you add tests, add an npm script for them and run it every time.
- Keep `HANDOFF.md` current (done, status, next tasks in order, risks) and push it with your work.
- Commit and push every time a slice lands, on a feature branch, and open a pull request into `master`.
- APIs and scripts before browser clicking. Say so when you have to use a browser for something.
- Use helper agents only when they clearly help (research, review, hard debugging). Ask the owner before any unusually large multi-agent workflow.

## Safety lines (never cross)
- Never push to `master` and never merge into it without the owner's explicit yes in chat for that release. Merging into `master` deploys production.
- Production releases, money, ad budgets, credential changes and destructive database work all need the owner's explicit yes.
- Production databases are SELECT-only for agents. This repo has one Supabase project and it is production (see Project facts).
- Passwords, codes and API keys are the owner's. Never type, paste, print or commit a secret, and never ask for one in chat. If someone pastes a secret in chat, tell them to rotate it.
- Never pay, accept terms or delete (data, stored files, accounts, branches others use).
- Preview before live: show a change on a local or Vercel preview first, then share the link.
- New service accounts use a company email, never a personal one. Tell the owner which service and which email so they can save it in their password manager.

## Style
- Never use the em dash or en dash characters anywhere: site copy, admin text, code comments, docs, commit messages. Use commas, periods or parentheses.
- Refer to people as they/them.
- A-grade UI (Linear, Stripe, Apple polish): fewest clicks (a name opens a side panel, filters survive coming back), calm grouped notifications, phone and desktop, light and dark, never template-looking. The public site's colors and fonts come from the admin Theme tab.

## Branches and releases (checked Dec 14, 2026)
- One branch: `master` (the default). It IS production. There is no `staging` branch, no branch protection, no GitHub Actions and no auto-merge.
- The Vercel project `sillettix` is connected through the Vercel GitHub app: every push to `master` deploys production (sillettix.com) in about 30 seconds.
- A pushed feature branch gets a Vercel preview deployment; its link is in the Vercel status on the PR or commit.
- Flow: feature branch from fresh `master`, PR into `master`, check the preview, the owner says yes, merge by hand (never auto-merge), then check sillettix.com.
- Others push here too. Run `git pull --ff-only origin master` (or rebase your branch) before you push.
- Never deploy with `vercel deploy --prod` from a local copy: a stale copy would overwrite newer production code.
- Content edited in the admin is saved in Supabase and reaches the live site within about 5 minutes (public pages revalidate every 300 seconds). No deploy needed.

## Project facts
- Stack: Next.js 16 (App Router, Server Actions, `src/proxy.ts`), React 19, TypeScript, Tailwind CSS 4, framer-motion, Lenis, zod, Supabase (Postgres and Storage), hosted on Vercel.
- Public pages: `src/app/(marketing)` (home, about, acquisitions, contact, faq) and `src/app/(standalone)` (sms opt-in, privacy, terms). Contact API: `src/app/api/contact/route.ts`.
- Homepage sections render from `src/lib/section-registry.tsx`; their admin forms are in `src/lib/admin/form-registry.tsx` and `src/components/admin/section-forms/`; content schemas in `src/lib/admin/content-schemas.ts`; types in `src/types/content`.
- Admin: `src/app/admin`, guarded by `src/proxy.ts` with one shared password (bcrypt hash in `ADMIN_PASSWORD_HASH`, signed session cookie through `jose`). Tabs: Dashboard, Reps, Sections, Contacts, Theme, Settings, SEO. Sections and settings keep version history with revert.
- Data: one Supabase project for everything, and it is production (no staging database). Tables used: `sections`, `section_versions`, `site_settings`, `settings_versions`, `contact_submissions`; Storage bucket `site-media`. The schema is not in this repo (no migrations folder).
- Server writes go through `src/lib/supabase/admin.ts` (service role, `server-only`). Never import it into a Client Component.
- GoHighLevel (`src/lib/ghl.ts`, API v2 Private Integration): the contact form creates or updates a GHL contact with custom fields and tags, and seller inquiries open a deal in the acquisition pipeline. The Reps page (`src/lib/reps`, `src/components/admin/reps`) reads GHL users, calendars and calendar events, so the integration needs those read scopes.
- Env var names (values live in Vercel and in a local `.env.local`; both are the owner's): `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `ADMIN_PASSWORD_HASH`, `SESSION_SECRET`, `GHL_API_TOKEN`, `GHL_LOCATION_ID`. `.env*` and `.claude/settings.local.json` (local Claude permissions, holds PC paths) are git-ignored; keep it that way.
- Scripts: `npm run dev` (port 3000, also in `.claude/launch.json`), `lint`, `build`, `brand:build` (crop, optimize and favicon the SVG brand files), `hash-password`, `seed:cms` (one-time seed that writes to the live database; never run it).

## Project rules
- Site content must be editable in the admin, never code-only. A new section or new copy gets its admin form, schema and defaults in the same PR.
- Exception: the company details in `src/lib/company.ts` and the `/sms`, `/privacy` and `/terms` pages stay in code on purpose. They must match the SMS carrier (A2P 10DLC) registration. Change them only when the owner asks.
- Any write through the admin or to Supabase is a live change on sillettix.com. Reading is fine; ask the owner before writing data.
- Never submit the contact form as a test (live site or preview): it creates a real lead in GoHighLevel and can start its follow-up workflows.
- Image uploads are capped at 5 MB (the Server Action body limit is 6mb in `next.config.ts`).
- Keep the mobile scroll fixes (`src/lib/use-stable-viewport-height.ts`, no Lenis on touch devices) working when you touch layout or motion.

## Cloud sessions (claude.ai/code)
- You open on the default branch, `master`. If your task names a different working branch, switch to it first. Start new work on a new branch from fresh `master`.
- `gh pr` and `gh issue` can fail in cloud sessions (GraphQL blocked). Use the REST API instead, for example `gh api repos/mikesilletti/sittiliex-web-and-admin/pulls -f title="..." -f head=your-branch -f base=master -f body="..."`, and `gh api repos/mikesilletti/sittiliex-web-and-admin/commits/<sha>/status` for the Vercel preview link.
- Paths starting with `Z:\` or `C:\` are on the owner's PC and can't be opened from the cloud. Ask instead.
- A cloud session has no `.env.local`. If the dev server or build fails only because env values are missing, say so, and do the click-through on the PR's Vercel preview.
- The admin password is the owner's: don't ask for it. For admin screens you can't open, list exactly what to check in the PR and in HANDOFF.md.
- Work that needs the owner's signed-in browser (GoHighLevel, Meta, Google Business, ad accounts, the Vercel or Supabase dashboards, app stores) is not for a cloud session. Write it in HANDOFF.md under "Waiting on the owner".
