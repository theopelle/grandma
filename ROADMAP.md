# Roadmap

Agreed on 12 November 2026. One focused improvement per release, each tested in Cowork before the next one starts.

| Step | What | Status |
|---|---|---|
| v1.3 | Trust: test pages and a release checklist | Shipped 12 Nov 2026 (v1.3.0) |
| v1.3.1 | Version number inside the skill | Shipped 13 Nov 2026 (v1.3.1) |
| v1.3.2 | Fixes from the Cowork test: private window, chat pop-ups, cookie boxes no longer blocking | Shipped 13 Nov 2026 (v1.3.2); Cowork test passed 28 Nov |
| v1.4 | Company mode, shipped for one company (NBF), plus an update check for ZIP users, "can you" wording, and any language | Shipped 28 Nov 2026 (v1.4.0) |
| Rollout | NBF team: demo and launch checklist | Planned |
| v1.5 | Profiles as their own small skill; several clients, for agencies and freelancers | Built 28 Nov 2026 (v1.5.0); waiting for the Cowork test, then push and tag |
| Launch | LinkedIn post | Planned |

## Every release

1. Raise the version in `.claude-plugin/plugin.json` (and in the skill itself, from v1.3.1).
2. Push.
3. Add a matching tag (vX.Y.Z), so GitHub builds the release ZIP.
4. Tell people, including asking the NBF admin to upload the new ZIP for the team.

## Goals

- **For everyone, through a company mode.** The core stays general; any company can switch on its own brand. NBF is the first company to use it.
- **Fix the two weak spots:** trust (are her verdicts consistent?) and awareness (only a few people know she exists).
- **Keep her simple.** Every new check makes reports slower and longer.

## v1.3: Trust

- **About 6 test pages:**
  - **3 made-up pages** with problems planted on purpose (for example a price about 400 words down, an "Explore" button, light gray text), so the right answers are known exactly. Public, in `tests/`.
  - **3 real pages** already tested by hand (an event page, an event email preview, and a comparable event's site). Private: kept in a folder that is never pushed to GitHub.
- **A file of right answers** for the made-up pages: reading-effort level, result, word counts, and the planted problems.
- **Passing:**
  - Made-up pages: reading-effort level and result exactly right, word counts within 10%, and every planted problem in the report.
  - Real pages: two runs give the same result and reading-effort level, and scores at most 1 point apart.
- **One AI-led release checklist** covers both the numbers (run `headless.cjs`, compare with the right-answers file) and the reports (run Grandma twice per page, compare).
- **A failed test** blocks the release until it is fixed or explained.

**Shipped 12 Nov 2026 as v1.3.0.** Checked against the pass rules on 13 Nov: all met (full results in `tests/results/v1.3.0.md`).
- Made-up pages: result and reading effort right in every run, word counts within 4%, every planted problem found. On page A, the "wall of text" problem was merged into the price point instead of getting its own point; counted as found.
- Real pages: two failures on the NBF 2027 page, both fixed by new rules, then runs agreed. The email's two scores were 6 and 7 (allowed).
- New rules that came out of it: reading effort counts from where a jump link lands; "Made it" needs reading effort 1 and nothing blocking (a cookie box over the main button counts as blocking).
- Still to do: the release runs were done by Claude in Claude Code, not in Cowork. Test v1.3 in Cowork before v1.4 starts.
- **Decision, 13 Nov 2026:** the skill gets a version number inside its own file, so "Which version do you have?" gets a clear answer in Cowork (the first Cowork test couldn't tell). Every release updates it. Comes as v1.3.1.
- **Cowork test, 13 Nov 2026: passed.** The email scored 7/10 and the "[linkki]" placeholder was flagged. On the NBF 2027 page, both runs agreed (Made it, reading effort 1, about 27 words, counted from where the jump link lands). One gap: the Cowork browser remembered cookies from earlier visits, so Grandma never saw the cookie box a first-time visitor gets, and the new cookie rule could not be tested there. Only one of the two runs said so.
- **Decision, 13 Nov 2026 (for v1.3.2):** Grandma opens every page in a fresh private window, like a first-time visitor. If a setup can't do that, nothing changes (no extra warnings). Chat pop-ups get flagged when they land on top of something that matters, for example the chat box covering the First Class price on the NBF site.
- **Decision, 13 Nov 2026 (for v1.3.2):** cookie boxes no longer count as blocking. People accept or decline them within seconds, so Grandma closes one like a real visitor and moves on: it does not change the result and does not need a warning. Only a cookie box she cannot close gets flagged. This replaces the v1.3 rule that a cookie box over the main button is blocking.
- **v1.3.2 checked against the roadmap, 13 Nov 2026: all three decisions are in** (private window first, late pop-ups and chat boxes flagged when they cover something that matters, cookie boxes no longer blocking). Release check passed (`tests/results/v1.3.2.md`): made-up pages A, B, and C pass, new test page D (late chat box) matches its right answers, and the NBF 2027 page is back to "Made it" in two runs out of two. The email and the comparable event's site were not run again, because the changes don't affect them. Pushed and tagged on 13 Nov 2026.
- **Cowork test of v1.3.2, 28 Nov 2026: passed.** NBF 2027 page, two runs: both "Made it", reading effort 1 (about 27 and 30 words). Both caught the chat box that opens after about 7 seconds over the First Class card (one as a ⚠️ point, one as a note). The email scored 7/10 with "[linkki]" flagged as the biggest problem. Known limit: Cowork has no private window, so Grandma uses Claude's built-in browser, which remembers earlier visits, and says so in one line. Since cookie boxes no longer count, this only matters for a cookie box that can't be closed.

## v1.4: Company mode

- **No setup needed:** Jerry matches the voice of the page or email he is fixing.
- **Brand skill installed** (for example a tone-of-voice skill): Jerry uses it.
- **"Set me up for your company":** a fifth menu option. Grandma reads the company's website, or 2 or 3 pages or emails it chooses, and drafts a profile: voice, readers, main actions, and words to avoid. The user corrects it, and she hands back a company version of the skill as a ZIP, ready to upload and share.
- **The push:** after a rewrite with no brand info, the tip line offers the setup.
- **Profiles stay private.** In Claude Code they live in the skill folder and are git-ignored. The public repo has only an example profile for a made-up company.
- **Profiles live in a folder from day one,** ready for several clients (v1.5). v1.4 ships with one company.
- **To check while building:** whether Grandma can make the ZIP in Cowork. If not, she gives the profile as text to paste into a file.
- **Update check for ZIP users (decision, 13 Nov 2026).** People who uploaded Grandma as a ZIP (Cowork, claude.ai, a company's Claude) never get updates by themselves. So when she has internet access, Grandma compares her own version with the latest GitHub release. If a newer one is out, her tip line says so, for example: "A newer Grandma is out (v1.4). Download it at github.com/theopelle/grandma/releases/latest." If she can't check, she says nothing. Claude Code plugin users don't need this: they get updates through the plugin.
- **"Can you" wording (decision, 13 Nov 2026).** People talk to Grandma directly, so the examples in the skill, the menu follow-up, the README, and the release-checklist prompts say "Can you…". She still understands "Can she…" and "Can a visitor…". Report titles stay "Can Grandma [goal]?", and the normal (non-Grandma) voice stays in the third person.
- **Any language (decision, 13 Nov 2026).** Grandma checks pages and emails in any language and answers in the user's language. Quotes from the page stay as written, with a short translation in brackets when the languages differ. README line: "Grandma may not be good with computers, but she's a polyglot: she checks pages and emails in any language, and answers in yours." README limits: word counts are only estimates for languages written without spaces (Chinese, Japanese, Thai). For the v1.4 release check, add a Finnish real page to the private test pages.
- **Brand skills found on her own (decision, 28 Nov 2026).** Many companies already have brand or tone-of-voice skills installed (NBF has `nbf-brand-guidelines` and `nbf-tone-of-voice`). Grandma looks for them by herself: during "Set me up for your company" she reads any installed brand skills first, then the website, and builds the profile from both, saying which skills she used. The skill wins where they disagree. Jerry also uses them when no profile exists.

**Pass rules for the v1.4 release check (approved by Théo, 28 Nov 2026):**
1. Everything from v1.3 still passes (numbers on pages A to D; reports on A, B, C, and R1 to R3), with the same rules.
2. Setup for NBF: with NBF's brand skills installed, Grandma finds them by herself, says which ones she used, and drafts a profile (voice, readers, main actions, words to avoid) that doesn't contradict them (for example "NBF 2027", never "NBF27"). Théo reads it and says it sounds like NBF: the one human check.
3. ZIP: built in Claude Code, passes the official skill checker, holds the profile, and runs when uploaded to Cowork. If Cowork can't build the ZIP itself, giving the profile as text counts as a pass.
4. A profile shows only when it applies: with the NBF profile installed, 2 runs on a non-NBF page (Slush, page A) show no "Profile:" line and no NBF wording; 2 runs on nbforum.com show "Profile: NBF".
5. Made-up example profile on test page A: Jerry's rewrite uses the profile's words and none of its words to avoid. 2 runs.
6. Brand skill: with the NBF tone-of-voice skill installed and no profile, a rewrite of nbforum.com follows it.
7. The push: a rewrite with no profile and no brand skill ends with the tip that offers setup.
8. Update check: an older copy shows the update tip with the right link; the latest copy, or one offline, says nothing about updates.
9. Any language: the Finnish real page asked in English gets an English report, Finnish quotes with short English translations, and Before/After copy in Finnish. Page A asked in Finnish gets a Finnish report. Word counts unchanged.
10. "Can you": "can you" and "can she" requests on page A give the same result and reading effort.
11. Short reports: mission reports on A, B, and C are no more than about 10% longer than in v1.3.2, with no new sections.

A failed test blocks the release until it is fixed or explained.

**v1.4.0 checked against the pass rules, 28 Nov 2026:** all 11 pass, 3 of them after fixes (full results in `tests/results/v1.4.0.md`). Fixes made along the way: a crash on links that hold icons (also in v1.3.0 to v1.3.2), Jerry's closing line now names the profile or brand skill he followed, the order of the tips, the full-check score now counted from the check table (one run had miscounted 5 instead of 7), the any-language wording, and always giving the script the answer phrases. Setup found NBF's two brand skills on its own. Still open:
- ~~Théo reads the NBF profile (rule 2).~~ Approved 28 Nov 2026: "it looks good and correct".
- ~~Théo uploads the NBF company ZIP in Cowork and runs one check on nbforum.com (rule 3).~~ Passed 28 Nov 2026: "Profile: NBF" shown, Jerry followed the profile ("1,090€"), and the chat box over the Standard price on mobile was caught. Still untried, not blocking: whether "set me up for my company" can build a ZIP inside Cowork.
- **Decision, 28 Nov 2026:** Jerry's block (the list of changes to paste to a colleague) is written in the page's language, since it usually goes to whoever looks after the page. The rest of the report follows the user's language.

## Rollout at NBF

- Grandma is already added for the whole team by the admin.
- A 10-minute live demo on a real upcoming page or email.
- "Run /grandma" goes on the team's checklist before launching a page or sending an email.
- The team's first findings become material for the LinkedIn post.

## v1.5: Several clients (agencies and freelancers)

- One profile per client, each with that client's web addresses.
- Grandma picks the profile from the page's address, and asks "Which client is this for?" (with a "none" option) only when nothing matches.
- One profile per report, named in the subtitle ("Profile: Client A"). One client's words, readers, or examples never appear in another client's report.
- An agency gets one profile skill holding all its clients' profiles.
- **Decision, 28 Nov 2026: profiles live in their own small skill** (for example "nbf-grandma-profile"), not inside a company copy of Grandma. The admin uploads it once for the whole organization; everyone uses the plain public Grandma, which finds the profile skill the same way she finds brand skills. Grandma updates never need a rebuilt company ZIP, and editing a profile means re-uploading only the small skill. (The other option, a shared doc read through a connector, was not picked.) v1.4 company ZIPs keep working.
- **Decision, 28 Nov 2026: v1.5 starts right away,** before the NBF rollout. This changes the original order (v1.4, rollout, v1.5). The profile skill also makes the rollout simpler: the admin uploads plain Grandma plus the NBF profile skill once.
- **Decision, 1 Dec 2026: step-by-step handover after setup (in v1.5.0).** When Grandma creates a profile skill, she ends setup with short numbered steps in plain words: where to upload it (on your own, or by the admin for the whole team), how to check it works (run a check on one of the company's pages and look for "Profile: [company]"), and how to change it or add a client later (ask Grandma, then upload the new version, which replaces the old one). In Claude Code she installs it herself and says so. Added before the Cowork test, so that test also covers it.

**Pass rules for the v1.5 release check (approved by Théo, 28 Nov 2026):**
1. Everything from v1.4 still passes.
2. Setup builds a small profile skill (not a copy of Grandma). It passes the official skill checker, and plain Grandma finds and uses it: 2 runs on nbforum.com show "Profile: NBF".
3. Adding a second client to an existing profile skill gives one skill with both. Each client's page gets its own profile, and neither client's words show up in the other's report (2 runs each).
4. A page that matches no client gets "Which client is this for?" with a "none" option. "None" gives a normal report.
5. Théo uploads the NBF profile skill plus plain v1.5 Grandma in Cowork: a check on nbforum.com shows "Profile: NBF".
6. A v1.4-style company ZIP (profile inside Grandma) still works.

A failed test blocks the release until it is fixed or explained. Separately, before the launch: find an agency or freelancer to try v1.5.

**v1.5.0 checked against the pass rules, 28 Nov 2026:** rules 1, 2, 3, 4, and 6 pass in Claude Code (full results in `tests/results/v1.5.0.md`). Plain Grandma found the NBF profile skill on her own; the two clients in one agency skill never crossed over; the "Which client?" question came up only when nothing matched. Fixes made along the way: profile skill descriptions are always in quotes (the official checker rejected one with a colon), and adding a client also updates the skill's description. New result rule: when the goal can't be done (for example every ticket sold out), reaching the shop or form where she'd act counts as "Made it, with effort", with what stopped her as a ⛔ point (Slush had split between that and "Gave up"). Approved by Théo, 1 Dec 2026. Still open: rule 5, Théo's Cowork test.
- Find an agency or freelancer to test it.

## Later (after v1.5)

- **Fallback profile from brand skills (decision, 1 Dec 2026).** In Cowork and claude.ai, Grandma can't save a profile herself: uploaded skills are read-only, and only a person can upload one. So when there is no profile but brand skills are installed, she quietly builds a temporary profile from them (and the website) for that report: voice, words, readers, and main actions. Teams then get on-brand results before anyone uploads a profile skill. Nothing is saved or uploaded: for a single company with brand skills, the profile skill becomes optional, an extra for more consistent results. Agencies still need one, because only a profile skill links each client to its web addresses. Release number to be decided.

## Launch

- LinkedIn post, after v1.4 and the NBF rollout, with company mode as the headline ("set her up for your own brand in 5 minutes").
