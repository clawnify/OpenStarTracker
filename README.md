# OpenStarTracker

**See how your open-source repos are doing, with the history GitHub throws away.**

[![Deploy to Clawnify](https://app.clawnify.com/deploy-button.svg)](https://app.clawnify.com/deploy?repo=clawnify/OpenStarTracker)

Part of the [Clawnify v1 library](https://www.clawnify.com/v1/github-star-tracker?utm_source=github&utm_medium=readme&utm_campaign=OpenStarTracker): working internal apps you add to your workspace and adapt to your business.

An open-source app template provided by [Clawnify.com](https://clawnify.com).

GitHub shows you a star count and fourteen days of traffic. Ask it how many
stars a repo had in March, or where last month's visitors came from, and it has
nothing to tell you. OpenStarTracker writes it all down every day, so the
answer is still there when you want it.

Point it at a GitHub user or organisation and it tracks every public repo.

## What it shows

- **Stars over time**, per repo and for the whole account. The first sync
  rebuilds each repo's curve from GitHub's star history, so you get history
  from day one, not from the day you installed it.
- **Who is rising**: stars gained this week and this month, ranked.
- **Views and clones per day**, kept long after GitHub's 14-day window closes.
- **Where visitors come from** (Google, chatgpt.com, a blog post, Hacker News)
  and which pages they read.
- **Forks and open issues** per repo, per day.
- **Home-page widgets** in Clawnify: total stars, stars this week, the 90-day
  curve, this month's risers, views per day, top referrers.

## How it works

```
Every day at 03:00 UTC (or when you press Refresh)
  └─ list the account's public repos        1 call per 100 repos
       ├─ write today's stars, forks, issues for every repo
       └─ for each tracked repo, 10 at a time
            ├─ views, clones, referrers, pages   (needs a token)
            └─ star history, the first time only
```

Everything is stored in the app's own SQLite database. Nothing leaves it except
the calls to GitHub's API.

## GitHub access

The app needs a GitHub token, for two reasons:

1. **Rate limits.** Stars, forks and issues are public, but without a token
   GitHub allows 60 requests an hour per IP address. A Cloudflare Worker shares
   its outbound address with many others, so that allowance is usually gone
   before the app asks for anything.
2. **Traffic is private.** GitHub only shows views, clones, referrers and
   popular pages to someone who can push to the repo.

Create a [fine-grained token](https://github.com/settings/personal-access-tokens/new)
with:

- **Resource owner: the account you track.** For an organisation, pick the
  organisation itself, not your own account: a token you own cannot read an
  organisation's traffic, and the owner cannot be changed later.
- **Repository access: All repositories.** "Public repositories" is a fixed
  read-only grant that cannot carry the permission below, so stars work and
  traffic never will.
- **Permissions: Administration, Read-only, in the Repositories group.** Not
  the Administration in the Organizations group, which is a different
  permission. Nothing else; every permission on the token is read-only.
- **An expiry of a year or less** if the organisation limits token lifetime,
  and an owner's approval if it requires one (until then GitHub treats the
  token as public-only).

Then set it as `GITHUB_TOKEN`: in Clawnify under Settings → Environment
Variables, or as a Worker secret anywhere else. When GitHub still refuses,
Settings shows its exact reason.

## Run it locally

```bash
pnpm install
echo "GITHUB_TOKEN=github_pat_..." > .clawnify/.dev.vars
pnpm dev                                                   # http://localhost:5173
```

Enter an account, and the first sync starts on its own. Outside Clawnify there
is no daily scheduler, so press Refresh to read GitHub.

```bash
pnpm test        # unit tests
pnpm typecheck
pnpm build
```

## Stack

React 19, Tailwind v4 and Vite in front; Hono on Cloudflare Workers with a D1
(SQLite) database behind. The API is described at `/api/openapi.json` and
`/llms.txt`, so an agent can read it without separate docs.

<!-- clawnify:access:start -->
## Sign-in and access

On [Clawnify](https://clawnify.com), sign-in, access and roles are run by the platform, not written into this app: they are the code where one mistake exposes your data.

- **One sign-in for every app.** Your team signs in to Clawnify once. This app has no login page, password reset or user table of its own.
- **Private by default.** Only your workspace's members and agents can open it. Every other request is refused before it reaches the app's code. Owners can require two-factor sign-in.
- **People and roles.** Each request carries the verified person (`user(c)` from `@clawnify/app`), and `members(env)` (0.4.20 and later) lists the workspace with names, photos and roles. `hasRole(c, "admin")` keeps an action to admins on Team plans and above.
- **Public only where declared.** As shipped, `clawnify.json` opens these paths to anyone under `api.public_routes`: `/api/queue/sync` (POST). Everything else stays private.

Running this app outside Clawnify? There is no sign-in in the code, so put your own in front of it. [How access works](https://docs.clawnify.com/concepts/apps/#who-can-open-your-app)
<!-- clawnify:access:end -->

## License

MIT
