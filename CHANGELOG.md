# Changelog

All notable changes to the GitHub Analytics Dashboard are listed here, newest first. Versions follow [Semantic Versioning](https://semver.org).

## 0.3.6

- Fix a known vulnerability in `minimatch`, which only the linter uses, and the license links in the README.

## 0.3.5

- The Code of Conduct now comes from the shared `nixrajput/.github` repo.
- Dependabot keeps at most two update PRs open for each ecosystem.

## 0.3.4

- Update Next.js to 16.5.3, which contains the eight security fixes of 16.5.2.
- Update the other dependencies. This fixes the known vulnerabilities in `cross-spawn` and `minimatch`, which only the linter uses.
- Add issue forms, a PR template, contributor guides for AI agents, and scheduled dependency update PRs. Remove the workflow that closed inactive issues.

## 0.3.3

- Move to Node.js 26 and pnpm 12.

## 0.3.2

- Pin the Node.js version in `.nvmrc`.

## 0.3.1

- Hide the contribution calendar, the streaks and the starred count for other users, because GitHub can include private activity in them.

## 0.3.0

- Sign in with a GitHub App. Every visitor uses their own token and sees private data only in their own statistics.

## 0.2.0

- Keep the GitHub token on the server, and update the dependencies.

## 0.1.1

- Update Next.js and React to fix vulnerabilities in React Server Components.
