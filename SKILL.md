---
name: body-motors-project
description: Hard rules and stack map for the Body Motors car marketplace (repo bodyalmasry74/body-motor, live on Render, data on Supabase). Read this before touching the repo, the database, or the live site.
---

# Body Motors: project rules

A car brokerage site for the Egyptian market, built by the owner with AI tools. Buyers browse listings and send purchase requests; the owner (a broker) is the middleman from first interest until the sale closes. UI is Arabic-first, turquoise and coral, mobile-first.

- Repo: `https://github.com/bodyalmasry74/body-motor` (private, TypeScript)
- Live: `https://body-motor.onrender.com` (Render free service named `body-motor`)
- Data: Supabase project `Body Motor` (Postgres + Storage bucket `car-images`)

## Hard rules

1. **Never commit or push to `main`.** Work on a branch and open a PR. The owner merges.
   ```
   git checkout -b cue/<short-topic>
   ```
2. **Never merge your own PR, never deploy, never restart or redeploy the Render service.** Auto-Deploy is kept off on purpose so every publish is manual and the owner's call. Your job ends at "PR is open and builds".
3. **Zero spending.** No paid plans, paid APIs, paid fonts, stock images, domains, or add-ons. Free tiers only (Render free, Supabase free, GitHub free). If a step would cost money, stop and say so instead of doing it.
4. **Original design only.** Never copy another site's layout, images, logos, icons, copy or code. This is the owner's explicit rule ("مش عايز حاجة من حد"). No scraping competitor car sites for design. Free MIT-licensed building blocks (shadcn/ui, Radix, lucide icons) are fine.
5. **Never print, copy, or change secrets.** API keys, Supabase keys, the database URL and VAPID keys live in Render environment variables. Don't put any of them in code, in a commit, in a PR body, or in chat. Names you may see: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `DATABASE_URL`, `GEMINI_API_KEY` (also accepted as `GOOGLE_API_KEY` / `AI_API_KEY`), VAPID keys. Values stay unread.
6. **Touch only this service.** No changes to other Render services, other Supabase projects, or other GitHub repos.
7. **One writer at a time.** Another tool (Muse) also works on this repo. Run `gh pr list --state open` before you start. If an open PR touches the files you plan to change, stop and ask the owner who should do it.
8. **Arabic UI, mobile first.** Follow the `body-motors-arabic-ui` skill for anything a visitor sees.
9. **Database writes need the owner's OK.** Follow `body-motors-supabase`.
10. **No side quests.** Do what was asked. Don't add analytics, auth providers, refactors or "nice to have" features in the same PR.

## Stack map

- Frontend: React + Vite 7 in `client/`. Pages like `Home.tsx`, `SiteHeader.tsx`, `InstallBanner.tsx`, routes wired in `App.tsx`.
- Backend: Express + tRPC in `server/`. `server/_core/index.ts` boots it, `server/_core/trpc` holds the tRPC setup, `server/routers.ts` registers routers, `server/db.ts` is the data layer, `server/storage.ts` handles uploads, `server/listingCreate.ts` listing creation, `server/specs/*` is the public specs assistant behind `/ask`, `server/chat/assistant` is the chat assistant.
- Build: `npm run build` runs
  `vite build && esbuild server/_core/index.ts --platform=node --packages=external --bundle --format=esm --outdir=dist`
  It produces `dist/public/assets/index-<hash>.js`, `dist/public/assets/index-<hash>.css` and `dist/index.js`. Trust `package.json` over this note if they differ.
- Serve: `node dist/index.js` serves the API and the built SPA from `dist/public`.
- Data access goes through `server/db.ts`. Never call Supabase from the browser with the service role key.

## Workflow for any change

```bash
gh repo clone bodyalmasry74/body-motor
cd body-motor
npm ci
git checkout -b cue/<short-topic>
# ...edit...
npx tsc --noEmit          # must be clean: esbuild does NOT typecheck
npm run build             # must finish without errors
git add -A && git commit -m "<what changed>"
git push -u origin cue/<short-topic>
gh pr create --title "<short title>" --body "<what, why, how tested, what was NOT tested>"
```

Then report and stop. Don't merge.

## Deploy facts

- Render free tier sleeps when idle: the first request after a pause takes 30–60 seconds. That is not a bug.
- Supabase free tier pauses the project when idle, which shows up as "تعذر تحميل الإعلانات" on the site. Ask the owner to restore it; don't create a new project.
- Every deploy that goes to `main` publishes automatically only if Auto-Deploy is on; it is meant to stay off. Never turn it on.

## Stop and ask when

- The task needs a secret, a key, or an env var change.
- The task needs data deleted, a schema change, or a new table.
- The fix would change the visual identity, the copy of the homepage, or the pricing/commission model.
- Another open PR touches the same files.
- Something would cost money, even a few dollars.
- You can't reproduce the bug or the test fails for a reason you don't understand.

## Report format

Give the owner, in Arabic, short:

```
اللي عملته: <one line>
الفرع/PR: <branch> - <PR link>
البيلد: نجح / فشل (السبب)
اتجرب إيه: <what you actually ran or opened>
مااتجربش: <what you could not test>
محتاج منك: <merge / SQL approval / nothing>
```
