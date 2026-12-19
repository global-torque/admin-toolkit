# Repository guide

## Ownership

This package owns reusable browser behavior for Django administration, including Alpine.js and HTMX integration. Django server policy and complete application workflows belong to consuming applications such as `admin-web`.

## Applicable skills

Before planning, implementation, testing, or review of relevant work, load and apply matching skills in your own session. Use `open-source-quality-steward` for reusable package or public API work, `playwright` for Playwright checks, and `python-pro` only for `scripts/render-django-fixtures.py`.

## Framework documentation

For Alpine.js or htmx integration decisions, every role, including architecture and review roles, must read the relevant Alpine.js documentation and htmx documentation and inspect matching package source. Verify against the versions declared and resolved by `package.json` and `pnpm-lock.yaml` (currently `alpinejs@3.14.9` and `htmx.org@2.0.11`); this package owns browser adapters, not host application workflows.

## Source map and contracts

`src/index.ts` is the package-root entry and maps to `dist/index.js`; `package.json` also exposes named feature subpaths, such as `./htmx` for `src/htmx.ts`. `src/` contains reusable browser behavior, while `docs/`, `fixtures/`, and `scripts/` support documentation, examples, and package validation. Keep browser helpers framework-boundary aware and do not move server-side authorization or business rules into this package.

## Verification

The assigned check role is `ts_vue_check`. Use Node and pnpm versions declared by `package.json` and `pnpm-lock.yaml` (`pnpm@10.33.0`). Non-mutating checks include `pnpm run lint`, `pnpm run format:check`, and `pnpm run typecheck`. `pnpm run build` runs `node scripts/build.mjs`, removes `dist/`, emits TypeScript output, and writes styles. `pnpm run test:run` runs `test:django`, which invokes that build before its tests. Treat build and test as generated-output-changing checks; run them only when their local effects are understood and authorized. `pnpm run browser:install` downloads browsers and is not a check.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility                                | Agent source                        |
| ----------------------------------------------------- | ----------------------------------- |
| Primary-owned steps and decisions                     | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout`                             |
| Approved review remediation                           | `fixer`                             |
| Specialist review (optional)                          | `review`                            |
| Independent report synthesis                          | `review-consensus`                  |
| Repository verifications                              | `ts_vue_check`                      |
| Execute required checks                               | `ts_vue_check`                      |
| Review-fix verification only                          | `verify`                            |
| Test-value review                                     | `test-value-review`                 |
