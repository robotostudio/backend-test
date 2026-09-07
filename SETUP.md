# Setup

Around an hour, most of it waiting on installs and clicking through dashboards.

You need two free accounts, both yours, neither asking for a card:

- **Sanity** — https://sanity.io/manage
- **Algolia** — https://dashboard.algolia.com

We don't hand out access to ours.

If any of this doesn't work, email us. Fighting the tooling isn't the test.

## Requirements

- Node.js `>=22.12`
- `pnpm@10.32.1` — `corepack enable` picks it up from `packageManager`, but corepack isn't bundled with newer Node. If it isn't there, `npm i -g pnpm@10.32.1`.
- The Sanity CLI, logged in: `npx sanity login`. The project tokens you make in step 2 don't authenticate the CLI, and you'll need it for the seed import and the export at the end.

## 1. Fork the template

Fork https://github.com/robotostudio/turbo-start-sanity and clone your fork.

```sh
git clone https://github.com/<your-username>/turbo-start-sanity.git
cd turbo-start-sanity
pnpm install
```

Leave the fork public. That's how you'll send it to us.

## 2. Create a Sanity project

1. Go to https://sanity.io/manage and create a free project.
2. Note the **project ID**. Use the default `production` dataset.
3. Under **API → Tokens**, create two tokens: one with **Viewer** access (read) and one with **Editor** access (read + write).
4. Under **API → CORS origins**, add `http://localhost:3000` and `http://localhost:3333`, both with credentials allowed. Studio won't load without this.

## 3. Environment variables

```sh
cp apps/web/.env.example apps/web/.env
cp apps/studio/.env.example apps/studio/.env
```

`apps/web/.env`:

| Variable | Value |
|---|---|
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | your project ID |
| `NEXT_PUBLIC_SANITY_DATASET` | `production` |
| `NEXT_PUBLIC_SANITY_API_VERSION` | leave as-is |
| `NEXT_PUBLIC_SANITY_STUDIO_URL` | `http://localhost:3333` |
| `SANITY_API_READ_TOKEN` | your Viewer token |
| `SANITY_API_WRITE_TOKEN` | your Editor token |
| `SANITY_REVALIDATE_SECRET` | any string you like |

`apps/studio/.env`:

| Variable | Value |
|---|---|
| `SANITY_STUDIO_PROJECT_ID` | your project ID |
| `SANITY_STUDIO_DATASET` | `production` |
| `SANITY_STUDIO_TITLE` | anything |
| `SANITY_STUDIO_PRESENTATION_URL` | `http://localhost:3000` |
| `SANITY_STUDIO_APP_ID` | leave blank |
| `SANITY_STUDIO_API_VERSION` | leave as-is |
| `NEXT_PUBLIC_SITE_URL` | `http://localhost:3000` |
| `SANITY_REVALIDATE_SECRET` | same string as above |

## 4. Run it

```sh
pnpm dev
```

- Web: http://localhost:3000
- Studio: http://localhost:3333

## 5. Put some content in it

Your dataset starts empty, and an empty dataset makes everything look broken.

The template ships seed data. Use it — creating content by hand isn't the test:

```sh
cd apps/studio
npx sanity dataset import seed-data.tar.gz production --replace
```

That gives you 21 blog posts, 8 pages, 3 authors and 7 FAQs, which is enough to see pagination behave and enough to tell whether your index is complete. Every post has a `category`, one of six values, so the filter in task 2c has something to filter on. Check it landed:

```sh
npx sanity documents query '{"blog": count(*[_type=="blog"]), "withCategory": count(*[_type=="blog" && defined(category)]), "page": count(*[_type=="page"]), "author": count(*[_type=="author"])}'
```

Expect `21, 21, 8, 3`. If any of those is 0, the import did not run against the dataset the apps are pointed at. Fix that before anything else, or every task will look broken for the wrong reason.

One of the seeded pages, `/benchmark/nesting`, already carries the newsletter block. That is the page you will wire up in task 1; you can also drop the block onto the homepage in Studio if you'd rather test there.

Add a couple of blog posts of your own on top, and leave at least one as an unpublished draft. You'll want it later.

## 6. Deploy to Vercel — do this before task 2

We ask for a live URL, and you need one anyway. A Sanity webhook can't reach `localhost`, so the whole sync task is untestable until the site is live. Deploy first, build second.

The free plan is fine.

1. Import your fork at https://vercel.com/new.
2. Set **Root Directory** to `apps/web`. This is a monorepo — the default root won't build.
3. Add the same variables from `apps/web/.env`.
4. Deploy, then open the production URL in a private window to confirm it's publicly reachable.

If the build fails on a missing environment variable, that's the variable telling you it's required. Worth reading rather than working around.

Redeploy as you go. You'll be triggering real webhooks against this URL for the rest of the test.

## 7. Algolia

Create an application and an index. That's all we'll say — where the keys live, which key does what, and which one is safe to ship is part of the task.

The webhook end of it gets configured in https://sanity.io/manage. Finding it is also part of the task.

## Commands you'll want

```sh
pnpm dev              # both apps
pnpm dev:web          # Next.js only
pnpm dev:studio       # Studio only

pnpm lint             # Biome
pnpm check-types      # TypeScript
pnpm build            # full build
```

After you change a schema, both of these, in this order:

```sh
cd apps/studio && pnpm extract   # rewrites schema.json from your schema files
pnpm type                        # regenerates types from schema.json
```

`pnpm type` on its own reads the committed `schema.json`, so skipping the extract regenerates types from the old schema and everything still compiles. You'll add a `subscriber` type in task 1 — that's the first time this bites.

## Before you submit

Export your dataset and commit the file:

```sh
cd apps/studio
npx sanity dataset export production ../../dataset.tar.gz
```

We read it alongside your code. A feature that only works against content living on your laptop isn't finished.

Deploy the Studio as well:

```sh
cd apps/studio
npx sanity deploy
```

It asks for a hostname the first time and writes `SANITY_STUDIO_APP_ID` back for you. Set `SANITY_STUDIO_PRESENTATION_URL` to your Vercel URL first, and add the Studio's own URL to **API → CORS origins** in sanity.io/manage or it will not load.

Then check the five things in the README's submitting list: fork link, Sanity invites, Algolia search-only key, live site URL, live Studio URL. And one more, because it is the one people skip: open **API → Webhooks** in sanity.io/manage and confirm the webhook is there, enabled, and pointed at your Vercel URL.
