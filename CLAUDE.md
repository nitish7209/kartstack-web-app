# kartstack-web-app

Part of the kartstack project, a DevOps learning shop. See the README for what this repo does.

## Rules for this repo
- React, TypeScript strict, Vite. No `any`. Component files are `PascalCase.tsx`, everything else `kebab-case`.
- No hardcoding: API and Auth0 values come from `/config.json` at startup, so one image runs in every environment.
- Group by feature in `src/features/<feature>/`. Shared UI in `src/components/` never imports from features.
- The API client in `src/api/generated/` is made from the service's `openapi.json`. Never edit it by hand.
- Auth0 tokens stay in memory, never in localStorage.
- Every page has loading, empty and error states, works with a keyboard and on phones.
- One-line comment above every function and hook. Tests next to the file, Playwright in `e2e/`.

## Full rules and layout
- Coding rules: https://github.com/nitish7209/kartstack-docs/blob/main/RULES.md
- Folder layout: https://github.com/nitish7209/kartstack-docs/blob/main/STRUCTURE.md
- Design and plans: https://github.com/nitish7209/kartstack-docs

## Always
- No secrets in git. Never log secrets. Commit only `.env.example` with fake values.
- Commit titles: `type(scope): Subject` with an uppercase subject. One task, one commit.
- Ask the owner before pushing or doing anything that costs money.
- Explain things in simple English. The owner writes the code, Claude writes the failing test and reviews.
