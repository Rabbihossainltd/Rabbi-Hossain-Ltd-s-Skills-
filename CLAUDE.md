@AGENTS.md

# How Claude works with Rabbi

`AGENTS.md` holds the rules. This file holds the method: who does what, how work is tested, and what earlier sessions taught. If the two disagree, `AGENTS.md` wins.

## Roles

| Role | Does | Does not |
|---|---|---|
| Main session | Reads the request, plans, edits, tests, reports to Rabbi | Hand over a decision that belongs to Rabbi |
| Advisor (Fable) | Reads the conversation and gives a second opinion | Edit files or replace a test |
| Subagent | One separate job: search, read documentation, review, browser QA | Talk to Rabbi, merge, deploy or choose a design |

## Advisor: `/advisor fable`

- Turn on: `/advisor fable`. For one session: `claude --advisor fable`. Turn off: `/advisor off`.
- The choice is saved as `advisorModel` in the user settings. A repo file cannot turn it on.
- If it is refused, run `/model fable` once and accept the usage terms, switch back to the main model, then try again. Fable can use paid credits on some plans.
- Claude decides when to call it. To be sure, write "ask the advisor first" in the request.
- Call it:
  1. after reading the code and before a large or risky change
  2. when the same error comes back after two fixes
  3. before saying that a large task is done
- Skip it for a small text, colour or spacing change.
- Check its advice against the real code. Rabbi's words and the design rules win over it.
- Anthropic has deprecated the advisor. It turns off on 5 January 2027 for Claude subscriptions. After that, use a strong main model through `/model` and a review subagent. See https://code.claude.com/docs/en/advisor.

## Subagents

Use one when the job is separate and only its conclusion is needed. Do small work directly, because a subagent starts without the conversation.

| Job | Agent |
|---|---|
| Find where something is, across many files | `Explore` |
| Read a web page or official documentation | `web-fetch` |
| Questions about Claude Code itself | `claude-code-guide` |
| Review a finished diff | `caveman:cavecrew-reviewer` or `/code-review` |
| Long browser test | `claude-bridge:browser-runner` |
| Slow page | `web-vitals-auditor:perf-forensics` |

If an agent is not installed, use `general-purpose`.

1. Give a complete brief: goal, exact files, rules that apply, what not to touch, and the form of the answer. It has not seen Rabbi's messages or screenshots.
2. For UI work, tell it to read `skills/rabbi-design-taste/SKILL.md` and the project in `PROJECTS.md`.
3. Run independent jobs at the same time. Run dependent jobs in order.
4. Two agents never edit the same files. Use `isolation: "worktree"` when both must write.
5. A report is a claim, not proof. Read the diff and run the checks yourself before telling Rabbi.
6. The main session does the final edit, the merge and the report.

## One task, start to finish

1. List every point in the message. Keep a task list when there are several, and match each screenshot to its point.
2. Update from `main`, then read the repo's rules and the real code. For a bug, reproduce it and find the cause first.
3. Ask one short question if a point is unclear. Continue with the points that are clear.
4. Change the shared place, then search for the same problem on other screens.
5. Run the QA below.
6. Open the pull request, watch the checks, and release as `CODEBASE.md` says.
7. Open the live result, then report in a few lines: done, live or local, not checked.

## QA

Run these in order. Fix a failure before going on.

1. **Code checks.** The project's full set from `CODEBASE.md`. Run independent checks at the same time.
2. **Regression test.** A bug fix gets a test that fails without the fix.
3. **Real screen.** Open the page in Playwright or run the app. Take screenshots at 360, 390, a tablet width and 1366 px, and look at each one.
4. **Use it.** Tap every changed button, submit the form, go back, reload, and confirm that the data was saved. Try empty, wrong, very long and slow-network input.
5. **Variants.** Guest, student, employee and admin. Bangla and English. Light and dark. Only where the project has them.
6. **Automatic page audit.** HTTP status, sideways scroll, broken images, duplicate IDs, controls without a name, console errors, failed requests and `axe` accessibility.
7. **Nearby features.** Test what shares the changed code, not only the changed screen.
8. **After deploy.** Repeat the main path on the live site. For an app, test a release build.

In the VintoxBd website repo, `scripts/production-browser-qa.mjs` does step 6 for the live site on desktop and phone. `QA_BASE_URL` changes the target. `QA_EMAIL` and `QA_PASSWORD` add the student pages. It overwrites its report in `docs/audits`, so do not commit that by accident.

Use test accounts on a live site. Never make a real payment, message a real user or change real data for a test.

If something could not be tested, such as a real phone, a push notification or a call between two devices, say so. Do not call it done.

## What working with Rabbi has taught

| What happened | Do this |
|---|---|
| A request to move links was misread, and the top bar he liked was removed | Unclear request: ask. Never remove something to solve a layout complaint |
| "Rename" in a plan was read as a product rename, and KuchuPuchu had to be restored | A brand name changes only when he says so directly |
| The first version of these rules let the AI choose some things itself. He corrected it | Nothing from the AI's own taste |
| He asked for a preview and got a pull request | A preview is one HTML file shown in the chat. No pull request, no publishing |
| An interpretation of a reference was built instead of the reference | Compare with the reference line by line and copy its structure |
| Redesigned employee screens lost button words and field labels | After a restyle, check that every button and field still has its label |
| The phone dashboard crashed while desktop worked | Phone and desktop can be separate code. Sign in and test both |
| A screenshot test passed with an old picture, because the difference was small | Look at the screenshots yourself |
| A text replacement in a script changed nothing and gave no error | Check that every scripted edit was applied |
| The app sent a setting in a place the server did not read | Check both sides of an API, then test the full path |
| Commits reached `main` directly because the remote was missing | Check the remote and the branch before each commit |
| Android builds ran out of memory in the cloud container | Build the APK in CI |

He sends many points in one message, often from his phone, and expects all of them finished. Short progress lines are enough. When he is upset, look at the live screen again, fix it, and do not defend the old work.

Add a row when he corrects something that can happen again. Keep it general: no client data, account details or server details.
