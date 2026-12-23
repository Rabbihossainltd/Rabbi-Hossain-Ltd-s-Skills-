# Security: audit and fix

One user never sees another user's data. Nobody can guess their way in. Nothing leaks.

## When

- **Full audit:** when Rabbi asks, and before the first launch of a project.
- **Changed parts only:** before releasing work on sign-in, accounts, payment, uploads, messages, admin, an API or the database.

## How to audit

1. List every way in: pages, API routes, webhooks, admin actions, uploads, realtime channels, database rules, deep links.
2. For each one, write down who may use it, whose data it returns, and where the server checks that.
3. Go through every check below. Mark each one: safe, problem, does not apply, or not tested. Say what proves it: a file and line, or a test.
4. Prove a problem with a test before fixing it. Reading the code alone is a suspicion.
5. Fix, then run "After a fix".

Test on a local or preview copy with your own test accounts. On the live site, do only harmless checks with test accounts: no guessing attacks, no load tests, and no opening of real people's data.

## Checks

### 1. One user cannot see another user's data

- [ ] Every read, edit, delete and download checks on the server that the record belongs to this user. Hiding a button is not protection.
- [ ] Test with two accounts, A and B. Sign in as A and use B's ID in every address, form and API call: profile, order, invoice, certificate, course, message, file, notification. Each one must be refused, and the answer must not show that the record exists.
- [ ] Repeat as a guest, and with a lower role: student to employee, employee to admin.
- [ ] Lists, search, counts, exports and autocomplete return only what the user may see.
- [ ] The user ID, role, price and status come from the server, never from the request.
- [ ] A form cannot set extra fields such as `role`, `is_admin`, `price` or `user_id`.
- [ ] Private pages and answers are not stored in a shared cache. Sign-out clears the app's saved data, and the next account on that phone sees nothing old.
- [ ] Realtime channels, calls and push notifications reach only the people in that conversation.

### 2. Nobody can guess their way in

- [ ] Limits exist on sign-in, sign-up, one-time codes, password reset, account linking, coupon codes and contact forms.
- [ ] The limit counts by account and by IP address. Changing one does not reset the other.
- [ ] Wrong tries lead to a wait. VintoxBd account linking is the pattern: five wrong tries, then a pause.
- [ ] The limit is on the server and also covers the API, not only the web page.
- [ ] One-time codes are random, expire soon, work once and are cancelled after too many wrong tries.
- [ ] Sign-in and password reset give the same answer whether or not the account exists.
- [ ] Links to private things use long random values, not 1, 2, 3.
- [ ] A real user is not locked out for good by someone else's wrong tries.

### 3. Sign-in and sessions

- [ ] Passwords are stored only as a strong hash.
- [ ] The session ID changes after sign-in. Sign-out ends the session on the server.
- [ ] A password change or a blocked account ends the other sessions and tokens.
- [ ] Cookies are `Secure`, `HttpOnly` and `SameSite`. Forms have CSRF protection.
- [ ] Google and Firebase tokens are verified on the server: signature, project and expiry.
- [ ] The admin panel checks the role on every page and action, not only at sign-in.

### 4. Nothing leaks

- [ ] No key, password or token in code, git history, the built website, the APK, logs or error messages.
- [ ] The website and app contain only keys that are meant to be public, and those are restricted.
- [ ] API answers contain only the fields the screen needs. No password hash, token, other people's phone or email, or internal note.
- [ ] Debug mode is off in production. An error page shows no code, query or path.
- [ ] `.env`, `.git`, backups, logs and source maps cannot be opened from the web.
- [ ] Private files are not at a public address. They use a permission check or a link that expires.
- [ ] Logs and analytics hold no passwords, codes, tokens or message text.

### 5. Input and uploads

- [ ] Database queries use bound values. No user text is joined into a query or command.
- [ ] User text is escaped on the page. Allowed HTML is cleaned first.
- [ ] Uploads are checked by real content, size and type, get a new name, and cannot run as code.
- [ ] A URL given by a user cannot make the server open internal addresses.
- [ ] Redirects and web views open only allowed domains.

### 6. Payment

- [ ] The server calculates the amount and confirms the payment with the gateway.
- [ ] The webhook signature is checked. The same event twice gives one result.
- [ ] A course opens only after a confirmed payment. A user cannot confirm their own order.
- [ ] Two requests at the same moment cannot use a coupon, a refund or the last seat twice.

### 7. Server and packages

- [ ] HTTPS everywhere. Security headers are present: CSP, HSTS, `nosniff` and frame protection.
- [ ] CORS allows only our own domains.
- [ ] Packages have no known serious vulnerability.
- [ ] Database backups exist, are private, and a restore has been tested.
- [ ] Admin actions, role changes and refunds are written to an audit log.

## Where to look

| Stack | Look at |
|---|---|
| Laravel and Filament | `php artisan route:list` for routes without `auth` or `throttle`, policies, `$fillable` and `$guarded`, `{!! !!}`, `DB::raw`, `APP_DEBUG`, Filament `canAccess` and resource policies, `composer audit` |
| Supabase | Row Level Security on every table, storage bucket rules, `security definer` functions, the security advisor. The service role key is never in the app |
| Firebase | Firestore and Storage rules, App Check, authorised domains |
| Cloudflare Worker | An auth check on every route, D1 `.bind()`, R2 file access, Durable Object room membership, `wrangler secret` |
| Flutter and Kotlin | Token in secure storage, no secret in the APK, exported activities, deep links, web view domains, no sensitive logs |
| React and static sites | `dangerouslySetInnerHTML`, `innerHTML`, tokens in `localStorage`, keys in the built files, `npm audit` |

## Fix order

| Level | Example | Do |
|---|---|---|
| Critical | Another user's data opens, admin without permission, a secret is public, payment can be faked | Tell Rabbi at once and fix it first |
| High | No limit on sign-in or codes, script can be put on a page, unsafe upload | Fix in the same task |
| Medium | Missing header, too much detail in an error | Fix in the same task, after the ones above |
| Low | Small hardening | List it for Rabbi |

- Fix the cause in the shared place, then search for the same mistake in every route, in the app and in the website.
- Keep existing features and the design unchanged.
- Ask Rabbi before: changing a key or password, signing everyone out, deleting data, blocking users, or anything that costs money.
- A leaked key must be replaced at its provider. Deleting it from the code is not enough, because git history keeps it.

## After a fix

1. Add a test that fails without the fix, such as "user A cannot open user B's order".
2. Repeat the attack. It must fail.
3. Check that the real owner, employee and admin can still do their work.
4. Run the project's full checks and release as `CODEBASE.md` says.
5. Repeat the harmless checks on the live site.

## Report

- Tell Rabbi in the chat, in short lines: the problem, who could be affected, fixed or not, live or local, and what was not tested.
- Never write an open problem, an attack step or a secret in this repo, a public pull request, an issue or a commit message. Some project repos are public too.
- Never say "fully secure". Say what was checked.
- If real users' data may have been seen, tell Rabbi at once and keep the logs.
