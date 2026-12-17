# HANDOFF: SillettiX web + admin

Last updated: Dec 17, 2026 (cloud-ready docs pass). This repo is PUBLIC: no personal details, keys, customer or lead data here.

## Done so far
- Jul to Aug 2026: CMS admin (sections, theme, media uploads, version history and revert, contacts inbox, SEO score page), SMS opt-in, privacy and terms pages for the A2P 10DLC registration.
- Sep 2026: three-path inquiry form sent to GoHighLevel (contact, tags, custom fields, pipeline deal), Rep Scorecard and Rep Reports, Deals workspace, mobile scroll fix, auto-deploy from `master` documented in `README.md`.
- Oct 7, 2026: separate pages, About page and founder spotlight, all editable in the admin.
- Dec 14, 2026: root `CLAUDE.md` for cloud sessions (PR #1, merged with the owner's yes).
- Dec 17, 2026: this `HANDOFF.md`; `.claude/settings.local.json` taken out of git and git-ignored (it held local Windows paths, no secrets).

## Current status
- `master` is production. sillettix.com is served by the last good production build from Oct 7 (commit e19277c).
- The Dec 15 production deploy of PR #1 (commit da8e2bf) FAILED on Vercel. The preview of the exact same code (commit f3b35b5, same tree) built fine, so the cause is on the Vercel side (production settings or a one-off), not the code. The live site is unaffected because the app code did not change, but the next merge into `master` may fail the same way.
- No tests yet. Checks are `npm run lint` and `npm run build`.

## Next tasks (in order)
1. Find out why the Dec 15 production deploy failed (Vercel, project `sillettix`, Deployments, the failed Production deploy for da8e2bf, Build Logs). Owner or a session with Vercel access.
2. After the fix, merge the next PR and check that sillettix.com shows the new build.
3. Add a small test script (`npm test`) so "no verdict without proof" has tests to run.

## Waiting on the owner
- Your yes to merge the Dec 17 docs PR into `master` (any merge deploys production).
- The Vercel build log for the failed Dec 15 deploy (task 1); a cloud session can't open the Vercel dashboard.

## Risks
- Public repo: anything committed is readable by anyone, including old commits. The removed settings file stays in history (it holds no secrets).
- One Supabase project and it is production: any admin or database write is a live change on sillettix.com.
- The contact form creates real GoHighLevel leads: never submit it as a test.

## Rules
Root `CLAUDE.md` (safety lines, branch flow, Cloud sessions). Keep this file current and push it with every slice.
