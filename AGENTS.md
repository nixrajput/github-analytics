# AI agent guidelines

## Project

**github-analytics** is a Next.js dashboard that shows GitHub statistics for any user. Visitors sign in through a GitHub App, and every request to GitHub uses the visitor's own token. It runs on Vercel at `https://github-analytics-dashboard.vercel.app`. There is no database: the session lives in one encrypted cookie.

| Path | What it does |
| --- | --- |
| `auth.ts` | Auth.js setup: the GitHub provider, the session cookie, token refresh and revoke |
| `proxy.ts` | Sends visitors without a session to `/sign-in`. It skips `/api` |
| `app/api/auth/[...nextauth]/route.ts` | Auth.js routes, plus the redirect after a GitHub App installation |
| `app/api/github/route.ts` | The only way to GitHub data: checks the session and the input, then runs one of the fixed queries |
| `lib/graphql/queries.ts` | The fixed GraphQL queries |
| `lib/public-stats.ts` | `publicOnly` removes private data from the statistics of other users |
| `lib/github-token.ts` | Refreshes and revokes the visitor's token |
| `hooks/use-github-data.ts` | Calls `/api/github` from the browser and merges the years |
| `lib/transform.ts`, `lib/markdown.ts` | Turn the responses into the numbers on the page and into the copied Markdown |
| `components/ui/` | shadcn/ui components. Many are unused |

## Commands

Use Node.js 26 (`.nvmrc`) and the pnpm version in `packageManager`.

```bash
pnpm install --frozen-lockfile
pnpm dev      # http://localhost:3000
pnpm lint
pnpm build    # also checks the types
pnpm test
```

Run lint, build and test before you call a change done. CI runs the same three. They need no secrets: the tests set dummy `AUTH_` values and stub GitHub. A real sign-in needs a GitHub App and the variables in the README.

## Rules that protect visitors

Break one of these and a visitor's token or private data can leak. The tests in `tests/` cover most of them. Never weaken a test to make a change pass.

1. **The GitHub tokens never reach the browser.** They live only in the encrypted, HttpOnly session cookie. Do not add a `session` callback in `auth.ts` that returns `access_token` or `refresh_token`, because `/api/auth/session` sends its result to the browser.
2. **Keep `import 'server-only'`** in `lib/github-token.ts` and `lib/graphql/client.ts`. It makes the build fail if a client component imports them.
3. **Never give an `AUTH_` variable a `NEXT_PUBLIC_` prefix.** Next.js copies those values into the JavaScript for the browser. There is no shared `GITHUB_TOKEN` either. Do not bring one back.
4. **`/api/github` checks the session itself.** `proxy.ts` skips every `/api` route, so a new route there is public until it checks the session.
5. **The server decides who the viewer is.** `own` in `app/api/github/route.ts` compares the requested username with `login` from the session cookie. Never read `own`, `privacy` or the viewer from the request body.
6. **Other users' statistics hold public data only**, even if the viewer's token can see more, for example as a collaborator. Two layers do this, and both must stay: the query asks for public repositories (`privacy: $privacy`), and `publicOnly` filters the response.
7. **Decide the visibility of every new GraphQL field.** If GitHub has no public-only filter for it, put `@include(if: $own)` on it and remove it in `publicOnly`. The contribution calendar and the starred count work this way. Add a test for another login to `tests/github-route.test.ts`.
8. **The browser sends the name of a query, never a query.** The names are the keys of `QUERIES`.
9. **Every `/api/github` response is `private, no-store`.** Use the `json` helper in the route. Never cache a response on the server, because it can hold one visitor's private data.
10. **Return only GitHub's own GraphQL error message.** `ClientError.message` also holds the response headers and body.

## Things that are easy to break

- **`/api/github` never refreshes a token.** It reads the cookie with `getToken` and answers 401 if the token has expired. `use-github-data.ts` therefore calls `/api/auth/session` once before its parallel requests. Without that call, statistics fail when the 8-hour token ends. A refresh inside `/api/github` would let parallel requests race for the same refresh token.
- **`undefined` means "hidden", not zero.** For other users, the calendar, the streaks and the starred count are missing. Show them with `orHidden` from `lib/utils.ts`, and never default them to `0`.
- **The callback route has a special case.** After an App installation, GitHub calls it with `setup_action` and without the sign-in state. The route sends those visitors to `/` before Auth.js rejects the request.
- **`next-auth` is a beta (`5.0.0-beta`).** Its `latest` tag on npm is version 4, which has another API. Do not "update" to it.
- **Update `next`, `eslint-config-next` and `@next/swc-wasm-nodejs` together.** Next.js releases them as one version.

## Dependencies and CI

- Pin every dependency to an exact version and commit `pnpm-lock.yaml`. Upgrade a dependency only when the task asks for it, also if a Next.js reminder suggests an upgrade.
- `build` and `version bumped` are required checks. Never rename those jobs.
- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`. A new run must never cancel a release.
- Set `persist-credentials: false` on each checkout. Never use `pull_request_target`.

## Conventions

- Write Conventional Commits. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Raise `version` in `package.json` in every PR that changes more than `.github/` or `.nvmrc`, and add an entry to `CHANGELOG.md`. After the merge, `release.yml` creates the tag and the GitHub release.
- Write one line per paragraph and per list item in Markdown. Never use an em dash.
- Write comments that explain why, not what.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
