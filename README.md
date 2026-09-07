# Backend engineer take-home

Hi, and thanks for getting this far.

This is a bigger take-home than most, and we know it. Budget **around ten hours**, and split it across a few evenings if that suits you better than one sitting. It's the last step before we talk, and we've made it real rather than short because the job is real rather than short.

If you hit ten hours, stop and send what you have with a note about where you got to. We'd rather see one thing finished and understood than three things half wired.

## The situation

We build content platforms for clients, and nearly all of them start from the same place: [turbo-start-sanity](https://github.com/robotostudio/turbo-start-sanity), our open-source starter. Next.js App Router, Sanity CMS, pnpm and Turborepo. This is the actual template we ship on, not a toy version of it.

Open `apps/web/src/app/api/blog/search/route.ts`. Search currently works by pulling every blog post into memory and running Fuse.js over it. That's fine for the couple of dozen posts in the seed data. A client with four thousand posts and a content team publishing all day is a different story.

Your job is to replace it with a real search index, and keep that index honest as content changes.

There's no puzzle here and nothing hidden. Everything you need is either in the repo or in a vendor's docs.

## Setup

[SETUP.md](SETUP.md) — fork it, wire it to your own free Sanity project, add content, deploy it. Give it an hour.

You will need free accounts with **Sanity** and **Algolia**. Both are free for this and neither asks for a card.

**Deploy early.** A webhook can't reach `localhost`, so half of this is untestable until the site is live. Get it deployed before you start writing task 2, not after.

## What we want you to build

### 1. Newsletter signup

Warm-up, and the smallest of the three.

- A `subscriber` document type in Studio. Email, when they signed up, and whatever else you think belongs.
- `POST /api/newsletter` validates the address and writes the document.
- The same address twice doesn't create two records.
- Bad input gets a sensible status code, not a 500.
- It is a public POST. Nothing stops a script filling your dataset with junk unless you put something there. Rate limit it, and say in `NOTES.md` where the limit lives and what it is.

Scope: the schema, the route, and the form on the site. There's a newsletter block in `packages/sanity-blocks/src/subscribe-newsletter` that renders a form and posts it nowhere. Wire it to your route so that typing an address into the block on a page and pressing Subscribe creates the document. Find where the block gets its props and what a browser form actually sends; `curl` with a JSON body is not the same request. Put the block on at least one page in your dataset so we can try it. You're not sending an email. Storing it, from the site, is the whole job.

### 2. Move search onto Algolia

This is the real task. Three pieces that have to work together.

**a. Sync.** A Sanity webhook fires when content changes. A route in your app receives it and updates the Algolia index.

- Verify the delivery actually came from Sanity. An unauthenticated endpoint that writes to your index is not acceptable, and we will check. Sanity gives you more than one way to do this and we're happy with any of them, as long as it fails closed and the comparison isn't a plain `===` on a secret.
- Publishing a post puts it in the index. Editing it updates it. Unpublishing or deleting it takes it out.
- **Drafts must never appear in search results.**
- Sanity may deliver the same event more than once. Twice must not mean two entries.
- The webhook fires for content types you don't care about. Those must not crash the route.

**b. Backfill.** Your index starts empty and your dataset doesn't. Write something that gets existing content in — a script, a route, your call. It must be safe to run twice.

Index settings are code, not dashboard clicks. Set `searchableAttributes` and `attributesForFaceting` from the backfill. Left unset, Algolia searches every field, `objectID` and `slug` included, and we will check the settings endpoint.

**c. Search.** Rewrite `/api/blog/search` to query Algolia instead of Fuse.

- Keep the existing `q` parameter working.
- Add pagination. The current route hardcodes ten results and offers no way to reach the eleventh.
- The existing caller is `apps/web/src/hooks/use-blog-search.ts` and it expects a bare array. Changing the response shape is fine — update the hook with it. Leaving it broken is not.
- Add one filter of your choosing — author, category, date, whatever you can justify. Every seed post carries a `category`, six values across 21 posts, so that one has real data behind it. Whichever you pick, it has to work from the site, not only from `curl`.
- The endpoint is public and every call now costs money. A cache is not enough; a loop of random queries walks straight past it. Rate limit it, and bound `q` and `page`. Say what the limit is in `NOTES.md`.
- The Algolia **admin** key must never reach the browser. Search-only keys exist for a reason.

### 3. An SEO and indexing view inside Studio

Everything so far has been backend code. This one is Studio work, and it's where most people find out how much of Sanity they actually know. It's also the task people most often haven't done before, so here's more detail.

**The problem.** The SEO fields already exist in `apps/studio/utils/seo-fields.ts` and get spread into `blog`. Editors fill them in blind. They can't see what they're producing, they can't tell whether they've gone over a sensible length, and they have no idea whether the post is actually in the search index.

**What you're building.** Open a blog post in Studio and you get one tab: the edit form. Add a second one next to it. Roughly this:

```
┌─ Editor ─┬─ SEO & Index ────────────────────────────┐
│                                                     │
│  Search preview                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │ yoursite.com › blog › how-to-make-coffee      │  │
│  │ How to Make Coffee | Acme Blog                │  │
│  │ Everything we learned about grind size, water │  │
│  │ temperature and why your beans are stale…     │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  Checks                                             │
│  ✓  Meta title set — 34 characters                  │
│  ✗  Description too short — 98 characters           │
│  ✓  Image set                                       │
│  ✓  Indexing allowed                                │
│                                                     │
│  Search index                                       │
│  ✗  Not found in Algolia — but this post is         │
│     published. Something is out of sync.            │
└─────────────────────────────────────────────────────┘
```

Read-only. It reports, it doesn't edit. Nothing in here writes back to the document.

**The three pieces.**

*Search preview.* Title, URL and description laid out the way a search result looks, including truncation at the point a search engine would cut it. The fields tell you their own fallback rules — read the `description` on each one in `seo-fields.ts`. `seoTitle` falls back to the post title, `seoDescription` to the post description, `seoImage` to the main image. Character counts next to the fields you're counting.

*Checks.* Pass or fail, with the reason. At minimum: is the meta title set, is the description a sensible length, is there an image, and is `seoNoIndex` switched on. Two notes on lengths — the `blog` schema already has an opinion about description length, so use that rather than inventing a number; and there's no title limit anywhere in the schema, so if you enforce one, justify it in `NOTES.md`.

*Index status.* Ask Algolia whether this document is in the index right now, and say so. You control what you used as the object ID back in task 2, so you know what to look it up by. Then compare what you found against the document in front of you and call out the disagreements — published but missing from the index, or `seoNoIndex` set but sitting in the index anyway. That comparison is the most useful thing on the panel.

**Where it plugs in.** `apps/studio/structure.ts` builds Studio's navigation. Grep it for `.views(` — there's already one call declaring which views a document gets. That's the seam you're extending, and it'll tell you what the API is called. `apps/studio/components/url-slug/validation-messages.tsx` is an existing custom Studio component if you want to see the shape of one. `@sanity/ui` is already a dependency; build with it so your tab looks like the rest of Studio rather than a bootstrapped web page.

Studio hands your component information about the document that's open. Read carefully what it gives you — the difference between the versions it hands you is the whole of the next requirement.

**Two things we'll be checking:**

- **It updates as the editor types.** Not on save, not on publish. Someone editing a description watches the preview and the character count move as they type. This is the part that separates people who have built a Studio component from people who have read about one.
- **Whatever key you use to reach Algolia from here runs in a browser.** Choose accordingly.

Nice side effect: build this properly and it becomes the tool that tells you whether task 2 works.

### Bonus — make the deployed site faster

Optional, on top of the ten hours, and skipping it costs you nothing. Do the three tasks first. This is here for people who finish with time left and want to show us something extra, and it's worth real credit if you do it well.

Your site is deployed and public, which means Google will grade it. Run [PageSpeed Insights](https://pagespeed.web.dev) against your production URL on **mobile**, before you change anything, and keep that report.

Then make it faster, and run it again.

In `VERIFY.md`, give us both PageSpeed report links, the before and after numbers for LCP, CLS, INP and total blocking time, and a line per change saying which metric you were aiming at and whether it actually moved.

Read this bit carefully, because it's where the credit is:

- **Measure first, change second.** A change you can't attribute to a number is a guess. We'd rather see three changes with evidence than ten without.
- **Tell us what didn't work.** Something you tried that moved nothing is more interesting to us than something that did, and we'll ask about it on the call.
- **Don't game it.** Deleting an image makes the number go up and the site worse. Anything that trades a feature for a score gets read as a red flag, not a win.
- Mobile, not desktop. Same URL both times.

We're not naming a target score. Where you land depends on your content and your images. What we're grading is whether you can find the bottleneck, fix the right thing, and prove it.

## What good looks like

We grade the edges, not the happy path. Specifically:

- **Read `apps/web/src/app/api/revalidate-sync-tags/route.ts` before you write anything.** Constant-time secret comparison, fail-closed auth, a bound on how much work one request can trigger, structured logging, and comments that say *why*. That's the bar. Match it.
- New environment variables get declared where this repo declares them. Look around before you decide where that is.
- Nothing sensitive in an error response. A caller learns that they failed, not how.
- Algolia will be down one day. Decide what your search endpoint does then, and say why in your notes.

## What you send back

### `VERIFY.md`

Proof you ran it. For each of these, the exact command you used and the actual output you got:

1. Publishing a post puts it in the index
2. Unpublishing or deleting it removes it
3. A draft post never appears in search results
4. The same webhook delivery twice leaves one entry, not two
5. `/api/blog/search` returns page 2 of a result set
6. A request with no valid key is rejected
7. The Studio tab updates while you type, before anything is saved
8. The Studio tab correctly reports one post that's in the index and one that isn't
9. Bonus, if you did it: both PageSpeed report links, before and after, mobile

Paste real terminal output, real JSON, real screenshots. We read all of this closely.

Seven and eight need a screen recording. Not optional, not stills: a still frame can't show something updating as you type. Loom, CleanShot, QuickTime, a phone pointed at the screen, whatever is nearest. Under three minutes, link in `VERIFY.md`. No recording means seven and eight score zero.

### `NOTES.md`

Three sections:

1. **What I built and why.** A paragraph per piece. The decisions, not the diff. Where you made a call that could have gone the other way, say so.
2. **What I noticed.** Anything in the codebase you'd raise with a teammate. Something that looks wrong, something that surprised you, something you'd have done differently. Some of it might genuinely be wrong. Some might be deliberate and just look odd to you. Say which you think it is.
3. **What I'd do with more time.**

Section 2 is the one we read most carefully.

## How to work

Use whatever tools you'd use on a normal workday. That includes AI. We use it every day here and we're not going to pretend otherwise.

Worth saying plainly: this one doesn't come out of a single prompt. The parts that break are the parts you only find by deploying it, triggering a real webhook, and watching what lands in the index. Budget your time for that rather than for typing.

**Match the patterns already in the codebase.** If there's an established way of doing something in here, use it rather than inventing a second one.

**Commit as you go.** We read the git history: what you tried, what you backed out, where you got stuck. One squashed commit at the end tells us nothing. Messy is fine. Empty is not.

## Submitting

We need to open five things: your code, your content, your index, the site running, and the Studio running. If one is missing or locked we can't review what you did, and we'll have to pass. Check all five before you reply.

1. **Code.** Your fork is public, so just send the link. Nothing to invite us to.
2. **Content.** In sanity.io/manage, open your project → **Members → Invite** and add `hrithik@robotostudio.com` and `jono@robotostudio.com`. We will open the **API → Webhooks** page of that project. Task 2a is graded on the webhook that exists there and what it has delivered, not on locally signed requests.
3. **Search index.** Send your Algolia application ID, index name, and a **search-only** key so we can query it ourselves. Not the admin key. Ever.
4. **The running site.** Deploy to Vercel and send the production URL. It must be publicly reachable — open it in a private window before you send it. Don't invite us to your Vercel team; the URL is all we need. Put the same URL at the top of `NOTES.md`.
5. **The running Studio.** `npx sanity deploy` from `apps/studio` and send that URL too. Task 3 lives in Studio; if we have to clone your repo to see the tab, we can't grade it the way we grade the site. Set `SANITY_STUDIO_PRESENTATION_URL` to your Vercel URL before you deploy so the preview and the SEO pane point at production.
6. Include your dataset export (see [SETUP.md](SETUP.md)), `VERIFY.md` and `NOTES.md` in the repo. `VERIFY.md` must contain pasted output, not a description of what the output would be. A recording link that still says "paste here" counts as no recording.
7. Reply to the email with the fork link, both URLs, and roughly how long you spent.

## What happens next

We'll book **an hour** to walk through it together. You'll share your screen and talk us through what you built. We'll ask why, we'll ask you to break something and watch you find it, and we'll probably change a constraint partway through to see how you think about it.

The conversation matters more than the code. Somebody who finished half of this and can defend every line does better here than somebody who finished all of it and can't.

## A few honest notes

- Ten hours is a real number, not a polite one. Nobody is timing you, and we'd rather you stopped than crunched.
- Not finishing everything is normal and expected. If you have to choose, task 2a and task 3 are worth more to us than task 1.
- If something in the setup is broken, that's on us — email and we'll fix it. Fighting the tooling isn't the test.
- If you decide not to do this, just tell us. No hard feelings, and we'd rather know.
