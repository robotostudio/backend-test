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

Scope: the schema and the route, tested with `curl`. There's an unwired newsletter block in `packages/sanity-blocks` — leave it alone. You're not sending an email either. Storing it is the whole job.

### 2. Move search onto Algolia

This is the real task. Three pieces that have to work together.

**a. Sync.** A Sanity webhook fires when content changes. A route in your app receives it and updates the Algolia index.

- Verify the delivery actually came from Sanity. An unauthenticated endpoint that writes to your index is not acceptable, and we will check. Sanity gives you more than one way to do this and we're happy with any of them, as long as it fails closed and the comparison isn't a plain `===` on a secret.
- Publishing a post puts it in the index. Editing it updates it. Unpublishing or deleting it takes it out.
- **Drafts must never appear in search results.**
- Sanity may deliver the same event more than once. Twice must not mean two entries.
- The webhook fires for content types you don't care about. Those must not crash the route.

**b. Backfill.** Your index starts empty and your dataset doesn't. Write something that gets existing content in — a script, a route, your call. It must be safe to run twice.

**c. Search.** Rewrite `/api/blog/search` to query Algolia instead of Fuse.

- Keep the existing `q` parameter working.
- Add pagination. The current route hardcodes ten results and offers no way to reach the eleventh.
- The existing caller is `apps/web/src/hooks/use-blog-search.ts` and it expects a bare array. Changing the response shape is fine — update the hook with it. Leaving it broken is not.
- Add one filter of your choosing — author, tag, date, whatever you can justify.
- The endpoint is public and every call now costs money. Deal with that.
- The Algolia **admin** key must never reach the browser. Search-only keys exist for a reason.

### 3. An SEO and indexing view inside Studio

Everything so far has been backend code. This one is Studio work, and it's where most people find out how much of Sanity they actually know.

The SEO fields already exist — `apps/studio/utils/seo-fields.ts`, spread into `blog` and the other document types. Editors fill them in blind. They can't see what they're producing and they can't see whether it worked.

Give a blog post a second tab, next to the editor, that answers three questions about the document currently open:

**How will this look in search results?** A preview of the title and description as a search engine would render them, truncation and all. `seoTitle` and `seoDescription` where they're set, sensible fallbacks where they aren't.

**Is anything wrong with it?** A short list of checks with clear pass or fail. Description too short, missing title, `seoNoIndex` quietly switched on, no image. The schema already has an opinion about description length — go and find it rather than inventing your own number.

**Is this post actually in the search index right now?** Ask Algolia, from the pane, and say. Found or not found. And when the index disagrees with the document — published but absent, or `seoNoIndex` set but present anyway — say that too, loudly.

Two things we'll be checking:

- **It updates as the editor types.** Not on save, not on publish. Someone editing a description watches the preview and the character count move. This is the part that separates people who have built a Studio component from people who have read about one.
- **Whatever key you use to reach Algolia from here runs in a browser.** Choose accordingly.

`apps/studio/components/url-slug/validation-messages.tsx` is an existing custom component, and `apps/studio/structure.ts` is where Studio's navigation gets assembled. Both are worth reading first. The Studio already depends on `@sanity/ui` — use it, so your tab looks like it belongs.

This one has a nice side effect: build it properly and it becomes the tool that tells you whether task 2 works.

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

Paste real terminal output, real JSON, real screenshots. Seven and eight want a short screen recording or a couple of before-and-after shots — a still frame can't show something updating as you type. We read all of this closely.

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

We need to open four things: your code, your content, your index, and the site running. If one is missing or locked we can't review what you did, and we'll have to pass. Check all four before you reply.

1. **Code.** Your fork is public, so just send the link. Nothing to invite us to.
2. **Content.** In sanity.io/manage, open your project → **Members → Invite** and add `hrithik@robotostudio.com` and `jono@robotostudio.com`.
3. **Search index.** Send your Algolia application ID, index name, and a **search-only** key so we can query it ourselves. Not the admin key. Ever.
4. **The running site.** Deploy to Vercel and send the production URL. It must be publicly reachable — open it in a private window before you send it. Don't invite us to your Vercel team; the URL is all we need.
5. Include your dataset export (see [SETUP.md](SETUP.md)), `VERIFY.md` and `NOTES.md` in the repo.
6. Reply to the email with the fork link, the production URL, and roughly how long you spent.

## What happens next

We'll book **an hour** to walk through it together. You'll share your screen and talk us through what you built. We'll ask why, we'll ask you to break something and watch you find it, and we'll probably change a constraint partway through to see how you think about it.

The conversation matters more than the code. Somebody who finished half of this and can defend every line does better here than somebody who finished all of it and can't.

## A few honest notes

- Ten hours is a real number, not a polite one. Nobody is timing you, and we'd rather you stopped than crunched.
- Not finishing everything is normal and expected. If you have to choose, task 2a and task 3 are worth more to us than task 1.
- If something in the setup is broken, that's on us — email and we'll fix it. Fighting the tooling isn't the test.
- If you decide not to do this, just tell us. No hard feelings, and we'd rather know.
