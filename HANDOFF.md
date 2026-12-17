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
- **Vercel builds fail since Dec 15.** The production deploy of PR #1 (commit da8e2bf, Dec 15) and the preview of the Dec 17 docs PR both FAILED. The Dec 14 preview of the same app code (commit f3b35b5, same tree as da8e2bf) built fine, so the code did not cause it.
- Checked in a cloud session on Dec 17: the code compiles and passes TypeScript. The build then prerenders pages and reads Supabase while it builds, so it fails when the Supabase settings are missing on Vercel or the database can't be reached (for example a paused Supabase project). The Vercel build log says which.
- The live site keeps serving the last good build (Oct 7), which has the same app code, so visitors see no change. But nothing new can ship until a build passes.
- No tests yet. Checks are `npm run lint` and `npm run build`.

## Next tasks (in order)
1. Find out why Vercel builds fail (Vercel, project `sillettix`, Deployments, the newest failed one, Build Logs). Then check the Supabase project is active and the Supabase env values are set for Production and Preview. Owner or a session with Vercel access.
2. Once a preview builds, merge and check that sillettix.com shows the new build.
3. Consider making the build not depend on the database (fall back to the defaults when Supabase can't be reached at build time), so a database hiccup can't block a release.
4. Add a small test script (`npm test`) so "no verdict without proof" has tests to run.

## Waiting on the owner
- Your yes to merge the Dec 17 docs PR into `master` (any merge deploys production).
- The Vercel build log for the failed builds (task 1); a cloud session can't open the Vercel or Supabase dashboards.

## Risks
- Public repo: anything committed is readable by anyone, including old commits. The removed settings file stays in history (it holds no secrets).
- One Supabase project and it is production: any admin or database write is a live change on sillettix.com.
- The contact form creates real GoHighLevel leads: never submit it as a test.

## Rules
Root `CLAUDE.md` (safety lines, branch flow, Cloud sessions). Keep this file current and push it with every slice.
