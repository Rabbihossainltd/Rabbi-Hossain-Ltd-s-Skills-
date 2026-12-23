# Codebase

## Before you edit

- Start from the latest `main`. Rabbi or another session may have changed it.
- Read the repo's own rule and memory files.
- Find every place the change must reach: callers, both layouts, both languages, app and web, admin, tests.
- Search the tests for the old text or value before you change it.

## Writing code

- Smallest change that solves the whole problem. Reuse the project's helper, component or service before you write a new one.
- Keep the structure the repo already has. No new dependency for a few lines.
- Fix the root cause once in shared code, not the symptom on each screen.
- Comments say why, in one line. No comment that repeats the code. Do not delete existing comments you were not asked to change.
- Names and comments in English. Text the user sees goes through the project's language system.
- No debug logs, dead code, backup files or generated junk in a commit.
- Colours, fonts, spacing and motion come from the project's theme file. No new hard-coded values in a screen.

## Structure

**Flutter:** by feature, with shared code in `core`.

```
lib/
  core/       config, i18n, network, theme, ui
  features/
    <feature>/
      data/          repository: talks to the API
      domain/        models
      presentation/  screens and widgets
```

Screens never call the API directly. Shared widgets live in `core/ui`; check there first. MyBase has flatter feature folders, so follow each repo's own shape.

**Laravel:** thin controllers. Business rules live in `app/Services`, helpers in `app/Support`, admin in `app/Filament`. The mobile API is added beside the website routes and reuses the same services.

**Worker and React:** the server owns the rules. Schema changes are added, never edited in place. Independent reads run together.

## Server and data

- Permissions, prices, payment results and limits are checked on the server.
- Payment: verify with the gateway, make every step safe to repeat, and never create a second charge for a live order.
- Send mail and push after the database transaction finishes.
- Validate every input and upload. Rate-limit public forms and codes. Give each limit its own counter.
- Migrations must be safe to run on a live database. Seeders never overwrite admin edits.
- Tell the user the real reason for an error, with what to do next. Do not show raw framework messages.

## Tests and checks

Run the repo's full set, not only the new test. Each CI workflow file is the source of truth.

| Project | Checks |
|---|---|
| Laravel | `php vendor/bin/pint --test`, `php artisan test` |
| Flutter | `dart format --output=none --set-exit-if-changed lib test`, `flutter analyze`, `flutter test` |
| Worker and React | `npm run ci` |
| Rabbi Hossain Ltd website | `npm run ci` |

- New logic gets a test. A bug fix gets a test that failed before it.
- If a check already failed before your change, prove it on clean `main` and say so.
- Never skip or delete a test to make it pass.
- UI work also needs browser or device screenshots: 360 and 390 px, a tablet width, and 1366 px. Check for sideways scroll, long names, icon alignment and sticky parts while scrolling.

## Git and release

1. New branch. Never commit straight to `main`, never force-push it. Where the design skill says "push to main", it means through a merged pull request.
2. Commit title: one plain English sentence that says what the user gets. Body: why, in short lines. If the repo uses Conventional Commits, follow that.
3. Open a pull request and watch the checks until they finish. Fix red checks.
4. For a finished, reversible change on the VintoxBd website, Rabbi's standing instruction is to merge and deploy without asking ("always live korba ask korba na"). Your tool's own permission rules still apply. If it needs approval, ask once.
5. For an app release, follow the newest release rule in that repo's `memory.md`. If it is unclear, ask before publishing.
6. After deploy, open the live pages and confirm the change. A push alone is not done.
7. If the repo has a `memory.md`, record new decisions and lessons there.

## Secrets

- Only in environment variables or the platform's secret store. Never in code, docs, commits, logs, chat or this repo.
- Refer to a key by its name, never its value.
- Never commit `.env`, keystores or service account files.
- If you find an exposed secret, tell Rabbi at once and do not repeat it.
