# What Rabbi has asked for, and what it taught

Read this before any work, so the same mistake does not happen twice.

## Keep it growing

After every message from Rabbi, before the final reply:

1. Add one row to the log: date, project, what he asked in a few of his own words, what it teaches. One row per message, even when it has many points.
2. If he liked or rejected something, update "Likes" or "Does not like".
3. If he corrected something, add it to "Mistakes not to repeat". If the mistake is already there, write "again" with the date and make the rule stricter.
4. If it is a lasting rule, also update the matching rule file. `AGENTS.md` says how.
5. If a new message changes an old preference, replace the old line. Do not keep both.

Write only what he said or clearly showed. Do not guess a preference. Without access to this repo, end the reply with the row to add.

This repo is public. Leave out client names, prices, account details, server details, security problems and private messages.

## Likes

- Simple, clean and compact screens with few words.
- The reference copied exactly, with every detail.
- Smooth, visible animation that belongs to the element, such as a bounce on sending and receiving a message.
- An icon that moves by itself, with no background behind it.
- WhatsApp's behaviour in a messenger.
- A preview first, when he asks to see an idea.
- All points of a message finished in one go, then released.
- Short answers in his own language.

## Does not like

- Anything added, removed or restyled that he did not ask for.
- Extra instructions or helper text on a screen.
- Zoom in and zoom out animation.
- A dim circle, border or background behind an icon or loading text.
- Popups with too much empty space at the left and right.
- Text that is hard to see, such as a blue link on a blue bubble.
- An old logo left in some places after a logo change.
- An animation or feature lost while something else was fixed.
- Explaining the same thing again and again.
- A pull request or publishing when he only wanted to look.

## Mistakes not to repeat

| Mistake | Rule |
|---|---|
| A request to move links was misread, and the top bar he liked was removed | Unclear request: ask. Never remove something to solve a layout complaint |
| "Rename" in a plan was read as a product rename, and KuchuPuchu had to be restored | A brand name changes only when he says so directly |
| The first version of these rules let the AI choose some things itself | Nothing from the AI's own taste |
| He asked for a preview and got a pull request | A preview is one HTML file shown in the chat. No pull request, no publishing |
| His HTML reference was not read in full, and the voice lock was built wrong several times | Read the whole reference first. Compare line by line and copy its structure. Add nothing |
| The expand animation disappeared during another fix | Before the change, list what the element does now. After it, check that each thing still works |
| "Fixed" was reported, but he still saw the bug | Reproduce it the way he does it, on the same screen, before saying fixed |
| A link had the same colour as its bubble | Check contrast on every theme and on both sides of a chat |
| The new logo was in the code, but he still saw the old one | Check every place, and clear or version the cache |
| Redesigned employee screens lost button words and field labels | After a restyle, check that every button and field still has its label |
| The phone dashboard crashed while desktop worked | Phone and desktop can be separate code. Sign in and test both |
| A screenshot test passed with an old picture, because the difference was small | Look at the screenshots yourself |
| A text replacement in a script changed nothing and gave no error | Check that every scripted edit was applied |
| The app sent a setting in a place the server did not read | Check both sides of an API, then test the full path |
| Commits reached `main` directly because the remote was missing | Check the remote and the branch before each commit |
| Android builds ran out of memory in the cloud container | Build the APK in CI |

## Log

Newest first. Rows before 2026-12-23 come from the projects' own records, so they are a selection, not every message.

| Date | Project | He asked | It teaches |
|---|---|---|---|
| 2026-12-23 | Skills repo | "daw", after being asked whether to merge | A short "daw" is a yes to the last question. Do it at once |
| 2026-12-23 | Skills repo | "ek user er data onno user dekhte na pai brute force na kora jai kono kichu jeno leak na hoi" | Security is audited and fixed, not only listed. User data, guessing attacks and leaks come first |
| 2026-12-23 | Skills repo | "history.md add kore dio ... same vul jeno bar bar na hoi" | Learn from every message and write it down here |
| 2026-12-23 | Skills repo | Put the working method, advisor, subagents, QA and experience in `CLAUDE.md` | He wants the method itself written down, not only the rules |
| 2026-12-23 | Skills repo | "nijer iccha moto kono kichu korbe na", then merge | The AI follows his taste and rules only |
| 2026-12-23 | Skills repo | Put his skills, design, decisions and priorities in one repo for any AI | He does not want to explain himself again |
| 2026-12-21 | VintoxBd website | "preview ta just ekhane single html a daw kothaw kono pr ba publish kora lagbe na" | Preview means one HTML file in the chat |
| 2026-10-21 | KuchuPuchu | "logo ekhono shob jaigay old ta keno?" | A logo change must reach every place, caches included |
| 2026-10-21 | KuchuPuchu | "ami extra instructions pochondo kori nai" | Remove helper paragraphs |
| 2026-10 | KuchuPuchu | "anro kichu touch korar dorkar nai" | Change only the named item |
| 2026-10 | KuchuPuchu | "link massage dekho valo bojha nai na" | Text must be readable on its own background |
| 2026-10 | KuchuPuchu | "tumi expand animation taw remove korcho but why? tumi ager motoi rakho" | Keep working behaviour during a fix |
| 2026-10 | KuchuPuchu | "zoom in zoom out animation ta pochondo hoi i ar ei icons er dim background remove koro just icon ta animate korbe" | No zoom, no dim disc. Animate the icon itself |
| 2026-10 | VintoxBd platform | Asked why the KuchuPuchu app was renamed | Do not touch a brand name |
| 2026-10-01 | KuchuPuchu | "release hoye geche web niye kaj koro age" | Follow his order of work |
| 2026-09-30 | KuchuPuchu | "lock koro ar jeno touch na kora hoi" | A locked feature is never changed |
| 2026-09-30 | KuchuPuchu | "baad daw tumi regression kore felba" | When he says leave it, stop |
| 2026-09-30 | KuchuPuchu | Time and ticks only on the last of several messages in a row. Messages from one person in one notification | Group repeated things. Less clutter |
| 2026-09-27 | VintoxBd website | "amar command na bujhle question korba, wrong fix korba na" | Ask before a wrong fix |
| 2026-09-26 | KuchuPuchu | "html ta full read na korei implement korcho? ekdom shortcut use korla?" | Read the full reference. No shortcuts |
| 2026-09-25 | KuchuPuchu | "ami jemon jemon step by step bolbo temon korbi" | When he goes step by step, do only the current step |
| 2026-09-24 | KuchuPuchu | "age preview dekhaba tarpor agei add koro na" | Show it first, add it after his yes |
| 2026-09-24 | KuchuPuchu | "left right a jaiga rekhe mota keno korla" | Keep popups slim |
